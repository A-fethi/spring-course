# Module 8: Advanced Concepts

## Overview

Advanced Spring features for production applications.

## Table of Contents

1. [AOP Use Cases](#1-aop-use-cases)
2. [Event Handling](#2-event-handling)
3. [Scheduling](#3-scheduling)
4. [Caching](#4-caching)
5. [Exception Handling (Global)](#5-exception-handling-global)

---

## 1. AOP Use Cases

### Logging Aspect

```java
@Aspect
@Component
public class LoggingAspect {
    
    private static final Logger logger = LoggerFactory.getLogger(LoggingAspect.class);
    
    @Around("@annotation(Loggable)")
    public Object logExecutionTime(ProceedingJoinPoint joinPoint) throws Throwable {
        long start = System.currentTimeMillis();
        
        logger.info("Executing: {}", joinPoint.getSignature());
        
        try {
            Object result = joinPoint.proceed();
            long duration = System.currentTimeMillis() - start;
            logger.info("Completed: {} in {} ms", joinPoint.getSignature(), duration);
            return result;
        } catch (Exception e) {
            logger.error("Exception in: {}", joinPoint.getSignature(), e);
            throw e;
        }
    }
}

@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface Loggable { }
```

### Performance Monitoring

```java
@Aspect
@Component
public class PerformanceAspect {
    
    @Around("execution(* com.example.service.*.*(..))")
    public Object monitorPerformance(ProceedingJoinPoint joinPoint) throws Throwable {
        long start = System.currentTimeMillis();
        Object result = joinPoint.proceed();
        long duration = System.currentTimeMillis() - start;
        
        if (duration > 1000) {
            logger.warn("Slow method: {} took {} ms", joinPoint.getSignature(), duration);
        }
        
        return result;
    }
}
```

---

## 2. Event Handling

### Custom Events

```java
// Event
public class UserRegisteredEvent extends ApplicationEvent {
    private final User user;
    
    public UserRegisteredEvent(Object source, User user) {
        super(source);
        this.user = user;
    }
    
    public User getUser() {
        return user;
    }
}

// Publisher
@Service
public class UserService {
    
    @Autowired
    private ApplicationEventPublisher eventPublisher;
    
    public User registerUser(User user) {
        User savedUser = userRepository.save(user);
        
        // Publish event
        eventPublisher.publishEvent(new UserRegisteredEvent(this, savedUser));
        
        return savedUser;
    }
}

// Listener
@Component
public class UserEventListener {
    
    @EventListener
    public void handleUserRegistered(UserRegisteredEvent event) {
        User user = event.getUser();
        emailService.sendWelcomeEmail(user);
    }
    
    @EventListener
    @Async
    public void logUserRegistration(UserRegisteredEvent event) {
        logger.info("New user registered: {}", event.getUser().getEmail());
    }
}
```

### Spring Built-in Events

```java
@Component
public class ApplicationEventListener {
    
    @EventListener
    public void onApplicationReady(ApplicationReadyEvent event) {
        logger.info("Application is ready!");
    }
    
    @EventListener
    public void onContextRefreshed(ContextRefreshedEvent event) {
        logger.info("Context refreshed");
    }
    
    @EventListener
    public void onContextClosed(ContextClosedEvent event) {
        logger.info("Context closed - cleanup");
    }
}
```

---

## 3. Scheduling

### Enable Scheduling

```java
@Configuration
@EnableScheduling
public class SchedulingConfig {
}
```

### Scheduled Tasks

```java
@Component
public class ScheduledTasks {
    
    // Fixed rate: Execute every 5 seconds
    @Scheduled(fixedRate = 5000)
    public void taskWithFixedRate() {
        logger.info("Fixed rate task - {}", System.currentTimeMillis());
    }
    
    // Fixed delay: Wait 5 seconds after previous execution completes
    @Scheduled(fixedDelay = 5000)
    public void taskWithFixedDelay() {
        logger.info("Fixed delay task - {}", System.currentTimeMillis());
    }
    
    // Initial delay: Wait 10 seconds before first execution
    @Scheduled(initialDelay = 10000, fixedRate = 5000)
    public void taskWithInitialDelay() {
        logger.info("Task with initial delay");
    }
    
    // Cron expression: Every day at 2 AM
    @Scheduled(cron = "0 0 2 * * ?")
    public void taskWithCron() {
        logger.info("Cron task - cleanup old data");
    }
    
    // Cron: Every weekday at 9 AM
    @Scheduled(cron = "0 0 9 ? * MON-FRI")
    public void weekdayMorningTask() {
        logger.info("Weekday morning task");
    }
}
```

---

## 4. Caching

### Enable Caching

```java
@Configuration
@EnableCaching
public class CacheConfig {
    
    @Bean
    public CacheManager cacheManager() {
        return new ConcurrentMapCacheManager("users", "products");
    }
}
```

### Cache Annotations

```java
@Service
public class UserService {
    
    // Cache result
    @Cacheable(value = "users", key = "#id")
    public User findById(Long id) {
        logger.info("Fetching user from database: {}", id);
        return userRepository.findById(id).orElse(null);
    }
    
    // Update cache
    @CachePut(value = "users", key = "#user.id")
    public User update(User user) {
        return userRepository.save(user);
    }
    
    // Remove from cache
    @CacheEvict(value = "users", key = "#id")
    public void delete(Long id) {
        userRepository.deleteById(id);
    }
    
    // Clear entire cache
    @CacheEvict(value = "users", allEntries = true)
    public void clearCache() {
        logger.info("Cache cleared");
    }
    
    // Conditional caching
    @Cacheable(value = "users", key = "#id", condition = "#id > 10")
    public User findByIdConditional(Long id) {
        return userRepository.findById(id).orElse(null);
    }
}
```

---

## 5. Exception Handling (Global)

### Global Exception Handler

```java
@RestControllerAdvice
public class GlobalExceptionHandler {
    
    @ExceptionHandler(ResourceNotFoundException.class)
    public ResponseEntity<ErrorResponse> handleResourceNotFound(ResourceNotFoundException ex) {
        ErrorResponse error = new ErrorResponse(
            HttpStatus.NOT_FOUND.value(),
            ex.getMessage(),
            LocalDateTime.now()
        );
        return ResponseEntity.status(HttpStatus.NOT_FOUND).body(error);
    }
    
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<Map<String, String>> handleValidationExceptions(
        MethodArgumentNotValidException ex
    ) {
        Map<String, String> errors = new HashMap<>();
        ex.getBindingResult().getFieldErrors().forEach(error ->
            errors.put(error.getField(), error.getDefaultMessage())
        );
        return ResponseEntity.badRequest().body(errors);
    }
    
    @ExceptionHandler(Exception.class)
    public ResponseEntity<ErrorResponse> handleGenericException(Exception ex) {
        ErrorResponse error = new ErrorResponse(
            HttpStatus.INTERNAL_SERVER_ERROR.value(),
            "An error occurred: " + ex.getMessage(),
            LocalDateTime.now()
        );
        return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR).body(error);
    }
}

// Error Response DTO
public class ErrorResponse {
    private int status;
    private String message;
    private LocalDateTime timestamp;
    
    // Constructor, getters, setters
}
```

---

## Module 8 Summary

### Key Takeaways

1. **AOP**: Cross-cutting concerns (logging, monitoring)
2. **Events**: Decouple components with event-driven architecture
3. **Scheduling**: Execute tasks at fixed intervals or cron expressions
4. **Caching**: Improve performance with @Cacheable
5. **Exception Handling**: Centralized error handling with @RestControllerAdvice

**Continue to:** [Module 9: Testing](../09-testing/README.md)
