# Module 4: Spring MVC (Web Layer)

## Overview

Spring MVC is Spring's web framework for building web applications and REST APIs. Understanding the request-response flow is crucial for interviews and production work.

## Table of Contents

1. [MVC Architecture Explained](#1-mvc-architecture-explained)
2. [DispatcherServlet Flow](#2-dispatcherservlet-flow)
3. [Controllers, Services, Repositories](#3-controllers-services-repositories)
4. [Model, View, ViewResolver](#4-model-view-viewresolver)
5. [REST vs MVC](#5-rest-vs-mvc)
6. [Validation and Binding](#6-validation-and-binding)

---

## 1. MVC Architecture Explained

### What is MVC?

**MVC (Model-View-Controller)** is a design pattern that separates application into three components:

```
┌─────────────────────────────────────────────┐
│              MVC PATTERN                    │
├─────────────────────────────────────────────┤
│                                             │
│  ┌──────────┐      ┌──────────┐            │
│  │  Model   │◄─────│Controller│            │
│  │ (Data)   │      │ (Logic)  │            │
│  └──────────┘      └──────────┘            │
│       │                  │                  │
│       │                  │                  │
│       ▼                  ▼                  │
│  ┌──────────────────────────┐              │
│  │         View             │              │
│  │    (Presentation)        │              │
│  └──────────────────────────┘              │
│                                             │
└─────────────────────────────────────────────┘
```

**Components:**
- **Model**: Data and business logic
- **View**: Presentation layer (HTML, JSON)
- **Controller**: Handles requests, coordinates Model and View

### Spring MVC Architecture

```
HTTP Request
    ↓
DispatcherServlet (Front Controller)
    ↓
HandlerMapping (finds controller)
    ↓
Controller (handles request)
    ↓
Service Layer (business logic)
    ↓
Repository Layer (data access)
    ↓
Model (data)
    ↓
ViewResolver (finds view)
    ↓
View (renders response)
    ↓
HTTP Response
```

---

## 2. DispatcherServlet Flow

### Complete Request-Response Flow

```
1. Client sends HTTP request
   ↓
2. DispatcherServlet receives request
   ↓
3. DispatcherServlet asks HandlerMapping: "Which controller handles this URL?"
   ↓
4. HandlerMapping returns HandlerExecutionChain (controller + interceptors)
   ↓
5. DispatcherServlet asks HandlerAdapter: "Can you execute this controller?"
   ↓
6. HandlerAdapter executes controller method
   ↓
7. Controller processes request, returns ModelAndView
   ↓
8. DispatcherServlet asks ViewResolver: "Which view for this view name?"
   ↓
9. ViewResolver returns View object
   ↓
10. View renders response
   ↓
11. DispatcherServlet sends response to client
```

### Detailed Flow Diagram

```
┌──────────────────────────────────────────────────────────┐
│                    DispatcherServlet                     │
│  (Front Controller - Entry point for all requests)       │
└──────────────────────────────────────────────────────────┘
                         │
         ┌───────────────┼───────────────┐
         ▼               ▼               ▼
┌─────────────┐  ┌──────────────┐  ┌──────────────┐
│Handler      │  │Handler       │  │View          │
│Mapping      │  │Adapter       │  │Resolver      │
└─────────────┘  └──────────────┘  └──────────────┘
         │               │               │
         ▼               ▼               ▼
┌─────────────┐  ┌──────────────┐  ┌──────────────┐
│Controller   │  │Execute       │  │View          │
│             │  │Method        │  │(JSP/HTML)    │
└─────────────┘  └──────────────┘  └──────────────┘
```

### Code Example: Request Flow

```java
// 1. Client request
GET /users/123

// 2. DispatcherServlet receives request

// 3. HandlerMapping finds controller
@Controller
@RequestMapping("/users")
public class UserController {
    
    // 4. This method is selected
    @GetMapping("/{id}")
    public String getUser(@PathVariable Long id, Model model) {
        
        // 5. Call service layer
        User user = userService.findById(id);
        
        // 6. Add to model
        model.addAttribute("user", user);
        
        // 7. Return view name
        return "user-details"; // ViewResolver will find user-details.jsp
    }
}

// 8. ViewResolver resolves view name
// "user-details" → "/WEB-INF/views/user-details.jsp"

// 9. View renders
<!-- user-details.jsp -->
<html>
<body>
    <h1>User: ${user.name}</h1>
    <p>Email: ${user.email}</p>
</body>
</html>

// 10. Response sent to client
```

### 🔍 Under the Hood: DispatcherServlet

```java
public class DispatcherServlet extends HttpServlet {
    
    private List<HandlerMapping> handlerMappings;
    private List<HandlerAdapter> handlerAdapters;
    private List<ViewResolver> viewResolvers;
    
    @Override
    protected void doDispatch(HttpServletRequest request, HttpServletResponse response) {
        
        // 1. Get handler (controller method)
        HandlerExecutionChain handler = getHandler(request);
        
        if (handler == null) {
            response.sendError(404);
            return;
        }
        
        // 2. Get adapter for this handler
        HandlerAdapter adapter = getHandlerAdapter(handler);
        
        // 3. Execute interceptors (pre-processing)
        if (!handler.applyPreHandle(request, response)) {
            return;
        }
        
        // 4. Execute controller method
        ModelAndView mv = adapter.handle(request, response, handler);
        
        // 5. Execute interceptors (post-processing)
        handler.applyPostHandle(request, response, mv);
        
        // 6. Render view
        render(mv, request, response);
        
        // 7. Execute interceptors (after completion)
        handler.triggerAfterCompletion(request, response, null);
    }
    
    private HandlerExecutionChain getHandler(HttpServletRequest request) {
        for (HandlerMapping mapping : handlerMappings) {
            HandlerExecutionChain handler = mapping.getHandler(request);
            if (handler != null) {
                return handler;
            }
        }
        return null;
    }
    
    private void render(ModelAndView mv, HttpServletRequest request, 
                       HttpServletResponse response) {
        // Resolve view name to View object
        View view = resolveViewName(mv.getViewName());
        
        // Render view with model data
        view.render(mv.getModel(), request, response);
    }
}
```

---

## 3. Controllers, Services, Repositories

### Layered Architecture

```
┌─────────────────────────────────────┐
│     Presentation Layer              │
│     @Controller / @RestController   │
│  - Handle HTTP requests             │
│  - Validate input                   │
│  - Return responses                 │
└─────────────────────────────────────┘
              ↓
┌─────────────────────────────────────┐
│     Business Logic Layer            │
│     @Service                        │
│  - Business rules                   │
│  - Transactions                     │
│  - Orchestration                    │
└─────────────────────────────────────┘
              ↓
┌─────────────────────────────────────┐
│     Data Access Layer               │
│     @Repository                     │
│  - Database operations              │
│  - Query execution                  │
│  - Data mapping                     │
└─────────────────────────────────────┘
              ↓
┌─────────────────────────────────────┐
│     Database                        │
└─────────────────────────────────────┘
```

### Controller Layer

```java
@RestController
@RequestMapping("/api/users")
public class UserController {
    
    private final UserService userService;
    
    @Autowired
    public UserController(UserService userService) {
        this.userService = userService;
    }
    
    // GET /api/users
    @GetMapping
    public List<User> getAllUsers() {
        return userService.findAll();
    }
    
    // GET /api/users/123
    @GetMapping("/{id}")
    public User getUser(@PathVariable Long id) {
        return userService.findById(id);
    }
    
    // POST /api/users
    @PostMapping
    public User createUser(@RequestBody @Valid User user) {
        return userService.create(user);
    }
    
    // PUT /api/users/123
    @PutMapping("/{id}")
    public User updateUser(@PathVariable Long id, @RequestBody @Valid User user) {
        return userService.update(id, user);
    }
    
    // DELETE /api/users/123
    @DeleteMapping("/{id}")
    public void deleteUser(@PathVariable Long id) {
        userService.delete(id);
    }
}
```

### Service Layer

```java
@Service
public class UserService {
    
    private final UserRepository userRepository;
    private final EmailService emailService;
    
    @Autowired
    public UserService(UserRepository userRepository, EmailService emailService) {
        this.userRepository = userRepository;
        this.emailService = emailService;
    }
    
    public List<User> findAll() {
        return userRepository.findAll();
    }
    
    public User findById(Long id) {
        return userRepository.findById(id)
            .orElseThrow(() -> new UserNotFoundException(id));
    }
    
    @Transactional
    public User create(User user) {
        // Business logic
        validateUser(user);
        
        // Save user
        User savedUser = userRepository.save(user);
        
        // Send welcome email
        emailService.sendWelcomeEmail(savedUser);
        
        return savedUser;
    }
    
    @Transactional
    public User update(Long id, User user) {
        User existingUser = findById(id);
        existingUser.setName(user.getName());
        existingUser.setEmail(user.getEmail());
        return userRepository.save(existingUser);
    }
    
    @Transactional
    public void delete(Long id) {
        User user = findById(id);
        userRepository.delete(user);
    }
    
    private void validateUser(User user) {
        if (userRepository.existsByEmail(user.getEmail())) {
            throw new DuplicateEmailException(user.getEmail());
        }
    }
}
```

### Repository Layer

```java
@Repository
public interface UserRepository extends JpaRepository<User, Long> {
    
    // Spring Data JPA generates implementation
    Optional<User> findByEmail(String email);
    
    boolean existsByEmail(String email);
    
    List<User> findByNameContaining(String name);
    
    @Query("SELECT u FROM User u WHERE u.active = true")
    List<User> findActiveUsers();
}
```

---

## 4. Model, View, ViewResolver

### Model

```java
@Controller
public class UserController {
    
    @GetMapping("/users/{id}")
    public String getUser(@PathVariable Long id, Model model) {
        User user = userService.findById(id);
        
        // Add attributes to model
        model.addAttribute("user", user);
        model.addAttribute("title", "User Details");
        
        return "user-details"; // View name
    }
    
    // Alternative: ModelAndView
    @GetMapping("/users/{id}/profile")
    public ModelAndView getUserProfile(@PathVariable Long id) {
        User user = userService.findById(id);
        
        ModelAndView mav = new ModelAndView("user-profile");
        mav.addObject("user", user);
        mav.addObject("title", "User Profile");
        
        return mav;
    }
}
```

### View (JSP Example)

```jsp
<!-- user-details.jsp -->
<%@ page contentType="text/html;charset=UTF-8" language="java" %>
<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core" %>
<html>
<head>
    <title>${title}</title>
</head>
<body>
    <h1>User Details</h1>
    <p>Name: ${user.name}</p>
    <p>Email: ${user.email}</p>
    <p>Active: ${user.active}</p>
</body>
</html>
```

### ViewResolver Configuration

```java
@Configuration
public class WebConfig implements WebMvcConfigurer {
    
    @Bean
    public ViewResolver viewResolver() {
        InternalResourceViewResolver resolver = new InternalResourceViewResolver();
        resolver.setPrefix("/WEB-INF/views/");
        resolver.setSuffix(".jsp");
        return resolver;
    }
}

// View name "user-details" resolves to:
// /WEB-INF/views/user-details.jsp
```

---

## 5. REST vs MVC

### Traditional MVC (Returns Views)

```java
@Controller
@RequestMapping("/users")
public class UserController {
    
    @GetMapping
    public String listUsers(Model model) {
        List<User> users = userService.findAll();
        model.addAttribute("users", users);
        return "user-list"; // Returns JSP view
    }
}
```

### REST API (Returns Data)

```java
@RestController // @Controller + @ResponseBody
@RequestMapping("/api/users")
public class UserRestController {
    
    @GetMapping
    public List<User> listUsers() {
        return userService.findAll(); // Returns JSON
    }
}
```

### Comparison

| Feature | MVC | REST |
|---------|-----|------|
| **Annotation** | @Controller | @RestController |
| **Returns** | View name (String) | Data (JSON/XML) |
| **Response** | HTML page | JSON/XML |
| **Use Case** | Server-side rendering | API for SPA/Mobile |
| **@ResponseBody** | On each method | Implicit |

---

## 6. Validation and Binding

### Bean Validation

```java
// Entity with validation
public class User {
    
    @NotNull(message = "Name is required")
    @Size(min = 2, max = 50, message = "Name must be between 2 and 50 characters")
    private String name;
    
    @NotNull(message = "Email is required")
    @Email(message = "Email must be valid")
    private String email;
    
    @Min(value = 18, message = "Age must be at least 18")
    @Max(value = 120, message = "Age must be less than 120")
    private Integer age;
    
    @Pattern(regexp = "^\\+?[0-9]{10,15}$", message = "Invalid phone number")
    private String phone;
    
    // Getters and setters
}

// Controller with validation
@RestController
@RequestMapping("/api/users")
public class UserController {
    
    @PostMapping
    public ResponseEntity<?> createUser(@RequestBody @Valid User user, 
                                       BindingResult result) {
        if (result.hasErrors()) {
            Map<String, String> errors = new HashMap<>();
            result.getFieldErrors().forEach(error -> 
                errors.put(error.getField(), error.getDefaultMessage())
            );
            return ResponseEntity.badRequest().body(errors);
        }
        
        User savedUser = userService.create(user);
        return ResponseEntity.ok(savedUser);
    }
}
```

### Custom Validator

```java
// Custom annotation
@Target({ElementType.FIELD})
@Retention(RetentionPolicy.RUNTIME)
@Constraint(validatedBy = UniqueEmailValidator.class)
public @interface UniqueEmail {
    String message() default "Email already exists";
    Class<?>[] groups() default {};
    Class<? extends Payload>[] payload() default {};
}

// Validator implementation
public class UniqueEmailValidator implements ConstraintValidator<UniqueEmail, String> {
    
    @Autowired
    private UserRepository userRepository;
    
    @Override
    public boolean isValid(String email, ConstraintValidatorContext context) {
        if (email == null) {
            return true;
        }
        return !userRepository.existsByEmail(email);
    }
}

// Usage
public class User {
    @UniqueEmail
    @Email
    private String email;
}
```

### Global Exception Handler

```java
@RestControllerAdvice
public class GlobalExceptionHandler {
    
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
    
    @ExceptionHandler(UserNotFoundException.class)
    public ResponseEntity<String> handleUserNotFound(UserNotFoundException ex) {
        return ResponseEntity.status(HttpStatus.NOT_FOUND).body(ex.getMessage());
    }
    
    @ExceptionHandler(Exception.class)
    public ResponseEntity<String> handleGenericException(Exception ex) {
        return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR)
            .body("An error occurred: " + ex.getMessage());
    }
}
```

---

## Module 4 Summary

### Key Takeaways

1. **MVC Pattern**: Model (data), View (presentation), Controller (logic)
2. **DispatcherServlet**: Front controller that coordinates request processing
3. **Layers**: Controller → Service → Repository
4. **REST vs MVC**: REST returns data (JSON), MVC returns views (HTML)
5. **Validation**: Use @Valid and Bean Validation annotations

### 🎯 Interview Tip

**Q: "Explain the Spring MVC request flow."**

**A:** "When a request comes in:

1. **DispatcherServlet** receives the request (front controller)
2. **HandlerMapping** finds the appropriate controller method
3. **HandlerAdapter** executes the controller method
4. **Controller** processes request, calls service layer
5. **Service** contains business logic, calls repository
6. **Repository** accesses database
7. Controller returns **ModelAndView** (or data for REST)
8. **ViewResolver** resolves view name to actual view
9. **View** renders response
10. DispatcherServlet sends response to client

**For REST APIs:**
- Use @RestController (returns JSON/XML)
- Skip ViewResolver step
- Response body is serialized directly

**Layered architecture:**
- **Controller**: HTTP handling, validation
- **Service**: Business logic, transactions
- **Repository**: Data access

This separation ensures clean, maintainable code."

**Continue to:** [Module 5: Spring Boot Deep Dive](../05-spring-boot/README.md)
