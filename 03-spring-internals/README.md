# Module 3: Spring Internals (UNDER THE HOOD)

## Overview

This module reveals what happens inside Spring Framework. Understanding these internals is crucial for:
- Debugging complex issues
- Performance optimization
- Architecture reviews
- Technical interviews
- Confident audit explanations

## Table of Contents

1. [How Spring Starts Internally](#1-how-spring-starts-internally)
2. [Classpath Scanning](#2-classpath-scanning)
3. [How Annotations Are Processed](#3-how-annotations-are-processed)
4. [Proxying (JDK Dynamic Proxy vs CGLIB)](#4-proxying-jdk-dynamic-proxy-vs-cglib)
5. [AOP Internals](#5-aop-internals)
6. [How Spring Manages Memory and Objects](#6-how-spring-manages-memory-and-objects)

---

## 1. How Spring Starts Internally

### Spring Boot Application Startup Flow

```
main() method
    ↓
SpringApplication.run()
    ↓
1. Create SpringApplication instance
    ↓
2. Determine application type (Servlet/Reactive/None)
    ↓
3. Load ApplicationContextInitializers
    ↓
4. Load ApplicationListeners
    ↓
5. Determine main application class
    ↓
6. Run application
    ↓
7. Create ApplicationContext (based on type)
    ↓
8. Prepare ApplicationContext
    ↓
9. Load BeanDefinitions
    ↓
10. Refresh ApplicationContext
    ↓
11. Register shutdown hook
    ↓
12. Return ApplicationContext
```

### Detailed Startup Process

#### Step 1: SpringApplication Creation

```java
@SpringBootApplication
public class Application {
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}

// What happens internally:
public static ConfigurableApplicationContext run(Class<?> primarySource, String... args) {
    return new SpringApplication(primarySource).run(args);
}
```

#### Step 2: Application Type Detection

```java
// Spring determines the application type
public enum WebApplicationType {
    NONE,      // Non-web application
    SERVLET,   // Traditional Spring MVC (Tomcat)
    REACTIVE   // Spring WebFlux (Netty)
}

// Detection logic (simplified)
private WebApplicationType deduceWebApplicationType() {
    if (ClassUtils.isPresent("org.springframework.web.reactive.DispatcherHandler")) {
        return WebApplicationType.REACTIVE;
    }
    if (ClassUtils.isPresent("org.springframework.web.servlet.DispatcherServlet")) {
        return WebApplicationType.SERVLET;
    }
    return WebApplicationType.NONE;
}
```

#### Step 3: Load Spring Factories

```java
// Spring loads META-INF/spring.factories from classpath
// This file contains auto-configuration classes

// Example spring.factories content:
org.springframework.boot.autoconfigure.EnableAutoConfiguration=\
org.springframework.boot.autoconfigure.jdbc.DataSourceAutoConfiguration,\
org.springframework.boot.autoconfigure.orm.jpa.HibernateJpaAutoConfiguration,\
org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration
```

#### Step 4: Create ApplicationContext

```java
// Based on application type, Spring creates appropriate context
protected ConfigurableApplicationContext createApplicationContext() {
    Class<?> contextClass = this.applicationContextClass;
    if (contextClass == null) {
        switch (this.webApplicationType) {
            case SERVLET:
                contextClass = AnnotationConfigServletWebServerApplicationContext.class;
                break;
            case REACTIVE:
                contextClass = AnnotationConfigReactiveWebServerApplicationContext.class;
                break;
            default:
                contextClass = AnnotationConfigApplicationContext.class;
        }
    }
    return (ConfigurableApplicationContext) BeanUtils.instantiateClass(contextClass);
}
```

#### Step 5: Refresh ApplicationContext

This is where the magic happens!

```java
public void refresh() throws BeansException {
    synchronized (this.startupShutdownMonitor) {
        // 1. Prepare context for refresh
        prepareRefresh();
        
        // 2. Tell subclass to refresh internal bean factory
        ConfigurableListableBeanFactory beanFactory = obtainFreshBeanFactory();
        
        // 3. Prepare bean factory for use in this context
        prepareBeanFactory(beanFactory);
        
        try {
            // 4. Allow post-processing of bean factory (subclass hook)
            postProcessBeanFactory(beanFactory);
            
            // 5. Invoke BeanFactoryPostProcessors
            invokeBeanFactoryPostProcessors(beanFactory);
            
            // 6. Register BeanPostProcessors
            registerBeanPostProcessors(beanFactory);
            
            // 7. Initialize message source for i18n
            initMessageSource();
            
            // 8. Initialize event multicaster
            initApplicationEventMulticaster();
            
            // 9. Initialize other special beans (subclass hook)
            onRefresh();
            
            // 10. Register listeners
            registerListeners();
            
            // 11. Instantiate all remaining (non-lazy) singletons
            finishBeanFactoryInitialization(beanFactory);
            
            // 12. Publish corresponding event
            finishRefresh();
        }
        catch (BeansException ex) {
            // Destroy already created singletons
            destroyBeans();
            throw ex;
        }
    }
}
```

### Deep Dive: Bean Creation Process

```
finishBeanFactoryInitialization()
    ↓
preInstantiateSingletons()
    ↓
For each bean definition:
    ↓
getBean(beanName)
    ↓
doGetBean(beanName)
    ↓
1. Check if bean already exists in cache
    ↓ (if not)
2. Check for circular dependency
    ↓
3. Get bean definition
    ↓
4. Create bean dependencies first (recursive)
    ↓
5. createBean(beanName, beanDefinition)
    ↓
6. doCreateBean()
    ↓
7. createBeanInstance() - Call constructor
    ↓
8. populateBean() - Inject dependencies
    ↓
9. initializeBean()
    ↓
    a. invokeAwareMethods()
    b. applyBeanPostProcessorsBeforeInitialization()
    c. invokeInitMethods() - @PostConstruct
    d. applyBeanPostProcessorsAfterInitialization() - Create proxies
    ↓
10. Register bean for destruction
    ↓
11. Return bean instance
```

### Code Example: Simplified Spring Container

```java
public class SimpleSpringContainer {
    
    // Bean registry
    private Map<String, Object> singletonObjects = new ConcurrentHashMap<>();
    private Map<String, BeanDefinition> beanDefinitions = new HashMap<>();
    
    // Startup
    public void refresh() {
        // 1. Scan for components
        scanComponents();
        
        // 2. Create all singleton beans
        instantiateSingletons();
    }
    
    private void scanComponents() {
        // Find all classes with @Component, @Service, etc.
        Set<Class<?>> components = findComponents("com.example");
        
        for (Class<?> clazz : components) {
            BeanDefinition beanDef = new BeanDefinition();
            beanDef.setBeanClass(clazz);
            beanDef.setScope(getScope(clazz));
            
            String beanName = generateBeanName(clazz);
            beanDefinitions.put(beanName, beanDef);
        }
    }
    
    private void instantiateSingletons() {
        for (Map.Entry<String, BeanDefinition> entry : beanDefinitions.entrySet()) {
            String beanName = entry.getKey();
            BeanDefinition beanDef = entry.getValue();
            
            if (beanDef.isSingleton()) {
                getBean(beanName);
            }
        }
    }
    
    public Object getBean(String beanName) {
        // Check cache
        Object bean = singletonObjects.get(beanName);
        if (bean != null) {
            return bean;
        }
        
        // Create bean
        BeanDefinition beanDef = beanDefinitions.get(beanName);
        bean = createBean(beanName, beanDef);
        
        // Cache if singleton
        if (beanDef.isSingleton()) {
            singletonObjects.put(beanName, bean);
        }
        
        return bean;
    }
    
    private Object createBean(String beanName, BeanDefinition beanDef) {
        try {
            // 1. Instantiate
            Class<?> beanClass = beanDef.getBeanClass();
            Object bean = beanClass.getDeclaredConstructor().newInstance();
            
            // 2. Inject dependencies
            injectDependencies(bean);
            
            // 3. Initialize
            callInitMethods(bean);
            
            return bean;
        } catch (Exception e) {
            throw new RuntimeException("Failed to create bean: " + beanName, e);
        }
    }
    
    private void injectDependencies(Object bean) {
        Class<?> clazz = bean.getClass();
        
        // Find fields with @Autowired
        for (Field field : clazz.getDeclaredFields()) {
            if (field.isAnnotationPresent(Autowired.class)) {
                String dependencyName = field.getType().getSimpleName();
                dependencyName = Character.toLowerCase(dependencyName.charAt(0)) 
                    + dependencyName.substring(1);
                
                Object dependency = getBean(dependencyName);
                
                field.setAccessible(true);
                try {
                    field.set(bean, dependency);
                } catch (IllegalAccessException e) {
                    throw new RuntimeException(e);
                }
            }
        }
    }
    
    private void callInitMethods(Object bean) {
        Class<?> clazz = bean.getClass();
        
        // Find methods with @PostConstruct
        for (Method method : clazz.getDeclaredMethods()) {
            if (method.isAnnotationPresent(PostConstruct.class)) {
                method.setAccessible(true);
                try {
                    method.invoke(bean);
                } catch (Exception e) {
                    throw new RuntimeException(e);
                }
            }
        }
    }
}
```

### 🔍 Under the Hood: BeanDefinition

```java
// BeanDefinition holds metadata about a bean
public class BeanDefinition {
    private String beanClassName;
    private String scope = "singleton";
    private boolean lazyInit = false;
    private String initMethodName;
    private String destroyMethodName;
    private ConstructorArgumentValues constructorArgumentValues;
    private MutablePropertyValues propertyValues;
    private String factoryBeanName;
    private String factoryMethodName;
    
    // Getters and setters...
}

// Example: How Spring creates BeanDefinition
@Service
public class UserService {
    @Autowired
    private UserRepository repository;
    
    @PostConstruct
    public void init() { }
}

// Spring creates BeanDefinition:
BeanDefinition beanDef = new BeanDefinition();
beanDef.setBeanClassName("com.example.UserService");
beanDef.setScope("singleton");
beanDef.setLazyInit(false);
// Stores dependency: UserRepository
// Stores init method: init()
```

### Startup Timeline

```
Time 0ms: main() called
    ↓
Time 10ms: SpringApplication created
    ↓
Time 50ms: ApplicationContext created
    ↓
Time 100ms: Component scanning starts
    ↓
Time 300ms: BeanDefinitions registered
    ↓
Time 350ms: BeanFactoryPostProcessors executed
    ↓
Time 400ms: Bean instantiation starts
    ↓
Time 800ms: All singleton beans created
    ↓
Time 850ms: Embedded Tomcat started
    ↓
Time 1000ms: Application ready
```

### 🎯 Interview Tip

**Q: "Explain how Spring Boot application starts."**

**A:** "Spring Boot startup involves several phases:

**1. Initialization:**
- `SpringApplication.run()` is called
- Spring determines application type (Servlet/Reactive/None)
- Loads `spring.factories` for auto-configuration classes

**2. Context Creation:**
- Creates appropriate ApplicationContext (e.g., AnnotationConfigServletWebServerApplicationContext)
- Prepares context for refresh

**3. Bean Definition Phase:**
- Component scanning finds classes with @Component, @Service, etc.
- Creates BeanDefinitions (metadata about beans)
- Registers BeanDefinitions in BeanFactory

**4. Bean Creation Phase (refresh()):**
- Invokes BeanFactoryPostProcessors (modify bean definitions)
- Registers BeanPostProcessors (intercept bean creation)
- Instantiates all singleton beans:
  - Calls constructor
  - Injects dependencies
  - Calls @PostConstruct methods
  - Creates proxies (for AOP, transactions)

**5. Finalization:**
- Starts embedded server (Tomcat/Jetty)
- Publishes ApplicationReadyEvent
- Application is ready to serve requests

**Key insight:** Spring creates all singleton beans eagerly at startup (fail-fast), so configuration errors are caught immediately, not at runtime."

---

## 2. Classpath Scanning

### How Classpath Scanning Works

```
@ComponentScan("com.example")
    ↓
1. Convert package to path: com/example
    ↓
2. Get ClassLoader
    ↓
3. Find all resources matching path
    ↓
4. For each resource (directory or JAR):
    ↓
5. Read .class files
    ↓
6. Use ASM library to read class metadata (without loading class)
    ↓
7. Check for stereotype annotations
    ↓
8. If match found, create BeanDefinition
    ↓
9. Register BeanDefinition
```

### ASM - Reading Class Metadata

Spring uses **ASM** (bytecode manipulation library) to read class files without loading them into JVM.

```java
// Simplified version of what Spring does
public class ClassScanner {
    
    public Set<BeanDefinition> scan(String basePackage) {
        Set<BeanDefinition> beanDefinitions = new HashSet<>();
        
        // Convert package to path
        String path = basePackage.replace('.', '/');
        
        try {
            // Get all resources
            Enumeration<URL> resources = classLoader.getResources(path);
            
            while (resources.hasMoreElements()) {
                URL resource = resources.nextElement();
                
                if (resource.getProtocol().equals("file")) {
                    // Scan directory
                    scanDirectory(new File(resource.toURI()), basePackage, beanDefinitions);
                } else if (resource.getProtocol().equals("jar")) {
                    // Scan JAR file
                    scanJar(resource, basePackage, beanDefinitions);
                }
            }
        } catch (Exception e) {
            throw new RuntimeException(e);
        }
        
        return beanDefinitions;
    }
    
    private void scanDirectory(File directory, String packageName, 
                               Set<BeanDefinition> beanDefinitions) {
        File[] files = directory.listFiles();
        
        for (File file : files) {
            if (file.isDirectory()) {
                scanDirectory(file, packageName + "." + file.getName(), beanDefinitions);
            } else if (file.getName().endsWith(".class")) {
                String className = packageName + "." + 
                    file.getName().substring(0, file.getName().length() - 6);
                
                checkClass(className, beanDefinitions);
            }
        }
    }
    
    private void checkClass(String className, Set<BeanDefinition> beanDefinitions) {
        try {
            // Use ASM to read class metadata (doesn't load class)
            ClassReader classReader = new ClassReader(className);
            ClassMetadataReadingVisitor visitor = new ClassMetadataReadingVisitor();
            classReader.accept(visitor, ClassReader.SKIP_CODE);
            
            // Check if class has stereotype annotation
            if (visitor.hasStereotypeAnnotation()) {
                BeanDefinition beanDef = new BeanDefinition();
                beanDef.setBeanClassName(className);
                beanDefinitions.add(beanDef);
            }
        } catch (IOException e) {
            // Handle exception
        }
    }
}
```

### Why ASM Instead of Class.forName()?

```java
// BAD - Loading class into JVM
Class<?> clazz = Class.forName("com.example.UserService");
// Problems:
// - Loads class into memory
// - Executes static initializers
// - May cause ClassNotFoundException
// - Slower

// GOOD - Reading class metadata with ASM
ClassReader reader = new ClassReader("com.example.UserService");
// Benefits:
// - Doesn't load class
// - Faster
// - Can read from JAR without extraction
// - No side effects
```

### MetadataReader

Spring provides `MetadataReader` interface:

```java
public interface MetadataReader {
    // Get resource (file location)
    Resource getResource();
    
    // Get class metadata (name, interfaces, superclass)
    ClassMetadata getClassMetadata();
    
    // Get annotation metadata
    AnnotationMetadata getAnnotationMetadata();
}

// Usage
MetadataReaderFactory factory = new SimpleMetadataReaderFactory();
MetadataReader reader = factory.getMetadataReader("com.example.UserService");

// Check annotations without loading class
AnnotationMetadata metadata = reader.getAnnotationMetadata();
if (metadata.hasAnnotation("org.springframework.stereotype.Service")) {
    // Create bean definition
}
```

### Component Index (Spring 5+)

For faster startup, Spring 5+ supports component indexing:

```xml
<!-- Add to pom.xml -->
<dependency>
    <groupId>org.springframework</groupId>
    <artifactId>spring-context-indexer</artifactId>
    <optional>true</optional>
</dependency>
```

**How it works:**
```
Compile time:
    ↓
Annotation processor generates META-INF/spring.components
    ↓
Contains list of all components
    ↓
Runtime:
    ↓
Spring reads index instead of scanning classpath
    ↓
Faster startup (no need to scan all classes)
```

**Example spring.components:**
```
com.example.UserService=org.springframework.stereotype.Component
com.example.UserRepository=org.springframework.stereotype.Component
com.example.UserController=org.springframework.stereotype.Component
```

### 🎯 Interview Tip

**Q: "How does Spring scan for components?"**

**A:** "Spring's component scanning process:

**1. Path Resolution:**
- Converts package name (com.example) to path (com/example)
- Uses ClassLoader to find all resources matching that path

**2. Resource Scanning:**
- Scans directories and JAR files
- Finds all .class files in specified packages

**3. Metadata Reading:**
- Uses ASM library to read class bytecode
- Extracts metadata WITHOUT loading class into JVM
- Checks for stereotype annotations (@Component, @Service, etc.)

**4. BeanDefinition Creation:**
- Creates BeanDefinition for each component found
- Registers in BeanDefinitionRegistry

**Why ASM?**
- Faster than Class.forName() (doesn't load class)
- No side effects (no static initializers)
- Can read from JARs efficiently

**Optimization:**
- Spring 5+ supports component indexing
- Index generated at compile time (META-INF/spring.components)
- Eliminates need for classpath scanning
- Significantly faster startup for large applications"

---

## 3. How Annotations Are Processed

### Annotation Processing Flow

```
Class with annotations
    ↓
Compiled to bytecode (annotations stored in .class file)
    ↓
Runtime: Spring reads bytecode
    ↓
Finds annotations using reflection or ASM
    ↓
Processes annotations based on type
    ↓
Takes appropriate action
```

### Types of Annotation Processing

#### 1. Compile-Time Processing (Annotation Processors)

```java
// Example: Lombok @Getter
@Getter
public class User {
    private String name;
    // Lombok generates getter at compile time
}

// Compiled bytecode includes:
public String getName() {
    return this.name;
}
```

#### 2. Runtime Processing (Reflection)

```java
// Spring processes annotations at runtime
@Service
public class UserService {
    @Autowired
    private UserRepository repository;
}

// Spring uses reflection:
Class<?> clazz = UserService.class;

// Check class-level annotations
if (clazz.isAnnotationPresent(Service.class)) {
    // Create bean
}

// Check field annotations
for (Field field : clazz.getDeclaredFields()) {
    if (field.isAnnotationPresent(Autowired.class)) {
        // Inject dependency
    }
}
```

### How Spring Processes Common Annotations

#### @Component / @Service / @Repository / @Controller

```java
// During component scanning
public BeanDefinition processComponent(Class<?> clazz) {
    // Check for stereotype annotations
    if (clazz.isAnnotationPresent(Component.class) ||
        clazz.isAnnotationPresent(Service.class) ||
        clazz.isAnnotationPresent(Repository.class) ||
        clazz.isAnnotationPresent(Controller.class)) {
        
        // Create BeanDefinition
        BeanDefinition beanDef = new BeanDefinition();
        beanDef.setBeanClass(clazz);
        
        // Get bean name from annotation value
        Component component = clazz.getAnnotation(Component.class);
        String beanName = component.value();
        if (beanName.isEmpty()) {
            beanName = generateBeanName(clazz);
        }
        
        return beanDef;
    }
    return null;
}
```

#### @Autowired

```java
// During bean creation (populateBean phase)
public void processAutowired(Object bean) {
    Class<?> clazz = bean.getClass();
    
    // Process constructor injection
    for (Constructor<?> constructor : clazz.getConstructors()) {
        if (constructor.isAnnotationPresent(Autowired.class)) {
            Object[] args = resolveConstructorArguments(constructor);
            // Use this constructor
        }
    }
    
    // Process field injection
    for (Field field : clazz.getDeclaredFields()) {
        if (field.isAnnotationPresent(Autowired.class)) {
            Object dependency = resolveDependency(field.getType());
            field.setAccessible(true);
            field.set(bean, dependency);
        }
    }
    
    // Process method injection
    for (Method method : clazz.getDeclaredMethods()) {
        if (method.isAnnotationPresent(Autowired.class)) {
            Object[] args = resolveMethodArguments(method);
            method.invoke(bean, args);
        }
    }
}
```

#### @PostConstruct / @PreDestroy

```java
// Processed by CommonAnnotationBeanPostProcessor
public class CommonAnnotationBeanPostProcessor implements BeanPostProcessor {
    
    @Override
    public Object postProcessBeforeInitialization(Object bean, String beanName) {
        // Find @PostConstruct methods
        Class<?> clazz = bean.getClass();
        for (Method method : clazz.getDeclaredMethods()) {
            if (method.isAnnotationPresent(PostConstruct.class)) {
                method.setAccessible(true);
                try {
                    method.invoke(bean);
                } catch (Exception e) {
                    throw new RuntimeException(e);
                }
            }
        }
        return bean;
    }
    
    // @PreDestroy processed during bean destruction
}
```

#### @Value

```java
// Processed by AutowiredAnnotationBeanPostProcessor
public void processValue(Object bean) {
    Class<?> clazz = bean.getClass();
    
    for (Field field : clazz.getDeclaredFields()) {
        if (field.isAnnotationPresent(Value.class)) {
            Value valueAnnotation = field.getAnnotation(Value.class);
            String expression = valueAnnotation.value();
            
            // Resolve expression (e.g., ${db.url})
            Object value = resolveExpression(expression);
            
            field.setAccessible(true);
            field.set(bean, value);
        }
    }
}

private Object resolveExpression(String expression) {
    if (expression.startsWith("${") && expression.endsWith("}")) {
        // Property placeholder: ${db.url}
        String propertyName = expression.substring(2, expression.length() - 1);
        return environment.getProperty(propertyName);
    } else if (expression.startsWith("#{") && expression.endsWith("}")) {
        // SpEL expression: #{userService.getCount()}
        return spelParser.parseExpression(expression).getValue();
    }
    return expression;
}
```

#### @Transactional

```java
// Processed by TransactionInterceptor (AOP)
public class TransactionInterceptor implements MethodInterceptor {
    
    @Override
    public Object invoke(MethodInvocation invocation) throws Throwable {
        Method method = invocation.getMethod();
        
        if (method.isAnnotationPresent(Transactional.class)) {
            Transactional tx = method.getAnnotation(Transactional.class);
            
            // Start transaction
            TransactionStatus status = transactionManager.getTransaction(
                new DefaultTransactionDefinition()
            );
            
            try {
                // Execute method
                Object result = invocation.proceed();
                
                // Commit transaction
                transactionManager.commit(status);
                
                return result;
            } catch (Exception e) {
                // Rollback transaction
                transactionManager.rollback(status);
                throw e;
            }
        }
        
        return invocation.proceed();
    }
}
```

### Meta-Annotations

Spring supports meta-annotations (annotations on annotations):

```java
// @Service is meta-annotated with @Component
@Target(ElementType.TYPE)
@Retention(RetentionPolicy.RUNTIME)
@Documented
@Component // Meta-annotation
public @interface Service {
    @AliasFor(annotation = Component.class)
    String value() default "";
}

// Spring recognizes @Service as @Component
@Service
public class UserService { }
// Treated as if annotated with @Component
```

### Custom Annotations

```java
// Define custom annotation
@Target(ElementType.TYPE)
@Retention(RetentionPolicy.RUNTIME)
@Service // Meta-annotation
public @interface MyService {
    String value() default "";
}

// Use custom annotation
@MyService
public class UserService { }
// Spring recognizes it as @Service (and @Component)
```

### Annotation Attributes

```java
@Service("userService")
@Scope("prototype")
@Lazy
public class UserService { }

// Spring reads attributes:
Service service = clazz.getAnnotation(Service.class);
String beanName = service.value(); // "userService"

Scope scope = clazz.getAnnotation(Scope.class);
String scopeValue = scope.value(); // "prototype"

boolean isLazy = clazz.isAnnotationPresent(Lazy.class); // true
```

### 🎯 Interview Tip

**Q: "How does Spring process annotations?"**

**A:** "Spring processes annotations at different stages:

**1. Component Scanning:**
- Uses ASM to read class bytecode
- Finds stereotype annotations (@Component, @Service, etc.)
- Creates BeanDefinitions

**2. Bean Creation:**
- Uses reflection to process annotations
- @Autowired: Injects dependencies
- @Value: Injects property values
- @PostConstruct: Calls initialization methods

**3. Post-Processing:**
- BeanPostProcessors intercept bean creation
- Process specific annotations:
  - @Transactional → Creates transaction proxy
  - @Async → Creates async proxy
  - @Cacheable → Creates caching proxy

**Key Points:**
- Annotations are stored in bytecode
- Spring uses reflection to read them at runtime
- Meta-annotations allow annotation composition
- Custom annotations can extend Spring's functionality

**Example:**
```java
@Service // Processed during component scanning
public class UserService {
    @Autowired // Processed during dependency injection
    private UserRepository repository;
    
    @PostConstruct // Processed by BeanPostProcessor
    public void init() { }
    
    @Transactional // Processed by AOP proxy
    public void saveUser(User user) { }
}
```
"

---

*[Continue to Part 2 of Module 3 for Proxying and AOP Internals...]*
