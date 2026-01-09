# Module 10: Production & Architecture

## Overview

This final module covers production-ready practices, architectural patterns, and best practices for building scalable Spring Boot applications.

## Table of Contents

1. [Layered Architecture](#1-layered-architecture)
2. [Clean Architecture with Spring](#2-clean-architecture-with-spring)
3. [REST API Best Practices](#3-rest-api-best-practices)
4. [Error Handling Strategy](#4-error-handling-strategy)
5. [Logging](#5-logging)
6. [Performance Considerations](#6-performance-considerations)
7. [Scaling Spring Boot Applications](#7-scaling-spring-boot-applications)

---

## 1. Layered Architecture

### Traditional Layered Architecture

```
┌─────────────────────────────────────┐
│     Presentation Layer              │
│     @RestController                 │
│  - Handle HTTP requests             │
│  - Input validation                 │
│  - Response formatting              │
└─────────────────────────────────────┘
              ↓
┌─────────────────────────────────────┐
│     Service Layer                   │
│     @Service                        │
│  - Business logic                   │
│  - Transaction management           │
│  - Orchestration                    │
└─────────────────────────────────────┘
              ↓
┌─────────────────────────────────────┐
│     Data Access Layer               │
│     @Repository                     │
│  - Database operations              │
│  - Query execution                  │
└─────────────────────────────────────┘
              ↓
┌─────────────────────────────────────┐
│     Database                        │
└─────────────────────────────────────┘
```

### Implementation

```java
// 1. Entity
@Entity
@Table(name = "users")
public class User {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String name;
    private String email;
    // Getters, setters
}

// 2. Repository
@Repository
public interface UserRepository extends JpaRepository<User, Long> {
    Optional<User> findByEmail(String email);
}

// 3. Service
@Service
@Transactional
public class UserService {
    
    private final UserRepository userRepository;
    private final EmailService emailService;
    
    public UserService(UserRepository userRepository, EmailService emailService) {
        this.userRepository = userRepository;
        this.emailService = emailService;
    }
    
    public User createUser(CreateUserRequest request) {
        // Business logic
        validateEmail(request.getEmail());
        
        User user = new User();
        user.setName(request.getName());
        user.setEmail(request.getEmail());
        
        User savedUser = userRepository.save(user);
        emailService.sendWelcomeEmail(savedUser);
        
        return savedUser;
    }
    
    private void validateEmail(String email) {
        if (userRepository.findByEmail(email).isPresent()) {
            throw new DuplicateEmailException(email);
        }
    }
}

// 4. Controller
@RestController
@RequestMapping("/api/users")
public class UserController {
    
    private final UserService userService;
    
    public UserController(UserService userService) {
        this.userService = userService;
    }
    
    @PostMapping
    public ResponseEntity<UserResponse> createUser(@RequestBody @Valid CreateUserRequest request) {
        User user = userService.createUser(request);
        UserResponse response = UserResponse.from(user);
        return ResponseEntity.status(HttpStatus.CREATED).body(response);
    }
}

// 5. DTOs
public record CreateUserRequest(
    @NotBlank String name,
    @Email String email
) {}

public record UserResponse(Long id, String name, String email) {
    public static UserResponse from(User user) {
        return new UserResponse(user.getId(), user.getName(), user.getEmail());
    }
}
```

---

## 2. Clean Architecture with Spring

### Hexagonal Architecture (Ports & Adapters)

```
┌─────────────────────────────────────────────┐
│            Domain Layer (Core)              │
│  - Entities                                 │
│  - Business Logic                           │
│  - Domain Services                          │
│  - Ports (Interfaces)                       │
└─────────────────────────────────────────────┘
              ↑                    ↑
              │                    │
    ┌─────────┴────────┐  ┌────────┴─────────┐
    │  Input Adapters  │  │ Output Adapters  │
    │  (Controllers)   │  │  (Repositories)  │
    └──────────────────┘  └──────────────────┘
```

### Implementation

```java
// Domain Layer
// 1. Domain Entity
public class User {
    private Long id;
    private String name;
    private Email email;
    
    public User(String name, Email email) {
        this.name = name;
        this.email = email;
    }
    
    public void changeName(String newName) {
        if (newName == null || newName.isBlank()) {
            throw new IllegalArgumentException("Name cannot be blank");
        }
        this.name = newName;
    }
}

// 2. Value Object
public class Email {
    private final String value;
    
    public Email(String value) {
        if (!isValid(value)) {
            throw new IllegalArgumentException("Invalid email");
        }
        this.value = value;
    }
    
    private boolean isValid(String email) {
        return email != null && email.matches("^[A-Za-z0-9+_.-]+@(.+)$");
    }
    
    public String getValue() {
        return value;
    }
}

// 3. Port (Interface)
public interface UserRepository {
    User save(User user);
    Optional<User> findById(Long id);
    Optional<User> findByEmail(Email email);
}

// 4. Domain Service
public class UserService {
    
    private final UserRepository userRepository;
    
    public UserService(UserRepository userRepository) {
        this.userRepository = userRepository;
    }
    
    public User createUser(String name, Email email) {
        // Check if email already exists
        if (userRepository.findByEmail(email).isPresent()) {
            throw new DuplicateEmailException(email);
        }
        
        User user = new User(name, email);
        return userRepository.save(user);
    }
}

// Infrastructure Layer
// 5. JPA Entity (Adapter)
@Entity
@Table(name = "users")
class UserJpaEntity {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String name;
    private String email;
    
    // Map to/from domain entity
    public static UserJpaEntity from(User user) {
        UserJpaEntity entity = new UserJpaEntity();
        entity.setName(user.getName());
        entity.setEmail(user.getEmail().getValue());
        return entity;
    }
    
    public User toDomain() {
        User user = new User(this.name, new Email(this.email));
        // Set id via reflection or package-private setter
        return user;
    }
}

// 6. Repository Adapter
@Repository
class UserRepositoryAdapter implements UserRepository {
    
    private final UserJpaRepository jpaRepository;
    
    public UserRepositoryAdapter(UserJpaRepository jpaRepository) {
        this.jpaRepository = jpaRepository;
    }
    
    @Override
    public User save(User user) {
        UserJpaEntity entity = UserJpaEntity.from(user);
        UserJpaEntity saved = jpaRepository.save(entity);
        return saved.toDomain();
    }
    
    @Override
    public Optional<User> findById(Long id) {
        return jpaRepository.findById(id)
            .map(UserJpaEntity::toDomain);
    }
    
    @Override
    public Optional<User> findByEmail(Email email) {
        return jpaRepository.findByEmail(email.getValue())
            .map(UserJpaEntity::toDomain);
    }
}

interface UserJpaRepository extends JpaRepository<UserJpaEntity, Long> {
    Optional<UserJpaEntity> findByEmail(String email);
}

// Presentation Layer
// 7. Controller (Input Adapter)
@RestController
@RequestMapping("/api/users")
class UserController {
    
    private final UserService userService;
    
    public UserController(UserService userService) {
        this.userService = userService;
    }
    
    @PostMapping
    public ResponseEntity<UserResponse> createUser(@RequestBody CreateUserRequest request) {
        Email email = new Email(request.email());
        User user = userService.createUser(request.name(), email);
        return ResponseEntity.status(HttpStatus.CREATED)
            .body(UserResponse.from(user));
    }
}
```

**Benefits:**
- ✅ Domain logic independent of frameworks
- ✅ Easy to test (no Spring needed for domain)
- ✅ Flexible (swap databases, frameworks)
- ✅ Clear separation of concerns

---

## 3. REST API Best Practices

### 1. Use Proper HTTP Methods

```java
@RestController
@RequestMapping("/api/users")
public class UserController {
    
    @GetMapping              // Read - Idempotent, Cacheable
    public List<User> getAll() { }
    
    @GetMapping("/{id}")     // Read single
    public User getById(@PathVariable Long id) { }
    
    @PostMapping             // Create - Not idempotent
    public ResponseEntity<User> create(@RequestBody User user) {
        User created = userService.create(user);
        URI location = URI.create("/api/users/" + created.getId());
        return ResponseEntity.created(location).body(created);
    }
    
    @PutMapping("/{id}")     // Update (full) - Idempotent
    public User update(@PathVariable Long id, @RequestBody User user) { }
    
    @PatchMapping("/{id}")   // Update (partial)
    public User partialUpdate(@PathVariable Long id, @RequestBody Map<String, Object> updates) { }
    
    @DeleteMapping("/{id}")  // Delete - Idempotent
    public ResponseEntity<Void> delete(@PathVariable Long id) {
        userService.delete(id);
        return ResponseEntity.noContent().build();
    }
}
```

### 2. Use Proper HTTP Status Codes

```java
@RestController
@RequestMapping("/api/users")
public class UserController {
    
    @PostMapping
    public ResponseEntity<User> create(@RequestBody User user) {
        User created = userService.create(user);
        return ResponseEntity.status(HttpStatus.CREATED).body(created); // 201
    }
    
    @GetMapping("/{id}")
    public ResponseEntity<User> getById(@PathVariable Long id) {
        return userService.findById(id)
            .map(ResponseEntity::ok)              // 200
            .orElse(ResponseEntity.notFound().build()); // 404
    }
    
    @DeleteMapping("/{id}")
    public ResponseEntity<Void> delete(@PathVariable Long id) {
        userService.delete(id);
        return ResponseEntity.noContent().build(); // 204
    }
    
    @PutMapping("/{id}")
    public ResponseEntity<User> update(@PathVariable Long id, @RequestBody User user) {
        User updated = userService.update(id, user);
        return ResponseEntity.ok(updated); // 200
    }
}

// Exception handler
@RestControllerAdvice
public class GlobalExceptionHandler {
    
    @ExceptionHandler(ResourceNotFoundException.class)
    public ResponseEntity<ErrorResponse> handleNotFound(ResourceNotFoundException ex) {
        return ResponseEntity.status(HttpStatus.NOT_FOUND) // 404
            .body(new ErrorResponse(ex.getMessage()));
    }
    
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ErrorResponse> handleValidation(MethodArgumentNotValidException ex) {
        return ResponseEntity.status(HttpStatus.BAD_REQUEST) // 400
            .body(new ErrorResponse("Validation failed"));
    }
    
    @ExceptionHandler(DuplicateResourceException.class)
    public ResponseEntity<ErrorResponse> handleDuplicate(DuplicateResourceException ex) {
        return ResponseEntity.status(HttpStatus.CONFLICT) // 409
            .body(new ErrorResponse(ex.getMessage()));
    }
}
```

### 3. Versioning

```java
// URL versioning
@RestController
@RequestMapping("/api/v1/users")
public class UserControllerV1 { }

@RestController
@RequestMapping("/api/v2/users")
public class UserControllerV2 { }

// Header versioning
@GetMapping(headers = "X-API-VERSION=1")
public List<User> getUsersV1() { }

@GetMapping(headers = "X-API-VERSION=2")
public List<User> getUsersV2() { }
```

### 4. Pagination & Sorting

```java
@RestController
@RequestMapping("/api/users")
public class UserController {
    
    @GetMapping
    public Page<User> getUsers(
        @RequestParam(defaultValue = "0") int page,
        @RequestParam(defaultValue = "10") int size,
        @RequestParam(defaultValue = "id,asc") String[] sort
    ) {
        Sort.Direction direction = sort[1].equalsIgnoreCase("desc") 
            ? Sort.Direction.DESC : Sort.Direction.ASC;
        Pageable pageable = PageRequest.of(page, size, Sort.by(direction, sort[0]));
        return userService.findAll(pageable);
    }
}

// Response:
{
  "content": [...],
  "pageable": {
    "pageNumber": 0,
    "pageSize": 10
  },
  "totalElements": 100,
  "totalPages": 10
}
```

### 5. HATEOAS (Hypermedia)

```java
@RestController
@RequestMapping("/api/users")
public class UserController {
    
    @GetMapping("/{id}")
    public EntityModel<User> getUser(@PathVariable Long id) {
        User user = userService.findById(id);
        
        return EntityModel.of(user,
            linkTo(methodOn(UserController.class).getUser(id)).withSelfRel(),
            linkTo(methodOn(UserController.class).getAll()).withRel("users"),
            linkTo(methodOn(OrderController.class).getUserOrders(id)).withRel("orders")
        );
    }
}

// Response:
{
  "id": 1,
  "name": "John",
  "email": "john@example.com",
  "_links": {
    "self": { "href": "/api/users/1" },
    "users": { "href": "/api/users" },
    "orders": { "href": "/api/users/1/orders" }
  }
}
```

---

## 4. Error Handling Strategy

### Centralized Error Handling

```java
@RestControllerAdvice
public class GlobalExceptionHandler {
    
    private static final Logger logger = LoggerFactory.getLogger(GlobalExceptionHandler.class);
    
    @ExceptionHandler(ResourceNotFoundException.class)
    public ResponseEntity<ErrorResponse> handleResourceNotFound(
        ResourceNotFoundException ex,
        WebRequest request
    ) {
        logger.warn("Resource not found: {}", ex.getMessage());
        
        ErrorResponse error = ErrorResponse.builder()
            .timestamp(LocalDateTime.now())
            .status(HttpStatus.NOT_FOUND.value())
            .error("Not Found")
            .message(ex.getMessage())
            .path(request.getDescription(false).replace("uri=", ""))
            .build();
        
        return ResponseEntity.status(HttpStatus.NOT_FOUND).body(error);
    }
    
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ValidationErrorResponse> handleValidation(
        MethodArgumentNotValidException ex
    ) {
        Map<String, String> errors = new HashMap<>();
        ex.getBindingResult().getFieldErrors().forEach(error ->
            errors.put(error.getField(), error.getDefaultMessage())
        );
        
        ValidationErrorResponse response = ValidationErrorResponse.builder()
            .timestamp(LocalDateTime.now())
            .status(HttpStatus.BAD_REQUEST.value())
            .message("Validation failed")
            .errors(errors)
            .build();
        
        return ResponseEntity.badRequest().body(response);
    }
    
    @ExceptionHandler(Exception.class)
    public ResponseEntity<ErrorResponse> handleGenericException(
        Exception ex,
        WebRequest request
    ) {
        logger.error("Unexpected error", ex);
        
        ErrorResponse error = ErrorResponse.builder()
            .timestamp(LocalDateTime.now())
            .status(HttpStatus.INTERNAL_SERVER_ERROR.value())
            .error("Internal Server Error")
            .message("An unexpected error occurred")
            .path(request.getDescription(false).replace("uri=", ""))
            .build();
        
        return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR).body(error);
    }
}

@Builder
@Data
class ErrorResponse {
    private LocalDateTime timestamp;
    private int status;
    private String error;
    private String message;
    private String path;
}

@Builder
@Data
class ValidationErrorResponse {
    private LocalDateTime timestamp;
    private int status;
    private String message;
    private Map<String, String> errors;
}
```

---

## 5. Logging

### Logging Configuration

```properties
# application.properties

# Root logger level
logging.level.root=INFO

# Package-specific levels
logging.level.com.example=DEBUG
logging.level.org.springframework.web=DEBUG
logging.level.org.hibernate.SQL=DEBUG
logging.level.org.hibernate.type.descriptor.sql.BasicBinder=TRACE

# Log file
logging.file.name=logs/application.log
logging.file.max-size=10MB
logging.file.max-history=30

# Pattern
logging.pattern.console=%d{yyyy-MM-dd HH:mm:ss} - %msg%n
logging.pattern.file=%d{yyyy-MM-dd HH:mm:ss} [%thread] %-5level %logger{36} - %msg%n
```

### Logging Best Practices

```java
@Service
public class UserService {
    
    private static final Logger logger = LoggerFactory.getLogger(UserService.class);
    
    public User createUser(CreateUserRequest request) {
        logger.info("Creating user with email: {}", request.getEmail());
        
        try {
            User user = new User(request.getName(), request.getEmail());
            User saved = userRepository.save(user);
            
            logger.info("User created successfully: id={}", saved.getId());
            return saved;
            
        } catch (DuplicateEmailException e) {
            logger.warn("Duplicate email attempted: {}", request.getEmail());
            throw e;
        } catch (Exception e) {
            logger.error("Error creating user: {}", request.getEmail(), e);
            throw new UserCreationException("Failed to create user", e);
        }
    }
    
    public User findById(Long id) {
        logger.debug("Finding user by id: {}", id);
        
        return userRepository.findById(id)
            .orElseThrow(() -> {
                logger.warn("User not found: id={}", id);
                return new UserNotFoundException(id);
            });
    }
}
```

### Structured Logging (JSON)

```xml
<!-- logback-spring.xml -->
<configuration>
    <appender name="JSON" class="ch.qos.logback.core.ConsoleAppender">
        <encoder class="net.logstash.logback.encoder.LogstashEncoder"/>
    </appender>
    
    <root level="INFO">
        <appender-ref ref="JSON"/>
    </root>
</configuration>
```

---

## 6. Performance Considerations

### 1. Database Optimization

```java
// Use projections for read-only queries
public interface UserProjection {
    Long getId();
    String getName();
}

@Repository
public interface UserRepository extends JpaRepository<User, Long> {
    List<UserProjection> findAllProjectedBy();
}

// Use @EntityGraph to avoid N+1 queries
@Entity
public class User {
    @OneToMany(mappedBy = "user")
    private List<Order> orders;
}

@Repository
public interface UserRepository extends JpaRepository<User, Long> {
    @EntityGraph(attributePaths = "orders")
    Optional<User> findWithOrdersById(Long id);
}

// Use batch fetching
@Entity
public class User {
    @OneToMany(fetch = FetchType.LAZY)
    @BatchSize(size = 10)
    private List<Order> orders;
}
```

### 2. Caching

```java
@Service
public class UserService {
    
    @Cacheable(value = "users", key = "#id")
    public User findById(Long id) {
        return userRepository.findById(id).orElse(null);
    }
    
    @CachePut(value = "users", key = "#result.id")
    public User update(User user) {
        return userRepository.save(user);
    }
    
    @CacheEvict(value = "users", key = "#id")
    public void delete(Long id) {
        userRepository.deleteById(id);
    }
}
```

### 3. Async Processing

```java
@Service
public class EmailService {
    
    @Async
    public CompletableFuture<Void> sendWelcomeEmail(User user) {
        // Send email asynchronously
        emailClient.send(user.getEmail(), "Welcome!");
        return CompletableFuture.completedFuture(null);
    }
}

@Configuration
@EnableAsync
public class AsyncConfig {
    
    @Bean
    public Executor taskExecutor() {
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        executor.setCorePoolSize(5);
        executor.setMaxPoolSize(10);
        executor.setQueueCapacity(100);
        executor.setThreadNamePrefix("async-");
        executor.initialize();
        return executor;
    }
}
```

---

## 7. Scaling Spring Boot Applications

### Horizontal Scaling

```
┌──────────────┐
│ Load Balancer│
└──────────────┘
       │
   ┌───┴───┬───────┬───────┐
   │       │       │       │
┌──▼──┐ ┌──▼──┐ ┌──▼──┐ ┌──▼──┐
│App 1│ │App 2│ │App 3│ │App 4│
└─────┘ └─────┘ └─────┘ └─────┘
```

### Stateless Design

```java
// BAD - Stateful (doesn't scale)
@RestController
public class UserController {
    private User currentUser; // Shared state!
    
    @GetMapping("/current")
    public User getCurrentUser() {
        return currentUser; // Different on each instance!
    }
}

// GOOD - Stateless (scales)
@RestController
public class UserController {
    
    @GetMapping("/current")
    public User getCurrentUser(@AuthenticationPrincipal UserDetails userDetails) {
        return userService.findByUsername(userDetails.getUsername());
    }
}
```

### Session Management

```properties
# Use Redis for distributed sessions
spring.session.store-type=redis
spring.redis.host=localhost
spring.redis.port=6379
```

### Health Checks

```java
@Component
public class CustomHealthIndicator implements HealthIndicator {
    
    @Override
    public Health health() {
        // Check external dependencies
        if (isDatabaseUp() && isRedisUp()) {
            return Health.up()
                .withDetail("database", "available")
                .withDetail("redis", "available")
                .build();
        }
        return Health.down()
            .withDetail("error", "Service unavailable")
            .build();
    }
}
```

---

## Module 10 Summary

### Production Checklist

- [ ] Layered architecture implemented
- [ ] Proper error handling with @RestControllerAdvice
- [ ] Logging configured (INFO in prod, DEBUG in dev)
- [ ] Caching for expensive operations
- [ ] Database queries optimized (no N+1)
- [ ] Async processing for long-running tasks
- [ ] Health checks configured
- [ ] Metrics enabled (Actuator)
- [ ] Security implemented (authentication, authorization)
- [ ] API versioning strategy
- [ ] Documentation (Swagger/OpenAPI)
- [ ] Tests written (unit + integration)
- [ ] CI/CD pipeline configured

### 🎯 Final Interview Tip

**Q: "How do you design a production-ready Spring Boot application?"**

**A:** "I follow these principles:

**Architecture:**
- Layered architecture (Controller → Service → Repository)
- Clear separation of concerns
- Domain-driven design for complex domains

**API Design:**
- RESTful principles (proper HTTP methods and status codes)
- Versioning strategy (URL or header-based)
- Pagination and sorting for collections
- Comprehensive error responses

**Performance:**
- Database optimization (projections, @EntityGraph, batch fetching)
- Caching for expensive operations
- Async processing for non-blocking operations
- Connection pooling (HikariCP)

**Reliability:**
- Global exception handling
- Proper logging (structured, different levels)
- Health checks and metrics (Spring Actuator)
- Transaction management

**Scalability:**
- Stateless design
- Distributed session management (Redis)
- Horizontal scaling capability
- Database read replicas

**Security:**
- Authentication and authorization (Spring Security)
- Input validation
- SQL injection prevention (JPA)
- HTTPS in production

**Testing:**
- Unit tests for business logic
- Integration tests for APIs
- 80%+ code coverage

This ensures the application is maintainable, scalable, and production-ready."

---

## 🎓 Course Completion

**Congratulations!** You've completed the comprehensive Spring Framework and Spring Boot course.

### What You've Learned

1. **Foundations**: Spring's purpose, history, and architecture
2. **Core Spring**: IoC, DI, bean lifecycle, scopes
3. **Internals**: How Spring works under the hood
4. **Spring MVC**: Web layer and request processing
5. **Spring Boot**: Auto-configuration and rapid development
6. **Data Access**: JPA, repositories, transactions
7. **Security**: Authentication, authorization, JWT
8. **Advanced**: AOP, events, scheduling, caching
9. **Testing**: Unit tests, integration tests, MockMvc
10. **Production**: Architecture, best practices, scaling

### Next Steps

- Build a complete project using all concepts
- Contribute to open-source Spring projects
- Explore Spring Cloud for microservices
- Learn Spring WebFlux for reactive programming
- Study Spring Batch for batch processing

### Resources

- [Spring Documentation](https://spring.io/docs)
- [Spring Guides](https://spring.io/guides)
- [Baeldung Spring Tutorials](https://www.baeldung.com/spring-tutorial)
- [Spring Boot Reference](https://docs.spring.io/spring-boot/docs/current/reference/html/)

**You are now ready to:**
- Build production-ready Spring Boot applications
- Confidently explain Spring internals in interviews
- Pass technical audits and architecture reviews
- Mentor junior developers on Spring

**Good luck on your Spring journey!** 🚀
