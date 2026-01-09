# Module 2: Core Spring Framework - Part 2

## Continuing from Part 1...

## 4. ApplicationContext vs BeanFactory

### The Container Hierarchy

```
BeanFactory (Interface)
    ↑
    │ extends
    │
ApplicationContext (Interface)
    ↑
    │ implements
    │
├─ ClassPathXmlApplicationContext
├─ FileSystemXmlApplicationContext
├─ AnnotationConfigApplicationContext
└─ WebApplicationContext
```

### BeanFactory

**BeanFactory** is the root interface for accessing the Spring container.

```java
public interface BeanFactory {
    Object getBean(String name);
    <T> T getBean(Class<T> requiredType);
    <T> T getBean(String name, Class<T> requiredType);
    boolean containsBean(String name);
    boolean isSingleton(String name);
    boolean isPrototype(String name);
    // ... more methods
}
```

**Example:**
```java
// Creating a BeanFactory (rarely done manually)
Resource resource = new ClassPathResource("beans.xml");
BeanFactory factory = new XmlBeanFactory(resource);

// Getting beans
UserService userService = factory.getBean(UserService.class);
```

**Characteristics:**
- 🔹 **Lazy initialization**: Beans created when first requested
- 🔹 **Basic DI**: Supports dependency injection
- 🔹 **Lightweight**: Minimal features
- 🔹 **Manual**: Requires more manual configuration

### ApplicationContext

**ApplicationContext** extends BeanFactory and adds enterprise features.

```java
public interface ApplicationContext extends BeanFactory, 
    ApplicationEventPublisher,    // Event publishing
    MessageSource,                 // Internationalization
    ResourcePatternResolver {      // Resource loading
    
    // All BeanFactory methods plus:
    String getApplicationName();
    long getStartupDate();
    ApplicationContext getParent();
    AutowireCapableBeanFactory getAutowireCapableBeanFactory();
}
```

**Example:**
```java
// Annotation-based configuration
ApplicationContext context = new AnnotationConfigApplicationContext(AppConfig.class);

// XML-based configuration
ApplicationContext context = new ClassPathXmlApplicationContext("beans.xml");

// Spring Boot (most common)
ApplicationContext context = SpringApplication.run(Application.class, args);

// Getting beans
UserService userService = context.getBean(UserService.class);
```

**Characteristics:**
- 🔹 **Eager initialization**: Beans created at startup (by default)
- 🔹 **Enterprise features**: Events, i18n, AOP, etc.
- 🔹 **Automatic**: Auto-wiring, post-processors
- 🔹 **Recommended**: Use this in production

### Detailed Comparison

| Feature | BeanFactory | ApplicationContext |
|---------|-------------|-------------------|
| **Bean Instantiation** | Lazy (on-demand) | Eager (at startup) |
| **Automatic BeanPostProcessor** | ❌ No | ✅ Yes |
| **Automatic BeanFactoryPostProcessor** | ❌ No | ✅ Yes |
| **Event Publishing** | ❌ No | ✅ Yes |
| **Internationalization (i18n)** | ❌ No | ✅ Yes |
| **AOP Support** | ⚠️ Manual | ✅ Automatic |
| **ApplicationEvent** | ❌ No | ✅ Yes |
| **Resource Loading** | ⚠️ Basic | ✅ Advanced |
| **Memory Footprint** | Smaller | Larger |
| **Use Case** | Resource-constrained | Enterprise apps |

### 🔍 Under the Hood: Eager vs Lazy Initialization

**BeanFactory (Lazy):**
```java
BeanFactory factory = new XmlBeanFactory(resource);
// No beans created yet

UserService service = factory.getBean(UserService.class);
// Bean created NOW when requested
```

**ApplicationContext (Eager):**
```java
ApplicationContext context = new AnnotationConfigApplicationContext(AppConfig.class);
// ALL singleton beans created NOW at startup

UserService service = context.getBean(UserService.class);
// Bean already exists, just retrieved from container
```

**Why Eager is Better:**
- ✅ **Fail-fast**: Configuration errors discovered at startup
- ✅ **Performance**: No delay when first accessing beans
- ✅ **Predictable**: All beans ready when app starts

**When to Use Lazy:**
```java
@Component
@Lazy // Bean created only when first accessed
public class HeavyService {
    public HeavyService() {
        // Expensive initialization
    }
}
```

### ApplicationContext Implementations

#### 1. AnnotationConfigApplicationContext (Modern)

```java
@Configuration
@ComponentScan("com.example")
public class AppConfig {
    @Bean
    public UserService userService() {
        return new UserServiceImpl();
    }
}

// Usage
ApplicationContext context = new AnnotationConfigApplicationContext(AppConfig.class);
UserService service = context.getBean(UserService.class);
```

#### 2. ClassPathXmlApplicationContext (Legacy)

```xml
<!-- beans.xml -->
<beans>
    <bean id="userService" class="com.example.UserServiceImpl"/>
</beans>
```

```java
ApplicationContext context = new ClassPathXmlApplicationContext("beans.xml");
UserService service = context.getBean("userService", UserService.class);
```

#### 3. WebApplicationContext (Web Applications)

```java
// In Spring MVC
public class WebAppInitializer implements WebApplicationInitializer {
    @Override
    public void onStartup(ServletContext container) {
        AnnotationConfigWebApplicationContext context = 
            new AnnotationConfigWebApplicationContext();
        context.register(AppConfig.class);
        
        DispatcherServlet servlet = new DispatcherServlet(context);
        container.addServlet("dispatcher", servlet).addMapping("/");
    }
}
```

#### 4. Spring Boot (Automatic)

```java
@SpringBootApplication
public class Application {
    public static void main(String[] args) {
        // Creates ApplicationContext automatically
        ApplicationContext context = SpringApplication.run(Application.class, args);
        
        // Access beans
        UserService service = context.getBean(UserService.class);
    }
}
```

### Accessing ApplicationContext in Your Code

#### Method 1: ApplicationContextAware Interface

```java
@Component
public class MyBean implements ApplicationContextAware {
    private ApplicationContext context;
    
    @Override
    public void setApplicationContext(ApplicationContext applicationContext) {
        this.context = applicationContext;
    }
    
    public void doSomething() {
        // Can access context
        SomeBean bean = context.getBean(SomeBean.class);
    }
}
```

#### Method 2: @Autowired ApplicationContext

```java
@Component
public class MyBean {
    @Autowired
    private ApplicationContext context;
    
    public void doSomething() {
        SomeBean bean = context.getBean(SomeBean.class);
    }
}
```

#### ⚠️ Warning: Avoid Service Locator Anti-Pattern

```java
// BAD - Service Locator anti-pattern
@Service
public class OrderService {
    @Autowired
    private ApplicationContext context;
    
    public void processOrder() {
        // DON'T DO THIS - defeats purpose of DI
        UserService userService = context.getBean(UserService.class);
        ProductService productService = context.getBean(ProductService.class);
    }
}

// GOOD - Proper dependency injection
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

### 🎯 Interview Tip

**Q: "What's the difference between BeanFactory and ApplicationContext?"**

**A:** "Both are Spring IoC containers, but ApplicationContext is the preferred choice:

**BeanFactory:**
- Root interface for Spring container
- Lazy initialization (beans created on-demand)
- Basic DI functionality
- Minimal memory footprint
- Suitable for resource-constrained environments

**ApplicationContext:**
- Extends BeanFactory with enterprise features
- Eager initialization (beans created at startup)
- Additional features:
  - Event publishing
  - Internationalization (i18n)
  - Automatic BeanPostProcessor registration
  - AOP support
  - Resource loading

**In practice, always use ApplicationContext** because:
1. Fail-fast: Errors discovered at startup, not runtime
2. Better performance: No delay on first bean access
3. Enterprise features: Events, AOP, i18n
4. Spring Boot uses ApplicationContext by default

The only reason to use BeanFactory is extreme memory constraints, which is rare in modern applications."

---

## 5. Bean Lifecycle

Understanding the bean lifecycle is crucial for proper initialization and cleanup.

### Complete Bean Lifecycle

```
1. Bean Definition Read
   ↓
2. Bean Instantiation (Constructor called)
   ↓
3. Populate Properties (Dependency Injection)
   ↓
4. BeanNameAware.setBeanName()
   ↓
5. BeanFactoryAware.setBeanFactory()
   ↓
6. ApplicationContextAware.setApplicationContext()
   ↓
7. BeanPostProcessor.postProcessBeforeInitialization()
   ↓
8. @PostConstruct method
   ↓
9. InitializingBean.afterPropertiesSet()
   ↓
10. Custom init-method
   ↓
11. BeanPostProcessor.postProcessAfterInitialization()
   ↓
12. Bean Ready to Use
   ↓
   ... Application Running ...
   ↓
13. Container Shutdown Triggered
   ↓
14. @PreDestroy method
   ↓
15. DisposableBean.destroy()
   ↓
16. Custom destroy-method
   ↓
17. Bean Destroyed
```

### Lifecycle Demonstration

```java
@Component
public class LifecycleBean implements 
    BeanNameAware,
    BeanFactoryAware,
    ApplicationContextAware,
    InitializingBean,
    DisposableBean {
    
    private String beanName;
    private BeanFactory beanFactory;
    private ApplicationContext applicationContext;
    
    // 1. Constructor
    public LifecycleBean() {
        System.out.println("1. Constructor called");
    }
    
    // 2. Dependency Injection
    @Autowired
    public void setSomeDependency(SomeDependency dependency) {
        System.out.println("2. Dependencies injected");
    }
    
    // 3. BeanNameAware
    @Override
    public void setBeanName(String name) {
        this.beanName = name;
        System.out.println("3. BeanNameAware.setBeanName(): " + name);
    }
    
    // 4. BeanFactoryAware
    @Override
    public void setBeanFactory(BeanFactory beanFactory) {
        this.beanFactory = beanFactory;
        System.out.println("4. BeanFactoryAware.setBeanFactory()");
    }
    
    // 5. ApplicationContextAware
    @Override
    public void setApplicationContext(ApplicationContext applicationContext) {
        this.applicationContext = applicationContext;
        System.out.println("5. ApplicationContextAware.setApplicationContext()");
    }
    
    // 6. @PostConstruct
    @PostConstruct
    public void postConstruct() {
        System.out.println("6. @PostConstruct method");
    }
    
    // 7. InitializingBean
    @Override
    public void afterPropertiesSet() {
        System.out.println("7. InitializingBean.afterPropertiesSet()");
    }
    
    // 8. Custom init method
    @Bean(initMethod = "customInit")
    public void customInit() {
        System.out.println("8. Custom init-method");
    }
    
    // Bean is now ready to use
    public void doSomething() {
        System.out.println("Bean is working!");
    }
    
    // 9. @PreDestroy
    @PreDestroy
    public void preDestroy() {
        System.out.println("9. @PreDestroy method");
    }
    
    // 10. DisposableBean
    @Override
    public void destroy() {
        System.out.println("10. DisposableBean.destroy()");
    }
    
    // 11. Custom destroy method
    @Bean(destroyMethod = "customDestroy")
    public void customDestroy() {
        System.out.println("11. Custom destroy-method");
    }
}
```

**Output:**
```
1. Constructor called
2. Dependencies injected
3. BeanNameAware.setBeanName(): lifecycleBean
4. BeanFactoryAware.setBeanFactory()
5. ApplicationContextAware.setApplicationContext()
6. @PostConstruct method
7. InitializingBean.afterPropertiesSet()
8. Custom init-method
Bean is working!
9. @PreDestroy method
10. DisposableBean.destroy()
11. Custom destroy-method
```

### Practical Initialization Methods

#### 1. @PostConstruct (Recommended)

```java
@Component
public class UserService {
    @Autowired
    private UserRepository repository;
    
    @PostConstruct
    public void init() {
        // Called after dependencies are injected
        System.out.println("UserService initialized");
        // Perform initialization logic
    }
}
```

**Advantages:**
- ✅ Standard Java annotation (javax.annotation)
- ✅ Clean and simple
- ✅ No Spring interface dependency
- ✅ Called after dependency injection

#### 2. InitializingBean Interface

```java
@Component
public class UserService implements InitializingBean {
    @Autowired
    private UserRepository repository;
    
    @Override
    public void afterPropertiesSet() {
        System.out.println("UserService initialized");
    }
}
```

**Disadvantages:**
- ❌ Couples code to Spring
- ❌ Less flexible than @PostConstruct

#### 3. Custom init-method

```java
@Configuration
public class AppConfig {
    @Bean(initMethod = "init")
    public UserService userService() {
        return new UserService();
    }
}

public class UserService {
    public void init() {
        System.out.println("UserService initialized");
    }
}
```

**Advantages:**
- ✅ No Spring dependency in class
- ✅ Configuration in one place

### Practical Destruction Methods

#### 1. @PreDestroy (Recommended)

```java
@Component
public class DatabaseConnection {
    private Connection connection;
    
    @PostConstruct
    public void init() {
        // Open connection
        connection = DriverManager.getConnection(url, user, password);
    }
    
    @PreDestroy
    public void cleanup() {
        // Close connection
        if (connection != null) {
            try {
                connection.close();
                System.out.println("Connection closed");
            } catch (SQLException e) {
                e.printStackTrace();
            }
        }
    }
}
```

#### 2. DisposableBean Interface

```java
@Component
public class DatabaseConnection implements DisposableBean {
    private Connection connection;
    
    @Override
    public void destroy() {
        // Cleanup logic
        if (connection != null) {
            try {
                connection.close();
            } catch (SQLException e) {
                e.printStackTrace();
            }
        }
    }
}
```

#### 3. Custom destroy-method

```java
@Configuration
public class AppConfig {
    @Bean(destroyMethod = "cleanup")
    public DatabaseConnection databaseConnection() {
        return new DatabaseConnection();
    }
}

public class DatabaseConnection {
    public void cleanup() {
        // Cleanup logic
    }
}
```

### BeanPostProcessor

**BeanPostProcessor** allows you to modify beans before and after initialization.

```java
@Component
public class CustomBeanPostProcessor implements BeanPostProcessor {
    
    @Override
    public Object postProcessBeforeInitialization(Object bean, String beanName) {
        System.out.println("Before initialization: " + beanName);
        // Modify bean before @PostConstruct
        return bean;
    }
    
    @Override
    public Object postProcessAfterInitialization(Object bean, String beanName) {
        System.out.println("After initialization: " + beanName);
        // Modify bean after @PostConstruct
        // This is where AOP proxies are created
        return bean;
    }
}
```

**Use Cases:**
- AOP proxy creation
- Custom annotation processing
- Bean validation
- Logging and monitoring

### Real-World Examples

#### Example 1: Database Connection Pool

```java
@Component
public class ConnectionPool {
    private List<Connection> connections;
    
    @PostConstruct
    public void initializePool() {
        connections = new ArrayList<>();
        for (int i = 0; i < 10; i++) {
            connections.add(createConnection());
        }
        System.out.println("Connection pool initialized with 10 connections");
    }
    
    @PreDestroy
    public void closePool() {
        for (Connection conn : connections) {
            try {
                conn.close();
            } catch (SQLException e) {
                e.printStackTrace();
            }
        }
        System.out.println("Connection pool closed");
    }
    
    private Connection createConnection() {
        // Create connection
        return null;
    }
}
```

#### Example 2: Cache Warming

```java
@Component
public class CacheService {
    @Autowired
    private ProductRepository productRepository;
    
    private Map<Long, Product> cache = new ConcurrentHashMap<>();
    
    @PostConstruct
    public void warmUpCache() {
        System.out.println("Warming up cache...");
        List<Product> products = productRepository.findAll();
        products.forEach(product -> cache.put(product.getId(), product));
        System.out.println("Cache warmed up with " + cache.size() + " products");
    }
    
    public Product getProduct(Long id) {
        return cache.get(id);
    }
}
```

#### Example 3: Scheduled Task Registration

```java
@Component
public class TaskScheduler {
    @Autowired
    private ScheduledExecutorService executorService;
    
    @PostConstruct
    public void scheduleTask() {
        executorService.scheduleAtFixedRate(
            () -> System.out.println("Running scheduled task"),
            0, 1, TimeUnit.HOURS
        );
        System.out.println("Scheduled task registered");
    }
    
    @PreDestroy
    public void shutdownScheduler() {
        executorService.shutdown();
        System.out.println("Scheduler shut down");
    }
}
```

### 💡 Key Concept: When to Use Each Method

**Use @PostConstruct when:**
- ✅ Need to initialize after dependency injection
- ✅ Want standard Java annotation
- ✅ Simple initialization logic

**Use InitializingBean when:**
- ⚠️ Need Spring-specific initialization
- ⚠️ Legacy code compatibility

**Use custom init-method when:**
- ✅ Want to keep class Spring-agnostic
- ✅ Configuration centralized in @Configuration class

**Use @PreDestroy when:**
- ✅ Need cleanup (close connections, files, etc.)
- ✅ Want standard Java annotation

### 🎯 Interview Tip

**Q: "Explain the Spring bean lifecycle."**

**A:** "The Spring bean lifecycle has several phases:

**Creation Phase:**
1. **Instantiation**: Spring calls the constructor
2. **Dependency Injection**: Spring injects dependencies via constructor/setter/field
3. **Aware Interfaces**: Spring calls setBeanName(), setApplicationContext(), etc.
4. **BeanPostProcessor (Before)**: Pre-initialization processing
5. **Initialization**: @PostConstruct → InitializingBean.afterPropertiesSet() → custom init-method
6. **BeanPostProcessor (After)**: Post-initialization processing (AOP proxies created here)
7. **Ready**: Bean is ready for use

**Destruction Phase:**
1. **@PreDestroy**: Cleanup annotation method
2. **DisposableBean.destroy()**: Spring interface method
3. **Custom destroy-method**: Configured cleanup method

**In practice, I use:**
- **@PostConstruct** for initialization (e.g., cache warming, connection pools)
- **@PreDestroy** for cleanup (e.g., closing connections, releasing resources)

These are standard Java annotations, keep code clean, and are called at the right time after dependency injection."

---

## 6. Bean Scopes

Bean scope determines the lifecycle and visibility of beans in the container.

### Available Scopes

```
┌─────────────────────────────────────────┐
│           BEAN SCOPES                   │
├─────────────────────────────────────────┤
│ 1. singleton (default)                  │
│ 2. prototype                            │
│ 3. request (web only)                   │
│ 4. session (web only)                   │
│ 5. application (web only)               │
│ 6. websocket (web only)                 │
│ 7. custom (advanced)                    │
└─────────────────────────────────────────┘
```

### 1. Singleton Scope (Default)

**One instance per Spring container**

```java
@Component
@Scope("singleton") // Default, can be omitted
public class UserService {
    public UserService() {
        System.out.println("UserService instance created");
    }
}

// Usage
ApplicationContext context = ...;
UserService service1 = context.getBean(UserService.class);
UserService service2 = context.getBean(UserService.class);

System.out.println(service1 == service2); // true - same instance
```

**Output:**
```
UserService instance created
true
```

**Characteristics:**
- ✅ One instance for entire application
- ✅ Created at startup (eager) by default
- ✅ Thread-safe if stateless
- ✅ Best performance (no object creation overhead)

**Use Cases:**
- Stateless services
- Repositories
- Controllers
- Configuration beans

**⚠️ Thread Safety Consideration:**

```java
// BAD - Not thread-safe
@Service
@Scope("singleton")
public class UserService {
    private User currentUser; // Shared state - DANGEROUS!
    
    public void processUser(User user) {
        this.currentUser = user; // Multiple threads will conflict
        // Process user...
    }
}

// GOOD - Thread-safe
@Service
@Scope("singleton")
public class UserService {
    // No shared mutable state
    
    public void processUser(User user) {
        // Use local variables or method parameters
        String userName = user.getName();
        // Process user...
    }
}
```

### 2. Prototype Scope

**New instance every time bean is requested**

```java
@Component
@Scope("prototype")
public class ShoppingCart {
    public ShoppingCart() {
        System.out.println("ShoppingCart instance created");
    }
}

// Usage
ApplicationContext context = ...;
ShoppingCart cart1 = context.getBean(ShoppingCart.class);
ShoppingCart cart2 = context.getBean(ShoppingCart.class);

System.out.println(cart1 == cart2); // false - different instances
```

**Output:**
```
ShoppingCart instance created
ShoppingCart instance created
false
```

**Characteristics:**
- ✅ New instance per request
- ✅ Created lazily (when requested)
- ✅ Spring doesn't manage destruction
- ⚠️ You must handle cleanup

**Use Cases:**
- Stateful objects
- User-specific data
- Objects with mutable state

**⚠️ Destruction Handling:**

```java
@Component
@Scope("prototype")
public class FileProcessor implements DisposableBean {
    private FileInputStream fileStream;
    
    @PostConstruct
    public void init() {
        // Open file
    }
    
    @Override
    public void destroy() {
        // This is NOT called for prototype beans!
        // You must handle cleanup manually
    }
}

// Manual cleanup
FileProcessor processor = context.getBean(FileProcessor.class);
try {
    processor.process();
} finally {
    // Must call cleanup manually
    processor.cleanup();
}
```

### 3. Request Scope (Web Applications)

**One instance per HTTP request**

```java
@Component
@Scope(value = WebApplicationContext.SCOPE_REQUEST, proxyMode = ScopedProxyMode.TARGET_CLASS)
public class RequestContext {
    private String requestId;
    private LocalDateTime requestTime;
    
    @PostConstruct
    public void init() {
        this.requestId = UUID.randomUUID().toString();
        this.requestTime = LocalDateTime.now();
        System.out.println("RequestContext created for request: " + requestId);
    }
    
    @PreDestroy
    public void cleanup() {
        System.out.println("RequestContext destroyed for request: " + requestId);
    }
}

@RestController
public class UserController {
    @Autowired
    private RequestContext requestContext; // Proxy injected
    
    @GetMapping("/users")
    public List<User> getUsers() {
        System.out.println("Request ID: " + requestContext.getRequestId());
        // Each HTTP request gets a new RequestContext instance
        return userService.findAll();
    }
}
```

**Flow:**
```
Request 1 → New RequestContext instance → Process → Destroy
Request 2 → New RequestContext instance → Process → Destroy
Request 3 → New RequestContext instance → Process → Destroy
```

**Why proxyMode is needed:**

```java
// Without proxyMode
@Service
@Scope("singleton") // Singleton
public class UserService {
    @Autowired
    private RequestContext requestContext; // Request-scoped
    
    // PROBLEM: Singleton created once at startup
    // How can it have a request-scoped dependency that changes per request?
}

// With proxyMode
@Component
@Scope(value = "request", proxyMode = ScopedProxyMode.TARGET_CLASS)
public class RequestContext { }

// Spring injects a PROXY
// Proxy delegates to the actual request-scoped bean
// Different bean per request, but same proxy
```

### 4. Session Scope (Web Applications)

**One instance per HTTP session**

```java
@Component
@Scope(value = WebApplicationContext.SCOPE_SESSION, proxyMode = ScopedProxyMode.TARGET_CLASS)
public class ShoppingCart {
    private List<CartItem> items = new ArrayList<>();
    
    public void addItem(CartItem item) {
        items.add(item);
    }
    
    public List<CartItem> getItems() {
        return items;
    }
}

@RestController
public class CartController {
    @Autowired
    private ShoppingCart shoppingCart; // One per user session
    
    @PostMapping("/cart/add")
    public void addToCart(@RequestBody CartItem item) {
        shoppingCart.addItem(item);
        // Same cart instance for all requests in this session
    }
    
    @GetMapping("/cart")
    public List<CartItem> getCart() {
        return shoppingCart.getItems();
    }
}
```

**Flow:**
```
User A Session → ShoppingCart A (persists across requests)
User B Session → ShoppingCart B (persists across requests)
User C Session → ShoppingCart C (persists across requests)
```

### 5. Application Scope (Web Applications)

**One instance per ServletContext (entire web application)**

```java
@Component
@Scope(value = WebApplicationContext.SCOPE_APPLICATION, proxyMode = ScopedProxyMode.TARGET_CLASS)
public class ApplicationConfig {
    private Map<String, String> settings = new HashMap<>();
    
    @PostConstruct
    public void init() {
        // Load application-wide settings
        settings.put("appName", "My Application");
        settings.put("version", "1.0.0");
    }
    
    public String getSetting(String key) {
        return settings.get(key);
    }
}
```

**Similar to singleton, but:**
- Singleton: One per Spring ApplicationContext
- Application: One per ServletContext (web container)

### Scope Comparison Table

| Scope | Instances | Lifecycle | Use Case |
|-------|-----------|-----------|----------|
| **singleton** | 1 per container | Startup → Shutdown | Stateless services |
| **prototype** | New per request | Per getBean() call | Stateful objects |
| **request** | 1 per HTTP request | Request start → end | Request data |
| **session** | 1 per HTTP session | Session start → end | User session data |
| **application** | 1 per ServletContext | App start → end | Global web config |

### Injecting Narrow-Scoped Beans into Wider-Scoped Beans

**Problem:**
```java
@Service
@Scope("singleton") // Created once
public class UserService {
    @Autowired
    private ShoppingCart shoppingCart; // Session-scoped
    
    // PROBLEM: Singleton created once at startup
    // Gets ONE ShoppingCart instance
    // But ShoppingCart should be different per session!
}
```

**Solution 1: Scoped Proxy (Recommended)**

```java
@Component
@Scope(value = "session", proxyMode = ScopedProxyMode.TARGET_CLASS)
public class ShoppingCart {
    // Implementation
}

@Service
@Scope("singleton")
public class UserService {
    @Autowired
    private ShoppingCart shoppingCart; // Proxy injected
    
    // Proxy delegates to actual session-scoped bean
    // Different bean per session
}
```

**How it works:**
```
UserService (singleton)
    ↓ has
ShoppingCart Proxy (singleton)
    ↓ delegates to
Actual ShoppingCart (session-scoped, different per session)
```

**Solution 2: ObjectFactory**

```java
@Service
public class UserService {
    @Autowired
    private ObjectFactory<ShoppingCart> shoppingCartFactory;
    
    public void addToCart(CartItem item) {
        ShoppingCart cart = shoppingCartFactory.getObject(); // Get current session's cart
        cart.addItem(item);
    }
}
```

**Solution 3: ApplicationContext Lookup (Not Recommended)**

```java
@Service
public class UserService {
    @Autowired
    private ApplicationContext context;
    
    public void addToCart(CartItem item) {
        ShoppingCart cart = context.getBean(ShoppingCart.class);
        cart.addItem(item);
    }
}
```

### Custom Scopes

You can create custom scopes:

```java
public class TenantScope implements Scope {
    private Map<String, Object> scopedObjects = new ConcurrentHashMap<>();
    
    @Override
    public Object get(String name, ObjectFactory<?> objectFactory) {
        String tenantId = TenantContext.getCurrentTenant();
        String key = tenantId + ":" + name;
        
        return scopedObjects.computeIfAbsent(key, k -> objectFactory.getObject());
    }
    
    @Override
    public Object remove(String name) {
        String tenantId = TenantContext.getCurrentTenant();
        String key = tenantId + ":" + name;
        return scopedObjects.remove(key);
    }
    
    // Other methods...
}

// Register custom scope
@Configuration
public class ScopeConfig {
    @Bean
    public static BeanFactoryPostProcessor beanFactoryPostProcessor() {
        return beanFactory -> {
            beanFactory.registerScope("tenant", new TenantScope());
        };
    }
}

// Use custom scope
@Component
@Scope("tenant")
public class TenantConfiguration {
    // One instance per tenant
}
```

### 🎯 Interview Tip

**Q: "Explain Spring bean scopes."**

**A:** "Spring provides several bean scopes that control the lifecycle and number of instances:

**1. Singleton (default):**
- One instance per Spring container
- Created at startup
- Best for stateless services
- Must be thread-safe

**2. Prototype:**
- New instance every time bean is requested
- Created on-demand
- Spring doesn't manage destruction
- Use for stateful objects

**3. Request (web only):**
- One instance per HTTP request
- Useful for request-specific data

**4. Session (web only):**
- One instance per HTTP session
- Useful for user session data (e.g., shopping cart)

**5. Application (web only):**
- One instance per ServletContext

**Key points:**
- Always use singleton for stateless services (best performance)
- Use prototype for stateful objects
- When injecting narrow-scoped beans (request/session) into wider-scoped beans (singleton), use `proxyMode = ScopedProxyMode.TARGET_CLASS` to create a proxy
- Singleton beans must be thread-safe—avoid mutable shared state

**Example:**
```java
@Component
@Scope(value = "session", proxyMode = ScopedProxyMode.TARGET_CLASS)
public class ShoppingCart {
    // One per user session
}
```
"

---

*[Continue to Part 3 of Module 2 for Annotations vs XML and Component Scanning...]*
