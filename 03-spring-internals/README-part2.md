# Module 3: Spring Internals - Part 2

## Continuing from Part 1...

## 4. Proxying (JDK Dynamic Proxy vs CGLIB)

### What is a Proxy?

A **proxy** is an object that wraps another object and intercepts method calls to add additional behavior.

```
Client → Proxy → Target Object
         ↓
    Add behavior:
    - Transactions
    - Security
    - Logging
    - Caching
```

### Why Spring Uses Proxies

```java
@Service
public class UserService {
    @Transactional
    public void saveUser(User user) {
        // Save user
    }
}

// Spring creates a proxy:
UserService proxy = createProxy(new UserService());

// When you call:
proxy.saveUser(user);

// Proxy does:
// 1. Start transaction
// 2. Call actual saveUser()
// 3. Commit/rollback transaction
```

### Two Types of Proxies in Spring

#### 1. JDK Dynamic Proxy (Interface-based)

**Requirements:**
- Target class must implement an interface
- Proxy implements the same interface

**Example:**
```java
// Interface
public interface UserService {
    void saveUser(User user);
}

// Implementation
@Service
public class UserServiceImpl implements UserService {
    @Override
    @Transactional
    public void saveUser(User user) {
        // Implementation
    }
}

// Spring creates JDK Dynamic Proxy
UserService proxy = (UserService) Proxy.newProxyInstance(
    classLoader,
    new Class<?>[] { UserService.class },
    new TransactionInvocationHandler(target)
);
```

**How it works:**
```java
public class TransactionInvocationHandler implements InvocationHandler {
    private final Object target;
    private final PlatformTransactionManager txManager;
    
    @Override
    public Object invoke(Object proxy, Method method, Object[] args) throws Throwable {
        if (method.isAnnotationPresent(Transactional.class)) {
            // Start transaction
            TransactionStatus status = txManager.getTransaction(null);
            
            try {
                // Call actual method
                Object result = method.invoke(target, args);
                
                // Commit
                txManager.commit(status);
                return result;
            } catch (Exception e) {
                // Rollback
                txManager.rollback(status);
                throw e;
            }
        }
        
        // No transaction needed
        return method.invoke(target, args);
    }
}
```

**Structure:**
```
┌─────────────────────────────────────┐
│     JDK Dynamic Proxy               │
│  implements UserService             │
│  ┌───────────────────────────────┐  │
│  │  InvocationHandler            │  │
│  │  - intercepts all methods     │  │
│  │  - adds transaction logic     │  │
│  │  - delegates to target        │  │
│  └───────────────────────────────┘  │
└─────────────────────────────────────┘
              ↓ delegates to
┌─────────────────────────────────────┐
│     UserServiceImpl                 │
│  (actual implementation)            │
└─────────────────────────────────────┘
```

#### 2. CGLIB Proxy (Class-based)

**Requirements:**
- Used when target class doesn't implement an interface
- Creates a subclass of target class

**Example:**
```java
// No interface - just a class
@Service
public class UserService {
    @Transactional
    public void saveUser(User user) {
        // Implementation
    }
}

// Spring creates CGLIB proxy (subclass)
UserService proxy = (UserService) Enhancer.create(
    UserService.class,
    new TransactionMethodInterceptor(target)
);
```

**How it works:**
```java
public class TransactionMethodInterceptor implements MethodInterceptor {
    private final Object target;
    private final PlatformTransactionManager txManager;
    
    @Override
    public Object intercept(Object obj, Method method, Object[] args, 
                           MethodProxy proxy) throws Throwable {
        if (method.isAnnotationPresent(Transactional.class)) {
            // Start transaction
            TransactionStatus status = txManager.getTransaction(null);
            
            try {
                // Call actual method
                Object result = proxy.invokeSuper(obj, args);
                
                // Commit
                txManager.commit(status);
                return result;
            } catch (Exception e) {
                // Rollback
                txManager.rollback(status);
                throw e;
            }
        }
        
        // No transaction needed
        return proxy.invokeSuper(obj, args);
    }
}
```

**Structure:**
```
┌─────────────────────────────────────┐
│   UserService$$EnhancerByCGLIB      │
│   extends UserService               │
│   ┌─────────────────────────────┐   │
│   │  MethodInterceptor          │   │
│   │  - intercepts methods       │   │
│   │  - adds transaction logic   │   │
│   │  - calls super methods      │   │
│   └─────────────────────────────┘   │
└─────────────────────────────────────┘
              ↓ extends
┌─────────────────────────────────────┐
│     UserService                     │
│  (original class)                   │
└─────────────────────────────────────┘
```

### JDK Dynamic Proxy vs CGLIB

| Feature | JDK Dynamic Proxy | CGLIB |
|---------|------------------|-------|
| **Requirement** | Interface required | No interface needed |
| **How it works** | Implements interface | Extends class |
| **Performance** | Slightly slower | Slightly faster |
| **Final methods** | N/A | Cannot proxy |
| **Final classes** | N/A | Cannot proxy |
| **Private methods** | N/A | Cannot proxy |
| **Constructor calls** | No | Yes (calls super) |
| **Spring default** | If interface exists | If no interface |

### When Spring Uses Which Proxy

```java
// Has interface → JDK Dynamic Proxy
public interface UserService { }

@Service
public class UserServiceImpl implements UserService {
    @Transactional
    public void saveUser(User user) { }
}

// No interface → CGLIB Proxy
@Service
public class UserService {
    @Transactional
    public void saveUser(User user) { }
}
```

### Force CGLIB Proxy

```java
// Force CGLIB even with interface
@EnableTransactionManagement(proxyTargetClass = true)
@Configuration
public class AppConfig { }

// Or in Spring Boot
@SpringBootApplication
@EnableTransactionManagement(proxyTargetClass = true)
public class Application { }
```

### Proxy Limitations

#### Problem 1: Self-Invocation

```java
@Service
public class UserService {
    
    @Transactional
    public void saveUser(User user) {
        // This works - called through proxy
    }
    
    public void registerUser(User user) {
        // This DOESN'T work - direct call, bypasses proxy
        this.saveUser(user); // No transaction!
    }
}

// When you call:
userService.registerUser(user);

// Flow:
Client → Proxy → registerUser() → this.saveUser()
                                    ↑
                              Direct call, no proxy!
```

**Solution:**
```java
@Service
public class UserService {
    @Autowired
    private UserService self; // Inject proxy
    
    public void registerUser(User user) {
        // Call through proxy
        self.saveUser(user); // Transaction works!
    }
    
    @Transactional
    public void saveUser(User user) {
        // Save user
    }
}
```

#### Problem 2: Final Methods (CGLIB)

```java
@Service
public class UserService {
    
    @Transactional
    public final void saveUser(User user) {
        // CGLIB cannot override final methods
        // Transaction won't work!
    }
}
```

**Solution:** Remove `final` keyword

#### Problem 3: Private Methods

```java
@Service
public class UserService {
    
    @Transactional
    private void saveUser(User user) {
        // Proxies cannot intercept private methods
        // Transaction won't work!
    }
}
```

**Solution:** Make method public or protected

### 🔍 Under the Hood: Proxy Creation

```java
// Simplified version of Spring's proxy creation
public class ProxyFactory {
    
    public Object createProxy(Object target, Advisor[] advisors) {
        // Determine proxy type
        if (hasInterface(target) && !forceClassProxy) {
            // JDK Dynamic Proxy
            return createJdkProxy(target, advisors);
        } else {
            // CGLIB Proxy
            return createCglibProxy(target, advisors);
        }
    }
    
    private Object createJdkProxy(Object target, Advisor[] advisors) {
        Class<?>[] interfaces = target.getClass().getInterfaces();
        
        return Proxy.newProxyInstance(
            target.getClass().getClassLoader(),
            interfaces,
            new JdkDynamicAopProxy(target, advisors)
        );
    }
    
    private Object createCglibProxy(Object target, Advisor[] advisors) {
        Enhancer enhancer = new Enhancer();
        enhancer.setSuperclass(target.getClass());
        enhancer.setCallback(new CglibAopProxy(target, advisors));
        
        return enhancer.create();
    }
}
```

### Real-World Example: Transaction Proxy

```java
@Service
public class OrderService {
    @Autowired
    private OrderRepository orderRepository;
    
    @Autowired
    private PaymentService paymentService;
    
    @Transactional
    public void placeOrder(Order order) {
        // 1. Save order
        orderRepository.save(order);
        
        // 2. Process payment
        paymentService.processPayment(order.getPayment());
        
        // If payment fails, order is rolled back
    }
}

// What actually happens:
OrderService proxy = createProxy(new OrderService());

// When you call:
proxy.placeOrder(order);

// Proxy does:
// 1. Begin transaction
// 2. Call actual placeOrder()
// 3. If success: commit transaction
// 4. If exception: rollback transaction
```

### 🎯 Interview Tip

**Q: "Explain JDK Dynamic Proxy vs CGLIB."**

**A:** "Spring uses proxies to add cross-cutting concerns like transactions, security, and caching.

**JDK Dynamic Proxy:**
- Requires target class to implement an interface
- Proxy implements the same interface
- Uses `java.lang.reflect.Proxy`
- Faster to create, slightly slower to invoke

**CGLIB (Code Generation Library):**
- Used when no interface exists
- Creates a subclass of target class
- Cannot proxy final classes or methods
- Slower to create, slightly faster to invoke

**Spring's decision:**
- If class implements interface → JDK Dynamic Proxy (default)
- If no interface → CGLIB
- Can force CGLIB with `proxyTargetClass = true`

**Important limitation - Self-invocation:**
```java
@Service
public class UserService {
    @Transactional
    public void save(User user) { }
    
    public void register(User user) {
        this.save(user); // Bypasses proxy - no transaction!
    }
}
```

Internal calls bypass the proxy, so AOP features won't work. Solution: inject self or refactor to separate classes."

---

## 5. AOP Internals

### What is AOP?

**Aspect-Oriented Programming (AOP)** separates cross-cutting concerns from business logic.

**Cross-cutting concerns:**
- Logging
- Security
- Transactions
- Caching
- Error handling

### AOP Terminology

```java
@Aspect
@Component
public class LoggingAspect {
    
    // Pointcut: WHERE to apply advice
    @Pointcut("execution(* com.example.service.*.*(..))")
    public void serviceMethods() {}
    
    // Advice: WHAT to do
    @Before("serviceMethods()")
    public void logBefore(JoinPoint joinPoint) {
        System.out.println("Before: " + joinPoint.getSignature());
    }
    
    @After("serviceMethods()")
    public void logAfter(JoinPoint joinPoint) {
        System.out.println("After: " + joinPoint.getSignature());
    }
    
    @Around("serviceMethods()")
    public Object logAround(ProceedingJoinPoint joinPoint) throws Throwable {
        System.out.println("Before method");
        Object result = joinPoint.proceed();
        System.out.println("After method");
        return result;
    }
}
```

**Terms:**
- **Aspect**: Module that encapsulates cross-cutting concern
- **Join Point**: Point in execution (method call, exception thrown)
- **Pointcut**: Expression that matches join points
- **Advice**: Action taken at join point (before, after, around)
- **Weaving**: Process of applying aspects to target objects

### Types of Advice

```java
@Aspect
@Component
public class MethodAspect {
    
    // 1. @Before - Runs before method
    @Before("execution(* com.example.service.*.*(..))")
    public void before(JoinPoint jp) {
        System.out.println("Before: " + jp.getSignature());
    }
    
    // 2. @After - Runs after method (finally)
    @After("execution(* com.example.service.*.*(..))")
    public void after(JoinPoint jp) {
        System.out.println("After: " + jp.getSignature());
    }
    
    // 3. @AfterReturning - Runs after successful return
    @AfterReturning(
        pointcut = "execution(* com.example.service.*.*(..))",
        returning = "result"
    )
    public void afterReturning(JoinPoint jp, Object result) {
        System.out.println("Returned: " + result);
    }
    
    // 4. @AfterThrowing - Runs after exception
    @AfterThrowing(
        pointcut = "execution(* com.example.service.*.*(..))",
        throwing = "ex"
    )
    public void afterThrowing(JoinPoint jp, Exception ex) {
        System.out.println("Exception: " + ex.getMessage());
    }
    
    // 5. @Around - Wraps method execution
    @Around("execution(* com.example.service.*.*(..))")
    public Object around(ProceedingJoinPoint pjp) throws Throwable {
        System.out.println("Before method");
        
        try {
            Object result = pjp.proceed(); // Call actual method
            System.out.println("After method");
            return result;
        } catch (Exception e) {
            System.out.println("Exception: " + e.getMessage());
            throw e;
        }
    }
}
```

### Execution Flow with AOP

```
Client calls method
    ↓
Proxy intercepts call
    ↓
@Before advice
    ↓
@Around advice (before proceed)
    ↓
Actual method execution
    ↓
@Around advice (after proceed)
    ↓
@After advice (finally)
    ↓
@AfterReturning (if success) OR @AfterThrowing (if exception)
    ↓
Return to client
```

### Pointcut Expressions

```java
// Execution pointcut
@Pointcut("execution(modifiers? return-type package.class.method(params) throws?)")

// Examples:
@Pointcut("execution(* com.example.service.*.*(..))")
// Any method in service package

@Pointcut("execution(public * com.example.service.UserService.*(..))")
// Any public method in UserService

@Pointcut("execution(* com.example.service.*.save*(..))")
// Methods starting with 'save'

@Pointcut("execution(* com.example.service.*.*(..)) && args(user)")
// Methods with User parameter

// Within pointcut
@Pointcut("within(com.example.service..*)")
// Any method within service package

// Annotation pointcut
@Pointcut("@annotation(org.springframework.transaction.annotation.Transactional)")
// Methods annotated with @Transactional

// Bean pointcut
@Pointcut("bean(userService)")
// Methods in bean named 'userService'

// Combining pointcuts
@Pointcut("execution(* com.example.service.*.*(..)) && @annotation(Loggable)")
// Methods in service package AND annotated with @Loggable
```

### Real-World Example: Performance Monitoring

```java
@Aspect
@Component
public class PerformanceAspect {
    
    private static final Logger logger = LoggerFactory.getLogger(PerformanceAspect.class);
    
    @Around("@annotation(com.example.annotation.Timed)")
    public Object measureExecutionTime(ProceedingJoinPoint joinPoint) throws Throwable {
        long start = System.currentTimeMillis();
        
        try {
            Object result = joinPoint.proceed();
            return result;
        } finally {
            long duration = System.currentTimeMillis() - start;
            logger.info("{} executed in {} ms", 
                joinPoint.getSignature(), duration);
        }
    }
}

// Custom annotation
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface Timed { }

// Usage
@Service
public class UserService {
    @Timed
    public User findUser(Long id) {
        // Method execution time will be logged
        return userRepository.findById(id);
    }
}
```

### 🔍 Under the Hood: How AOP Works

```java
// 1. Spring scans for @Aspect classes
@Aspect
@Component
public class LoggingAspect {
    @Before("execution(* com.example.service.*.*(..))")
    public void log(JoinPoint jp) { }
}

// 2. Creates Advisor (Pointcut + Advice)
Advisor advisor = new Advisor(pointcut, advice);

// 3. For each bean, checks if any pointcut matches
if (pointcutMatches(bean)) {
    // 4. Create proxy with advisors
    Object proxy = proxyFactory.createProxy(bean, advisors);
    return proxy;
}

// 5. When method is called, proxy intercepts
public Object invoke(MethodInvocation invocation) {
    // Execute @Before advice
    beforeAdvice.invoke();
    
    // Execute actual method
    Object result = invocation.proceed();
    
    // Execute @After advice
    afterAdvice.invoke();
    
    return result;
}
```

### 🎯 Interview Tip

**Q: "Explain AOP in Spring."**

**A:** "AOP (Aspect-Oriented Programming) allows separating cross-cutting concerns from business logic.

**Key concepts:**
- **Aspect**: Module containing cross-cutting logic (@Aspect)
- **Pointcut**: Expression defining where to apply aspect
- **Advice**: Action to take (before, after, around)
- **Join Point**: Point in execution (method call)

**How it works:**
1. Spring scans for @Aspect classes
2. Creates advisors (pointcut + advice)
3. For beans matching pointcuts, creates proxies
4. Proxy intercepts method calls and applies advice

**Advice types:**
- @Before: Before method execution
- @After: After method (finally)
- @AfterReturning: After successful return
- @AfterThrowing: After exception
- @Around: Wraps entire method

**Common use cases:**
- @Transactional: Transaction management
- @Cacheable: Caching
- @Async: Asynchronous execution
- Custom: Logging, security, performance monitoring

**Example:**
```java
@Aspect
@Component
public class LoggingAspect {
    @Around(\"@annotation(Timed)\")
    public Object measureTime(ProceedingJoinPoint pjp) throws Throwable {
        long start = System.currentTimeMillis();
        Object result = pjp.proceed();
        long duration = System.currentTimeMillis() - start;
        log.info(\"Executed in {} ms\", duration);
        return result;
    }
}
```

**Limitation:** Self-invocation bypasses proxy, so AOP doesn't work for internal method calls."

---

## 6. How Spring Manages Memory and Objects

### Bean Storage

```java
// Spring stores beans in maps
public class DefaultSingletonBeanRegistry {
    // Singleton beans cache
    private final Map<String, Object> singletonObjects = new ConcurrentHashMap<>(256);
    
    // Early singleton objects (for circular dependency resolution)
    private final Map<String, Object> earlySingletonObjects = new HashMap<>(16);
    
    // Singleton factories
    private final Map<String, ObjectFactory<?>> singletonFactories = new HashMap<>(16);
    
    // Bean names in creation order
    private final Set<String> registeredSingletons = new LinkedHashSet<>(256);
    
    // Beans currently in creation (for circular dependency detection)
    private final Set<String> singletonsCurrentlyInCreation = 
        Collections.newSetFromMap(new ConcurrentHashMap<>(16));
}
```

### Memory Structure

```
ApplicationContext
    ↓
BeanFactory
    ↓
┌─────────────────────────────────────────────┐
│  singletonObjects Map                       │
│  ┌───────────────────────────────────────┐  │
│  │ "userService" → UserService instance  │  │
│  │ "orderService" → OrderService instance│  │
│  │ "dataSource" → DataSource instance    │  │
│  └───────────────────────────────────────┘  │
└─────────────────────────────────────────────┘
```

### Singleton Bean Lifecycle

```java
// 1. Bean requested
Object bean = applicationContext.getBean("userService");

// 2. Check cache
Object singleton = singletonObjects.get("userService");
if (singleton != null) {
    return singleton; // Return cached instance
}

// 3. Create bean (if not in cache)
Object newBean = createBean("userService");

// 4. Store in cache
singletonObjects.put("userService", newBean);

// 5. Return bean
return newBean;
```

### Prototype Bean Lifecycle

```java
// 1. Bean requested
Object bean = applicationContext.getBean("shoppingCart");

// 2. Always create new instance (no cache check)
Object newBean = createBean("shoppingCart");

// 3. Return bean (NOT cached)
return newBean;

// Note: Spring doesn't track prototype beans
// You're responsible for cleanup
```

### Circular Dependency Resolution

```java
// Problem: A depends on B, B depends on A
@Service
public class ServiceA {
    @Autowired
    private ServiceB serviceB;
}

@Service
public class ServiceB {
    @Autowired
    private ServiceA serviceA;
}

// Spring's solution: Three-level cache
// Level 1: Fully initialized singletons
private final Map<String, Object> singletonObjects = new ConcurrentHashMap<>();

// Level 2: Early singleton objects (partially initialized)
private final Map<String, Object> earlySingletonObjects = new HashMap<>();

// Level 3: Singleton factories
private final Map<String, ObjectFactory<?>> singletonFactories = new HashMap<>();

// Resolution process:
// 1. Create ServiceA (partially)
// 2. Put ServiceA factory in level 3
// 3. Inject dependencies into ServiceA
// 4. Need ServiceB → create ServiceB
// 5. Inject dependencies into ServiceB
// 6. Need ServiceA → get from level 3 (early reference)
// 7. Complete ServiceB initialization
// 8. Complete ServiceA initialization
```

### Memory Management

#### Bean Destruction

```java
// When ApplicationContext closes
context.close();

// Spring calls:
public void destroySingletons() {
    // Get all singleton beans
    String[] beanNames = getBeanDefinitionNames();
    
    // Destroy in reverse order of creation
    for (int i = beanNames.length - 1; i >= 0; i--) {
        String beanName = beanNames[i];
        Object bean = singletonObjects.remove(beanName);
        
        // Call @PreDestroy methods
        callPreDestroyMethods(bean);
        
        // Call DisposableBean.destroy()
        if (bean instanceof DisposableBean) {
            ((DisposableBean) bean).destroy();
        }
        
        // Call custom destroy method
        callCustomDestroyMethod(bean);
    }
}
```

#### Garbage Collection

```java
// Singleton beans
// - Held by ApplicationContext
// - Not garbage collected until context closes
// - Live for entire application lifetime

// Prototype beans
// - Not held by ApplicationContext
// - Garbage collected when no references exist
// - You manage lifecycle

@Component
@Scope("prototype")
public class TempBean {
    // Created on demand, GC'd when no references
}

// Usage
TempBean bean = context.getBean(TempBean.class);
// Use bean
bean = null; // Eligible for GC
```

### Memory Optimization Tips

#### 1. Use Lazy Initialization

```java
@Component
@Lazy // Created only when first accessed
public class HeavyService {
    public HeavyService() {
        // Expensive initialization
    }
}
```

#### 2. Use Prototype for Stateful Objects

```java
@Component
@Scope("prototype") // New instance per request
public class ShoppingCart {
    private List<Item> items = new ArrayList<>();
}
```

#### 3. Clean Up Resources

```java
@Component
public class DatabaseConnection {
    private Connection connection;
    
    @PostConstruct
    public void init() {
        connection = createConnection();
    }
    
    @PreDestroy
    public void cleanup() {
        if (connection != null) {
            connection.close(); // Release resources
        }
    }
}
```

#### 4. Avoid Memory Leaks

```java
// BAD - Memory leak
@Service
public class CacheService {
    private Map<String, Object> cache = new HashMap<>();
    
    public void cache(String key, Object value) {
        cache.put(key, value); // Never removed - memory leak!
    }
}

// GOOD - Bounded cache
@Service
public class CacheService {
    private Map<String, Object> cache = new LinkedHashMap<String, Object>(100, 0.75f, true) {
        protected boolean removeEldestEntry(Map.Entry eldest) {
            return size() > 100; // Limit size
        }
    };
}
```

### 🎯 Interview Tip

**Q: "How does Spring manage memory and bean lifecycle?"**

**A:** "Spring manages beans in different ways based on scope:

**Singleton Beans (default):**
- One instance per ApplicationContext
- Stored in `singletonObjects` map
- Created at startup (eager) or first access (lazy)
- Held by context for entire application lifetime
- Destroyed when context closes

**Prototype Beans:**
- New instance per request
- NOT cached by Spring
- Garbage collected when no references exist
- Spring doesn't call @PreDestroy (you manage cleanup)

**Circular Dependencies:**
Spring uses three-level cache:
1. Fully initialized singletons
2. Early singleton objects (partially initialized)
3. Singleton factories

This allows A → B → A dependencies.

**Memory Management:**
- Singleton beans live until context closes
- Prototype beans are GC'd when unreferenced
- Use @PreDestroy to release resources
- Use @Lazy for expensive beans
- Avoid memory leaks in caches and collections

**Best practices:**
- Use singleton for stateless services
- Use prototype for stateful objects
- Always clean up resources in @PreDestroy
- Be careful with collections that grow indefinitely"

---

## Module 3 Summary

### Key Takeaways

1. **Startup**: Spring scans → creates BeanDefinitions → instantiates beans → injects dependencies
2. **Classpath Scanning**: Uses ASM to read bytecode without loading classes
3. **Annotations**: Processed at runtime using reflection and BeanPostProcessors
4. **Proxies**: JDK Dynamic Proxy (interface) or CGLIB (class)
5. **AOP**: Aspects applied via proxies, intercept method calls
6. **Memory**: Singleton beans cached, prototype beans not tracked

### Next Steps

Now you understand Spring internals. Next, we'll explore Spring MVC for building web applications.

**Continue to:** [Module 4: Spring MVC](../04-spring-mvc/README.md)
