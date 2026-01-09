# Module 2: Core Spring Framework (DEEP DIVE)

## Overview

This is the **most critical module** in the entire course. The Core Spring Framework is the foundation upon which everything else is built. Master this, and you'll understand how Spring really works under the hood.

## Table of Contents

1. [Inversion of Control (IoC)](#1-inversion-of-control-ioc)
2. [Dependency Injection (DI)](#2-dependency-injection-di)
3. [Constructor vs Setter vs Field Injection](#3-constructor-vs-setter-vs-field-injection)
4. [ApplicationContext vs BeanFactory](#4-applicationcontext-vs-beanfactory)
5. [Bean Lifecycle](#5-bean-lifecycle)
6. [Bean Scopes](#6-bean-scopes)
7. [Annotations vs XML Configuration](#7-annotations-vs-xml-configuration)
8. [Component Scanning](#8-component-scanning)

---

## 1. Inversion of Control (IoC)

### What is Inversion of Control?

**IoC** is a design principle where the control of object creation and management is **inverted** from the application code to a framework or container.

### Traditional Approach (No IoC)

```java
// YOU control object creation
public class UserService {
    private UserRepository userRepository;
    
    public UserService() {
        // YOU create the dependency
        this.userRepository = new UserRepositoryImpl();
    }
    
    public User findUser(Long id) {
        return userRepository.findById(id);
    }
}

public class Application {
    public static void main(String[] args) {
        // YOU create everything
        UserService userService = new UserService();
        User user = userService.findUser(1L);
    }
}
```

**Problems:**
- ❌ Tight coupling: `UserService` is tied to `UserRepositoryImpl`
- ❌ Hard to test: Can't inject a mock repository
- ❌ Hard to change: Switching implementations requires code changes
- ❌ YOU manage lifecycle: You create, you destroy

### IoC Approach (Spring)

```java
// Spring controls object creation
@Service
public class UserService {
    private final UserRepository userRepository;
    
    // Spring injects the dependency
    @Autowired
    public UserService(UserRepository userRepository) {
        this.userRepository = userRepository;
    }
    
    public User findUser(Long id) {
        return userRepository.findById(id);
    }
}

@SpringBootApplication
public class Application {
    public static void main(String[] args) {
        ApplicationContext context = SpringApplication.run(Application.class, args);
        
        // Spring creates and manages everything
        UserService userService = context.getBean(UserService.class);
        User user = userService.findUser(1L);
    }
}
```

**Benefits:**
- ✅ Loose coupling: `UserService` depends on interface, not implementation
- ✅ Easy to test: Can inject mock implementations
- ✅ Easy to change: Switch implementations via configuration
- ✅ Spring manages lifecycle: Creation, initialization, destruction

### The "Inversion" Explained

```
Traditional Flow:
    Application Code → Creates Objects → Uses Objects
    (You are in control)

IoC Flow:
    Spring Container → Creates Objects → Injects into Application
    (Framework is in control)
```

### Real-World Analogy

**Without IoC (Traditional):**
You're building a house and you:
- Make your own bricks
- Mix your own cement
- Create your own tools
- Assemble everything yourself

**With IoC (Spring):**
You hire a contractor (Spring Container):
- You specify what you need (configuration)
- Contractor provides materials (beans)
- Contractor assembles everything (dependency injection)
- You just use the finished house (application logic)

### 💡 Key Concept: Hollywood Principle

**"Don't call us, we'll call you"**

In traditional programming:
```java
// You call the framework
MyObject obj = new MyObject();
obj.doSomething();
```

In IoC:
```java
// Framework calls you
@Component
public class MyObject {
    @PostConstruct
    public void init() {
        // Spring calls this when ready
    }
}
```

### 🔍 Under the Hood: How IoC Works

```
1. Application Starts
   ↓
2. Spring scans for components (@Component, @Service, etc.)
   ↓
3. Spring creates BeanDefinitions (metadata about beans)
   ↓
4. Spring creates IoC Container (ApplicationContext)
   ↓
5. Container instantiates beans
   ↓
6. Container injects dependencies
   ↓
7. Container manages bean lifecycle
   ↓
8. Application uses beans
   ↓
9. Container destroys beans on shutdown
```

### 🎯 Interview Tip

**Q: "What is Inversion of Control?"**

**A:** "Inversion of Control is a design principle where the control of object creation and lifecycle management is inverted from the application code to a framework or container.

In traditional programming, your code creates and manages objects using `new`. With IoC, you declare what you need (via annotations or configuration), and the Spring container creates, configures, and injects those objects for you.

**Benefits:**
1. **Loose coupling**: Components depend on abstractions, not concrete implementations
2. **Testability**: Easy to inject mocks for testing
3. **Maintainability**: Change implementations without modifying code
4. **Lifecycle management**: Container handles initialization and cleanup

It's called 'inversion' because the flow of control is reversed—instead of your code calling the framework, the framework calls your code."

---

## 2. Dependency Injection (DI)

### What is Dependency Injection?

**Dependency Injection** is a pattern where an object's dependencies are provided (injected) by an external entity rather than created by the object itself.

**DI is the primary mechanism to achieve IoC in Spring.**

### Understanding Dependencies

```java
public class OrderService {
    // OrderService DEPENDS ON these objects
    private UserService userService;
    private ProductService productService;
    private PaymentService paymentService;
    
    // These are DEPENDENCIES
}
```

### Without Dependency Injection

```java
public class OrderService {
    private UserService userService;
    private ProductService productService;
    
    public OrderService() {
        // Creating dependencies inside the class
        this.userService = new UserServiceImpl();
        this.productService = new ProductServiceImpl();
    }
    
    public Order createOrder(OrderRequest request) {
        User user = userService.findById(request.getUserId());
        Product product = productService.findById(request.getProductId());
        return new Order(user, product);
    }
}
```

**Problems:**
- ❌ Tight coupling to concrete implementations
- ❌ Cannot test with mocks
- ❌ Hard to change implementations
- ❌ Violates Single Responsibility Principle (class creates AND uses dependencies)

### With Dependency Injection

```java
@Service
public class OrderService {
    private final UserService userService;
    private final ProductService productService;
    
    // Dependencies are INJECTED via constructor
    @Autowired
    public OrderService(UserService userService, ProductService productService) {
        this.userService = userService;
        this.productService = productService;
    }
    
    public Order createOrder(OrderRequest request) {
        User user = userService.findById(request.getUserId());
        Product product = productService.findById(request.getProductId());
        return new Order(user, product);
    }
}
```

**Benefits:**
- ✅ Loose coupling (depends on interfaces)
- ✅ Easy to test (inject mocks)
- ✅ Easy to change (configure different implementations)
- ✅ Follows Single Responsibility Principle

### Types of Dependency Injection

Spring supports three types of DI:

#### 1. Constructor Injection (Recommended)

```java
@Service
public class UserService {
    private final UserRepository userRepository;
    private final EmailService emailService;
    
    // Dependencies injected via constructor
    @Autowired // Optional if only one constructor
    public UserService(UserRepository userRepository, EmailService emailService) {
        this.userRepository = userRepository;
        this.emailService = emailService;
    }
}
```

**Advantages:**
- ✅ Immutable (final fields)
- ✅ Required dependencies are clear
- ✅ Easy to test (just call constructor)
- ✅ Prevents NullPointerException
- ✅ Supports circular dependency detection

#### 2. Setter Injection

```java
@Service
public class UserService {
    private UserRepository userRepository;
    private EmailService emailService;
    
    // Dependencies injected via setters
    @Autowired
    public void setUserRepository(UserRepository userRepository) {
        this.userRepository = userRepository;
    }
    
    @Autowired
    public void setEmailService(EmailService emailService) {
        this.emailService = emailService;
    }
}
```

**Use Cases:**
- Optional dependencies
- Reconfiguration after construction
- Circular dependencies (not recommended)

**Disadvantages:**
- ❌ Mutable (can be changed after creation)
- ❌ Can lead to partially initialized objects
- ❌ Dependencies not obvious

#### 3. Field Injection (Not Recommended)

```java
@Service
public class UserService {
    @Autowired
    private UserRepository userRepository;
    
    @Autowired
    private EmailService emailService;
}
```

**Why it's popular:**
- Less boilerplate code
- Looks cleaner

**Why it's BAD:**
- ❌ Cannot make fields final (mutability)
- ❌ Hard to test (need reflection or Spring context)
- ❌ Hides dependencies (not clear from constructor)
- ❌ Violates encapsulation
- ❌ Cannot detect circular dependencies easily

### 🔍 Under the Hood: How DI Works

```
1. Spring creates BeanDefinition for OrderService
   ↓
2. Spring analyzes constructor parameters
   ↓
3. Spring looks for beans of type UserService and ProductService
   ↓
4. Spring creates those beans (if not already created)
   ↓
5. Spring calls OrderService constructor with those beans
   ↓
6. OrderService instance is created with dependencies injected
   ↓
7. Spring stores OrderService bean in container
```

**Example Flow:**

```java
// What you write
@Service
public class OrderService {
    private final UserService userService;
    
    public OrderService(UserService userService) {
        this.userService = userService;
    }
}

// What Spring does (simplified)
public class SpringContainer {
    private Map<String, Object> beans = new HashMap<>();
    
    public void createBeans() {
        // 1. Create UserService first (no dependencies)
        UserService userService = new UserServiceImpl();
        beans.put("userService", userService);
        
        // 2. Create OrderService with UserService injected
        OrderService orderService = new OrderService(userService);
        beans.put("orderService", orderService);
    }
    
    public <T> T getBean(Class<T> type) {
        return (T) beans.values().stream()
            .filter(bean -> type.isInstance(bean))
            .findFirst()
            .orElse(null);
    }
}
```

### Dependency Resolution

**Simple Dependency Graph:**
```
OrderService
    ↓ depends on
UserService
    ↓ depends on
UserRepository
    ↓ depends on
DataSource
```

**Spring's Resolution Order:**
1. Create DataSource (no dependencies)
2. Create UserRepository (inject DataSource)
3. Create UserService (inject UserRepository)
4. Create OrderService (inject UserService)

**Complex Dependency Graph:**
```
OrderService
    ├─→ UserService
    │       └─→ UserRepository
    │               └─→ DataSource
    └─→ ProductService
            └─→ ProductRepository
                    └─→ DataSource (same instance)
```

Spring creates each bean once and reuses it (singleton by default).

### Circular Dependencies

**Problem:**
```java
@Service
public class ServiceA {
    private final ServiceB serviceB;
    
    @Autowired
    public ServiceA(ServiceB serviceB) {
        this.serviceB = serviceB;
    }
}

@Service
public class ServiceB {
    private final ServiceA serviceA;
    
    @Autowired
    public ServiceB(ServiceA serviceA) {
        this.serviceA = serviceA;
    }
}

// Spring cannot create either:
// - To create ServiceA, needs ServiceB
// - To create ServiceB, needs ServiceA
// Result: BeanCurrentlyInCreationException
```

**Solutions:**

**1. Redesign (Best)**
```java
// Extract common logic to a third service
@Service
public class SharedService {
    // Common logic
}

@Service
public class ServiceA {
    private final SharedService sharedService;
    
    @Autowired
    public ServiceA(SharedService sharedService) {
        this.sharedService = sharedService;
    }
}

@Service
public class ServiceB {
    private final SharedService sharedService;
    
    @Autowired
    public ServiceB(SharedService sharedService) {
        this.sharedService = sharedService;
    }
}
```

**2. Use @Lazy (Workaround)**
```java
@Service
public class ServiceA {
    private final ServiceB serviceB;
    
    @Autowired
    public ServiceA(@Lazy ServiceB serviceB) {
        this.serviceB = serviceB; // Proxy injected, real bean created later
    }
}
```

**3. Setter Injection (Not Recommended)**
```java
@Service
public class ServiceA {
    private ServiceB serviceB;
    
    @Autowired
    public void setServiceB(ServiceB serviceB) {
        this.serviceB = serviceB;
    }
}
```

### 💡 Key Concept: Dependency Injection vs Service Locator

**Service Locator Pattern (Anti-pattern in Spring):**
```java
@Service
public class OrderService {
    public Order createOrder(OrderRequest request) {
        // Pulling dependencies from container
        UserService userService = ApplicationContextProvider.getBean(UserService.class);
        ProductService productService = ApplicationContextProvider.getBean(ProductService.class);
        
        // Use services...
    }
}
```

**Why it's bad:**
- ❌ Hides dependencies
- ❌ Hard to test
- ❌ Couples code to Spring

**Proper Dependency Injection:**
```java
@Service
public class OrderService {
    private final UserService userService;
    private final ProductService productService;
    
    @Autowired
    public OrderService(UserService userService, ProductService productService) {
        this.userService = userService;
        this.productService = productService;
    }
}
```

### 🎯 Interview Tip

**Q: "What is Dependency Injection and why is it important?"**

**A:** "Dependency Injection is a design pattern where an object's dependencies are provided (injected) by an external entity rather than created by the object itself. It's the primary mechanism Spring uses to achieve Inversion of Control.

**Three types in Spring:**
1. **Constructor Injection** (recommended): Dependencies injected via constructor
2. **Setter Injection**: Dependencies injected via setter methods
3. **Field Injection**: Dependencies injected directly into fields (not recommended)

**Benefits:**
1. **Loose coupling**: Depend on abstractions, not implementations
2. **Testability**: Easy to inject mocks for unit testing
3. **Flexibility**: Change implementations via configuration
4. **Single Responsibility**: Objects don't create their dependencies

**I always use constructor injection because:**
- Makes dependencies explicit and required
- Allows final fields (immutability)
- Easy to test without Spring
- Prevents NullPointerException

Field injection should be avoided as it makes testing difficult and hides dependencies."

---

## 3. Constructor vs Setter vs Field Injection

### Detailed Comparison

Let's examine all three approaches with the same example:

#### Scenario: UserService with Multiple Dependencies

```java
// Dependencies
public interface UserRepository { }
public interface EmailService { }
public interface ValidationService { }
```

### 1. Constructor Injection ✅ (RECOMMENDED)

```java
@Service
public class UserService {
    private final UserRepository userRepository;
    private final EmailService emailService;
    private final ValidationService validationService;
    
    // Single constructor - @Autowired is optional
    public UserService(
        UserRepository userRepository,
        EmailService emailService,
        ValidationService validationService
    ) {
        this.userRepository = userRepository;
        this.emailService = emailService;
        this.validationService = validationService;
    }
    
    public User createUser(UserRequest request) {
        validationService.validate(request);
        User user = new User(request);
        User savedUser = userRepository.save(user);
        emailService.sendWelcomeEmail(savedUser);
        return savedUser;
    }
}
```

**Testing:**
```java
class UserServiceTest {
    @Test
    void testCreateUser() {
        // Easy to test - no Spring needed
        UserRepository mockRepo = mock(UserRepository.class);
        EmailService mockEmail = mock(EmailService.class);
        ValidationService mockValidation = mock(ValidationService.class);
        
        // Just call constructor
        UserService userService = new UserService(mockRepo, mockEmail, mockValidation);
        
        // Test...
    }
}
```

**Advantages:**
- ✅ **Immutability**: Fields can be `final`
- ✅ **Required dependencies**: Clear from constructor signature
- ✅ **Testability**: Easy to instantiate in tests
- ✅ **Null safety**: Dependencies guaranteed to be set
- ✅ **Circular dependency detection**: Fails fast at startup
- ✅ **Thread safety**: Immutable after construction

**Disadvantages:**
- ❌ More verbose (but IDEs can generate)
- ❌ Many dependencies = long constructor (code smell - refactor needed)

### 2. Setter Injection

```java
@Service
public class UserService {
    private UserRepository userRepository;
    private EmailService emailService;
    private ValidationService validationService;
    
    @Autowired
    public void setUserRepository(UserRepository userRepository) {
        this.userRepository = userRepository;
    }
    
    @Autowired
    public void setEmailService(EmailService emailService) {
        this.emailService = emailService;
    }
    
    @Autowired
    public void setValidationService(ValidationService validationService) {
        this.validationService = validationService;
    }
    
    public User createUser(UserRequest request) {
        // Potential NullPointerException if setters not called
        validationService.validate(request);
        User user = new User(request);
        User savedUser = userRepository.save(user);
        emailService.sendWelcomeEmail(savedUser);
        return savedUser;
    }
}
```

**Testing:**
```java
class UserServiceTest {
    @Test
    void testCreateUser() {
        UserService userService = new UserService();
        
        // Must remember to call all setters
        userService.setUserRepository(mock(UserRepository.class));
        userService.setEmailService(mock(EmailService.class));
        userService.setValidationService(mock(ValidationService.class));
        
        // Test...
    }
}
```

**Advantages:**
- ✅ **Optional dependencies**: Can have default values
- ✅ **Reconfiguration**: Can change dependencies after creation
- ✅ **Circular dependencies**: Can resolve some circular dependencies

**Disadvantages:**
- ❌ **Mutability**: Fields cannot be `final`
- ❌ **Partial initialization**: Object can be in invalid state
- ❌ **Hidden dependencies**: Not clear which are required
- ❌ **Testing complexity**: Must remember to call all setters
- ❌ **NullPointerException risk**: If setter not called

**When to use:**
- Optional dependencies with sensible defaults
- JMX-managed beans that need reconfiguration
- Legacy code integration

### 3. Field Injection ❌ (NOT RECOMMENDED)

```java
@Service
public class UserService {
    @Autowired
    private UserRepository userRepository;
    
    @Autowired
    private EmailService emailService;
    
    @Autowired
    private ValidationService validationService;
    
    public User createUser(UserRequest request) {
        validationService.validate(request);
        User user = new User(request);
        User savedUser = userRepository.save(user);
        emailService.sendWelcomeEmail(savedUser);
        return savedUser;
    }
}
```

**Testing:**
```java
class UserServiceTest {
    @Test
    void testCreateUser() {
        UserService userService = new UserService();
        
        // Cannot set private fields without reflection or Spring
        // Option 1: Use Spring test context (slow)
        // Option 2: Use reflection (ugly)
        ReflectionTestUtils.setField(userService, "userRepository", mock(UserRepository.class));
        ReflectionTestUtils.setField(userService, "emailService", mock(EmailService.class));
        ReflectionTestUtils.setField(userService, "validationService", mock(ValidationService.class));
        
        // Test...
    }
}
```

**Advantages:**
- ✅ **Concise**: Less boilerplate code
- ✅ **Readable**: Looks clean

**Disadvantages:**
- ❌ **Cannot use `final`**: Fields are mutable
- ❌ **Hidden dependencies**: Not visible in constructor
- ❌ **Hard to test**: Requires Spring context or reflection
- ❌ **Violates encapsulation**: Exposes internals via reflection
- ❌ **Tight coupling to Spring**: Cannot instantiate without Spring
- ❌ **Circular dependencies**: Harder to detect
- ❌ **IDE warnings**: Many IDEs warn against field injection

**Why developers still use it:**
- Looks cleaner (less code)
- Faster to write
- Lack of awareness of downsides

### Comparison Table

| Feature | Constructor | Setter | Field |
|---------|------------|--------|-------|
| **Immutability** | ✅ Yes (`final`) | ❌ No | ❌ No |
| **Required Dependencies** | ✅ Clear | ❌ Unclear | ❌ Unclear |
| **Optional Dependencies** | ❌ No | ✅ Yes | ❌ No |
| **Testability** | ✅ Easy | ⚠️ Moderate | ❌ Hard |
| **Null Safety** | ✅ Guaranteed | ❌ Risk | ❌ Risk |
| **Circular Dependencies** | ✅ Detected | ⚠️ Allowed | ⚠️ Allowed |
| **Boilerplate** | ⚠️ More | ⚠️ More | ✅ Less |
| **Spring Coupling** | ✅ Low | ✅ Low | ❌ High |
| **Recommendation** | ✅ **Use this** | ⚠️ Rare cases | ❌ **Avoid** |

### Best Practices

#### ✅ DO: Use Constructor Injection

```java
@Service
public class OrderService {
    private final UserService userService;
    private final ProductService productService;
    
    public OrderService(UserService userService, ProductService productService) {
        this.userService = userService;
        this.productService = productService;
    }
}
```

#### ✅ DO: Use @RequiredArgsConstructor (Lombok)

```java
@Service
@RequiredArgsConstructor // Generates constructor for final fields
public class OrderService {
    private final UserService userService;
    private final ProductService productService;
    
    // Constructor generated automatically
}
```

#### ⚠️ CONSIDER: Setter Injection for Optional Dependencies

```java
@Service
public class NotificationService {
    private final EmailService emailService; // Required
    private SmsService smsService; // Optional
    
    public NotificationService(EmailService emailService) {
        this.emailService = emailService;
    }
    
    @Autowired(required = false) // Optional dependency
    public void setSmsService(SmsService smsService) {
        this.smsService = smsService;
    }
    
    public void notify(User user, String message) {
        emailService.send(user.getEmail(), message);
        
        if (smsService != null) {
            smsService.send(user.getPhone(), message);
        }
    }
}
```

#### ❌ DON'T: Use Field Injection

```java
// BAD - Don't do this
@Service
public class OrderService {
    @Autowired
    private UserService userService;
    
    @Autowired
    private ProductService productService;
}
```

#### ❌ DON'T: Have Too Many Dependencies

```java
// CODE SMELL - Too many dependencies (>5)
@Service
public class OrderService {
    public OrderService(
        UserService userService,
        ProductService productService,
        PaymentService paymentService,
        ShippingService shippingService,
        NotificationService notificationService,
        AuditService auditService,
        ValidationService validationService,
        CacheService cacheService
    ) {
        // This class is doing too much - refactor!
    }
}
```

**Solution: Refactor into smaller services or use facades**

```java
@Service
public class OrderService {
    private final OrderValidator orderValidator;
    private final OrderProcessor orderProcessor;
    private final OrderNotifier orderNotifier;
    
    public OrderService(
        OrderValidator orderValidator,
        OrderProcessor orderProcessor,
        OrderNotifier orderNotifier
    ) {
        this.orderValidator = orderValidator;
        this.orderProcessor = orderProcessor;
        this.orderNotifier = orderNotifier;
    }
}
```

### 🎯 Interview Tip

**Q: "Which type of dependency injection should you use and why?"**

**A:** "I always use **constructor injection** as the default choice because:

**Advantages:**
1. **Immutability**: Can use `final` fields, making the class thread-safe
2. **Explicit dependencies**: Constructor signature shows all required dependencies
3. **Testability**: Easy to instantiate in unit tests without Spring
4. **Null safety**: Dependencies are guaranteed to be set
5. **Fail-fast**: Circular dependencies are detected at startup

**Example:**
```java
@Service
public class UserService {
    private final UserRepository repository;
    
    public UserService(UserRepository repository) {
        this.repository = repository;
    }
}
```

**Setter injection** is only used for optional dependencies with sensible defaults.

**Field injection** should be avoided because:
- Cannot use `final` (mutability)
- Hard to test (requires Spring context or reflection)
- Hides dependencies
- Violates encapsulation

If a class has more than 5 dependencies, it's a code smell indicating the class is doing too much and should be refactored."

---

*[Continue to Part 2 of Module 2...]*
