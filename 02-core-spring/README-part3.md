# Module 2: Core Spring Framework - Part 3

## Continuing from Part 2...

## 7. Annotations vs XML Configuration

Spring has evolved from XML-heavy configuration to annotation-based and Java-based configuration.

### Evolution of Configuration

```
Spring 1.x (2004)
    ↓ XML Configuration
Spring 2.x (2006)
    ↓ XML Namespaces
Spring 3.x (2009)
    ↓ Java Configuration (@Configuration)
Spring 4.x (2013)
    ↓ Annotation-driven
Spring 5.x+ (2017)
    ↓ Auto-configuration (Spring Boot)
```

### 1. XML Configuration (Legacy)

#### Basic Bean Definition

```xml
<!-- applicationContext.xml -->
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="http://www.springframework.org/schema/beans
       http://www.springframework.org/schema/beans/spring-beans.xsd">
    
    <!-- Bean definition -->
    <bean id="userRepository" class="com.example.UserRepositoryImpl"/>
    
    <!-- Bean with constructor injection -->
    <bean id="userService" class="com.example.UserServiceImpl">
        <constructor-arg ref="userRepository"/>
    </bean>
    
    <!-- Bean with setter injection -->
    <bean id="emailService" class="com.example.EmailServiceImpl">
        <property name="host" value="smtp.gmail.com"/>
        <property name="port" value="587"/>
    </bean>
    
    <!-- Bean with init and destroy methods -->
    <bean id="dataSource" 
          class="com.example.DataSource"
          init-method="init"
          destroy-method="cleanup">
        <property name="url" value="jdbc:mysql://localhost:3306/mydb"/>
    </bean>
    
    <!-- Bean scope -->
    <bean id="shoppingCart" 
          class="com.example.ShoppingCart"
          scope="prototype"/>
</beans>
```

#### Loading XML Configuration

```java
public class Application {
    public static void main(String[] args) {
        ApplicationContext context = 
            new ClassPathXmlApplicationContext("applicationContext.xml");
        
        UserService userService = context.getBean("userService", UserService.class);
        userService.createUser(new User("John"));
    }
}
```

#### XML Namespaces (Spring 2.0+)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:context="http://www.springframework.org/schema/context"
       xmlns:tx="http://www.springframework.org/schema/tx"
       xmlns:aop="http://www.springframework.org/schema/aop"
       xsi:schemaLocation="
           http://www.springframework.org/schema/beans
           http://www.springframework.org/schema/beans/spring-beans.xsd
           http://www.springframework.org/schema/context
           http://www.springframework.org/schema/context/spring-context.xsd
           http://www.springframework.org/schema/tx
           http://www.springframework.org/schema/tx/spring-tx.xsd
           http://www.springframework.org/schema/aop
           http://www.springframework.org/schema/aop/spring-aop.xsd">
    
    <!-- Component scanning -->
    <context:component-scan base-package="com.example"/>
    
    <!-- Enable annotations -->
    <context:annotation-config/>
    
    <!-- Transaction management -->
    <tx:annotation-driven/>
    
    <!-- AOP -->
    <aop:aspectj-autoproxy/>
    
    <!-- Property placeholder -->
    <context:property-placeholder location="classpath:application.properties"/>
</beans>
```

**Advantages of XML:**
- ✅ Centralized configuration
- ✅ No recompilation needed
- ✅ Clear separation of configuration and code

**Disadvantages of XML:**
- ❌ Verbose and repetitive
- ❌ No compile-time checking
- ❌ Harder to refactor
- ❌ No IDE support for navigation

### 2. Annotation-Based Configuration (Modern)

#### Stereotype Annotations

```java
// @Component - Generic component
@Component
public class MyComponent {
    // Spring will detect and register this bean
}

// @Service - Business logic layer
@Service
public class UserService {
    // Semantic meaning: This is a service
}

// @Repository - Data access layer
@Repository
public class UserRepository {
    // Semantic meaning: This is a repository
    // Also provides exception translation
}

// @Controller - Presentation layer (Spring MVC)
@Controller
public class UserController {
    // Semantic meaning: This is a web controller
}

// @RestController - REST API controller
@RestController
public class UserRestController {
    // Combines @Controller + @ResponseBody
}
```

**Hierarchy:**
```
@Component (base)
    ├── @Service
    ├── @Repository
    └── @Controller
            └── @RestController
```

#### Dependency Injection Annotations

```java
@Service
public class UserService {
    
    // 1. Constructor injection (recommended)
    private final UserRepository userRepository;
    
    @Autowired // Optional if single constructor
    public UserService(UserRepository userRepository) {
        this.userRepository = userRepository;
    }
    
    // 2. Setter injection
    private EmailService emailService;
    
    @Autowired
    public void setEmailService(EmailService emailService) {
        this.emailService = emailService;
    }
    
    // 3. Field injection (not recommended)
    @Autowired
    private ValidationService validationService;
    
    // 4. Optional dependency
    @Autowired(required = false)
    private SmsService smsService;
    
    // 5. Qualifier (when multiple beans of same type)
    @Autowired
    @Qualifier("primaryEmailService")
    private EmailService primaryEmailService;
}
```

#### Configuration Annotations

```java
// Lifecycle
@PostConstruct
public void init() {
    // Called after dependency injection
}

@PreDestroy
public void cleanup() {
    // Called before bean destruction
}

// Scope
@Component
@Scope("prototype")
public class ShoppingCart { }

// Lazy initialization
@Component
@Lazy
public class HeavyService { }

// Primary bean (when multiple candidates)
@Service
@Primary
public class PrimaryUserService implements UserService { }

// Conditional bean creation
@Component
@ConditionalOnProperty(name = "feature.enabled", havingValue = "true")
public class FeatureService { }

// Profile-specific beans
@Component
@Profile("dev")
public class DevDataSource { }

@Component
@Profile("prod")
public class ProdDataSource { }
```

### 3. Java-Based Configuration (Spring 3.0+)

#### @Configuration Classes

```java
@Configuration
public class AppConfig {
    
    // Define a bean
    @Bean
    public UserRepository userRepository() {
        return new UserRepositoryImpl();
    }
    
    // Bean with dependencies
    @Bean
    public UserService userService() {
        return new UserServiceImpl(userRepository());
    }
    
    // Bean with custom name
    @Bean(name = "emailSvc")
    public EmailService emailService() {
        return new EmailServiceImpl();
    }
    
    // Bean with init and destroy methods
    @Bean(initMethod = "init", destroyMethod = "cleanup")
    public DataSource dataSource() {
        DataSource ds = new DataSource();
        ds.setUrl("jdbc:mysql://localhost:3306/mydb");
        return ds;
    }
    
    // Bean with scope
    @Bean
    @Scope("prototype")
    public ShoppingCart shoppingCart() {
        return new ShoppingCart();
    }
    
    // Conditional bean
    @Bean
    @ConditionalOnMissingBean
    public UserService defaultUserService() {
        return new DefaultUserServiceImpl();
    }
}
```

#### Loading Java Configuration

```java
public class Application {
    public static void main(String[] args) {
        ApplicationContext context = 
            new AnnotationConfigApplicationContext(AppConfig.class);
        
        UserService userService = context.getBean(UserService.class);
        userService.createUser(new User("John"));
    }
}
```

#### Multiple Configuration Classes

```java
// Main configuration
@Configuration
@Import({DataConfig.class, ServiceConfig.class})
public class AppConfig {
    // Main configuration
}

// Data configuration
@Configuration
public class DataConfig {
    @Bean
    public DataSource dataSource() {
        return new DataSource();
    }
}

// Service configuration
@Configuration
public class ServiceConfig {
    @Bean
    public UserService userService() {
        return new UserServiceImpl();
    }
}
```

#### Importing XML into Java Config

```java
@Configuration
@ImportResource("classpath:legacy-config.xml")
public class AppConfig {
    // Java configuration
}
```

### 4. Spring Boot Auto-Configuration

```java
// This single annotation does it all!
@SpringBootApplication
public class Application {
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}

// @SpringBootApplication combines:
// - @Configuration
// - @EnableAutoConfiguration
// - @ComponentScan
```

**What Spring Boot auto-configures:**
- DataSource (if database driver on classpath)
- JPA EntityManagerFactory
- TransactionManager
- Spring MVC DispatcherServlet
- Embedded Tomcat/Jetty
- And much more...

### Configuration Comparison

#### Same Application - Three Approaches

**Scenario:** Configure UserService with UserRepository dependency

#### Approach 1: XML Configuration

```xml
<!-- applicationContext.xml -->
<beans>
    <bean id="userRepository" class="com.example.UserRepositoryImpl"/>
    
    <bean id="userService" class="com.example.UserServiceImpl">
        <constructor-arg ref="userRepository"/>
    </bean>
</beans>
```

```java
// Java classes (no Spring annotations)
public class UserServiceImpl {
    private final UserRepository userRepository;
    
    public UserServiceImpl(UserRepository userRepository) {
        this.userRepository = userRepository;
    }
}

// Load configuration
ApplicationContext context = new ClassPathXmlApplicationContext("applicationContext.xml");
```

#### Approach 2: Annotation Configuration

```java
@Repository
public class UserRepositoryImpl implements UserRepository {
    // Implementation
}

@Service
public class UserServiceImpl {
    private final UserRepository userRepository;
    
    @Autowired
    public UserServiceImpl(UserRepository userRepository) {
        this.userRepository = userRepository;
    }
}

@Configuration
@ComponentScan("com.example")
public class AppConfig {
    // No bean definitions needed - component scanning
}

// Load configuration
ApplicationContext context = new AnnotationConfigApplicationContext(AppConfig.class);
```

#### Approach 3: Java Configuration

```java
// POJOs (no Spring annotations)
public class UserRepositoryImpl implements UserRepository {
    // Implementation
}

public class UserServiceImpl {
    private final UserRepository userRepository;
    
    public UserServiceImpl(UserRepository userRepository) {
        this.userRepository = userRepository;
    }
}

@Configuration
public class AppConfig {
    @Bean
    public UserRepository userRepository() {
        return new UserRepositoryImpl();
    }
    
    @Bean
    public UserService userService() {
        return new UserServiceImpl(userRepository());
    }
}

// Load configuration
ApplicationContext context = new AnnotationConfigApplicationContext(AppConfig.class);
```

#### Approach 4: Spring Boot

```java
@Repository
public class UserRepositoryImpl implements UserRepository {
    // Implementation
}

@Service
public class UserServiceImpl {
    private final UserRepository userRepository;
    
    public UserServiceImpl(UserRepository userRepository) {
        this.userRepository = userRepository;
    }
}

@SpringBootApplication
public class Application {
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}
```

### When to Use Each Approach

| Approach | When to Use |
|----------|-------------|
| **XML** | Legacy projects, external configuration |
| **Annotations** | Modern projects, component scanning |
| **Java Config** | Type-safe configuration, complex bean creation |
| **Spring Boot** | New projects, rapid development |

### Best Practices

#### ✅ DO: Use Annotations for Components

```java
@Service
public class UserService {
    // Let Spring discover this
}
```

#### ✅ DO: Use Java Config for Third-Party Beans

```java
@Configuration
public class ThirdPartyConfig {
    @Bean
    public RestTemplate restTemplate() {
        // Configure third-party library
        return new RestTemplate();
    }
}
```

#### ✅ DO: Use Properties for External Configuration

```java
@Configuration
public class DataSourceConfig {
    @Value("${db.url}")
    private String url;
    
    @Value("${db.username}")
    private String username;
    
    @Bean
    public DataSource dataSource() {
        DataSource ds = new DataSource();
        ds.setUrl(url);
        ds.setUsername(username);
        return ds;
    }
}
```

```properties
# application.properties
db.url=jdbc:mysql://localhost:3306/mydb
db.username=root
```

#### ❌ DON'T: Mix Configuration Styles Unnecessarily

```java
// BAD - Mixing without reason
@Configuration
@ImportResource("classpath:beans.xml") // XML
public class AppConfig {
    @Bean // Java config
    public UserService userService() {
        return new UserServiceImpl();
    }
}

@Component // Annotation
public class SomeService { }
```

### 🎯 Interview Tip

**Q: "What are the different ways to configure Spring, and which do you prefer?"**

**A:** "Spring supports three main configuration approaches:

**1. XML Configuration (Legacy):**
- Centralized configuration in XML files
- No code changes needed
- Verbose and lacks compile-time checking
- Used in legacy projects

**2. Annotation-Based Configuration:**
- Uses @Component, @Service, @Repository, @Controller
- Configuration lives with the code
- Type-safe and refactoring-friendly
- Requires component scanning

**3. Java-Based Configuration:**
- Uses @Configuration and @Bean
- Fully type-safe
- Better for complex bean creation
- Good for third-party libraries

**My preference:**
- **Annotations** (@Service, @Repository) for my own components
- **Java Config** (@Configuration, @Bean) for third-party beans and complex configuration
- **Properties files** for environment-specific values

**Spring Boot** combines all these with auto-configuration, which is ideal for new projects.

**Example:**
```java
@Service // My component
public class UserService { }

@Configuration // Third-party beans
public class AppConfig {
    @Bean
    public RestTemplate restTemplate() {
        return new RestTemplate();
    }
}
```

I avoid XML unless working with legacy code."

---

## 8. Component Scanning

Component scanning is how Spring automatically discovers and registers beans.

### How Component Scanning Works

```
1. Spring starts
   ↓
2. Reads @ComponentScan configuration
   ↓
3. Scans specified packages
   ↓
4. Finds classes with stereotype annotations
   (@Component, @Service, @Repository, @Controller)
   ↓
5. Creates BeanDefinitions
   ↓
6. Registers beans in ApplicationContext
   ↓
7. Performs dependency injection
```

### Basic Component Scanning

#### Using @ComponentScan

```java
@Configuration
@ComponentScan("com.example")
public class AppConfig {
    // Spring will scan com.example and all sub-packages
}
```

#### Using @SpringBootApplication

```java
@SpringBootApplication // Includes @ComponentScan
public class Application {
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}

// Scans the package of Application class and all sub-packages
```

### Package Structure Best Practices

```
com.example.myapp
├── Application.java (@SpringBootApplication)
├── controller
│   ├── UserController.java
│   └── ProductController.java
├── service
│   ├── UserService.java
│   └── ProductService.java
├── repository
│   ├── UserRepository.java
│   └── ProductRepository.java
├── model
│   ├── User.java
│   └── Product.java
└── config
    └── AppConfig.java

// Application.java at root scans all sub-packages
```

### Advanced Component Scanning

#### Multiple Base Packages

```java
@Configuration
@ComponentScan(basePackages = {
    "com.example.service",
    "com.example.repository",
    "com.example.controller"
})
public class AppConfig { }
```

#### Type-Safe Package Scanning

```java
@Configuration
@ComponentScan(basePackageClasses = {
    UserService.class,      // Scans package of UserService
    ProductService.class    // Scans package of ProductService
})
public class AppConfig { }
```

#### Include Filters

```java
@Configuration
@ComponentScan(
    basePackages = "com.example",
    includeFilters = @ComponentScan.Filter(
        type = FilterType.ANNOTATION,
        classes = MyCustomAnnotation.class
    )
)
public class AppConfig { }
```

#### Exclude Filters

```java
@Configuration
@ComponentScan(
    basePackages = "com.example",
    excludeFilters = @ComponentScan.Filter(
        type = FilterType.ANNOTATION,
        classes = Configuration.class
    )
)
public class AppConfig { }
```

#### Custom Filters

```java
@Configuration
@ComponentScan(
    basePackages = "com.example",
    includeFilters = @ComponentScan.Filter(
        type = FilterType.CUSTOM,
        classes = MyCustomFilter.class
    )
)
public class AppConfig { }

public class MyCustomFilter implements TypeFilter {
    @Override
    public boolean match(MetadataReader metadataReader, 
                        MetadataReaderFactory metadataReaderFactory) {
        // Custom logic to include/exclude classes
        String className = metadataReader.getClassMetadata().getClassName();
        return className.endsWith("Impl");
    }
}
```

#### Regex Pattern Filter

```java
@Configuration
@ComponentScan(
    basePackages = "com.example",
    includeFilters = @ComponentScan.Filter(
        type = FilterType.REGEX,
        pattern = "com\\.example\\.service\\..*ServiceImpl"
    )
)
public class AppConfig { }
```

### Filter Types

| FilterType | Description | Example |
|------------|-------------|---------|
| **ANNOTATION** | Filter by annotation | `@Service`, `@Repository` |
| **ASSIGNABLE_TYPE** | Filter by class/interface | `UserService.class` |
| **ASPECTJ** | AspectJ pattern | `com.example..*Service+` |
| **REGEX** | Regular expression | `.*ServiceImpl` |
| **CUSTOM** | Custom TypeFilter | `MyCustomFilter.class` |

### Bean Naming

#### Default Naming

```java
@Component
public class UserService { }
// Bean name: "userService" (class name with first letter lowercase)

@Component
public class URLService { }
// Bean name: "URLService" (if first two letters are uppercase, keep as-is)
```

#### Custom Naming

```java
@Component("myUserService")
public class UserService { }
// Bean name: "myUserService"

@Service("userSvc")
public class UserServiceImpl implements UserService { }
// Bean name: "userSvc"
```

#### Name Generator

```java
@Configuration
@ComponentScan(
    basePackages = "com.example",
    nameGenerator = MyBeanNameGenerator.class
)
public class AppConfig { }

public class MyBeanNameGenerator implements BeanNameGenerator {
    @Override
    public String generateBeanName(BeanDefinition definition, 
                                   BeanDefinitionRegistry registry) {
        // Custom naming logic
        String className = definition.getBeanClassName();
        return className.toLowerCase();
    }
}
```

### Handling Multiple Beans of Same Type

#### Problem

```java
@Service
public class EmailNotificationService implements NotificationService { }

@Service
public class SmsNotificationService implements NotificationService { }

@Service
public class UserService {
    @Autowired
    private NotificationService notificationService; // Which one?
    // Error: NoUniqueBeanDefinitionException
}
```

#### Solution 1: @Primary

```java
@Service
@Primary // This one will be injected by default
public class EmailNotificationService implements NotificationService { }

@Service
public class SmsNotificationService implements NotificationService { }

@Service
public class UserService {
    @Autowired
    private NotificationService notificationService; // EmailNotificationService injected
}
```

#### Solution 2: @Qualifier

```java
@Service
@Qualifier("email")
public class EmailNotificationService implements NotificationService { }

@Service
@Qualifier("sms")
public class SmsNotificationService implements NotificationService { }

@Service
public class UserService {
    @Autowired
    @Qualifier("email")
    private NotificationService notificationService; // EmailNotificationService injected
}
```

#### Solution 3: Field Name Matching

```java
@Service
public class EmailNotificationService implements NotificationService { }

@Service
public class SmsNotificationService implements NotificationService { }

@Service
public class UserService {
    @Autowired
    private NotificationService emailNotificationService; // Matches bean name
}
```

#### Solution 4: Inject All Beans

```java
@Service
public class UserService {
    @Autowired
    private List<NotificationService> notificationServices; // All implementations
    
    public void notifyAll(String message) {
        notificationServices.forEach(service -> service.notify(message));
    }
}
```

#### Solution 5: Inject Map

```java
@Service
public class UserService {
    @Autowired
    private Map<String, NotificationService> notificationServices;
    // Key: bean name, Value: bean instance
    
    public void notify(String type, String message) {
        NotificationService service = notificationServices.get(type);
        service.notify(message);
    }
}
```

### 🔍 Under the Hood: How Component Scanning Works

```java
// Simplified version of what Spring does

public class ComponentScanner {
    
    public void scan(String basePackage) {
        // 1. Get all classes in package
        Set<Class<?>> classes = findAllClasses(basePackage);
        
        // 2. Filter classes with stereotype annotations
        for (Class<?> clazz : classes) {
            if (clazz.isAnnotationPresent(Component.class) ||
                clazz.isAnnotationPresent(Service.class) ||
                clazz.isAnnotationPresent(Repository.class) ||
                clazz.isAnnotationPresent(Controller.class)) {
                
                // 3. Create BeanDefinition
                BeanDefinition beanDef = new BeanDefinition();
                beanDef.setBeanClass(clazz);
                beanDef.setScope(getScope(clazz));
                beanDef.setLazy(isLazy(clazz));
                
                // 4. Register bean
                String beanName = generateBeanName(clazz);
                beanFactory.registerBeanDefinition(beanName, beanDef);
            }
        }
    }
    
    private Set<Class<?>> findAllClasses(String basePackage) {
        // Use ClassLoader to find all .class files
        // Convert package name to file path
        // Scan directories and JARs
        return classes;
    }
}
```

### Performance Considerations

#### ⚠️ Avoid Scanning Too Many Packages

```java
// BAD - Scans entire classpath (slow)
@ComponentScan("com")

// GOOD - Specific package
@ComponentScan("com.example.myapp")
```

#### ✅ Use Specific Base Packages

```java
@ComponentScan(basePackages = {
    "com.example.myapp.service",
    "com.example.myapp.repository"
})
```

#### ✅ Exclude Unnecessary Packages

```java
@ComponentScan(
    basePackages = "com.example",
    excludeFilters = @ComponentScan.Filter(
        type = FilterType.REGEX,
        pattern = "com\\.example\\.test\\..*"
    )
)
```

### Common Mistakes

#### ❌ Mistake 1: Component Not in Scanned Package

```java
// Application.java in com.example
@SpringBootApplication
public class Application { }

// UserService.java in com.other (NOT scanned)
@Service
public class UserService { }
// Bean NOT created!
```

**Solution:**
```java
@SpringBootApplication
@ComponentScan(basePackages = {"com.example", "com.other"})
public class Application { }
```

#### ❌ Mistake 2: Forgetting Stereotype Annotation

```java
// Missing @Service annotation
public class UserService { }
// Bean NOT created!
```

**Solution:**
```java
@Service
public class UserService { }
```

#### ❌ Mistake 3: Multiple @ComponentScan Annotations

```java
@Configuration
@ComponentScan("com.example.service")
@ComponentScan("com.example.repository") // Only this one takes effect!
public class AppConfig { }
```

**Solution:**
```java
@Configuration
@ComponentScan(basePackages = {
    "com.example.service",
    "com.example.repository"
})
public class AppConfig { }
```

### 🎯 Interview Tip

**Q: "How does component scanning work in Spring?"**

**A:** "Component scanning is Spring's mechanism to automatically discover and register beans without explicit configuration.

**How it works:**
1. Spring reads @ComponentScan annotation (or @SpringBootApplication which includes it)
2. Scans specified packages for classes with stereotype annotations:
   - @Component (generic)
   - @Service (business logic)
   - @Repository (data access)
   - @Controller (web layer)
3. Creates BeanDefinitions for discovered classes
4. Registers beans in ApplicationContext
5. Performs dependency injection

**Example:**
```java
@SpringBootApplication // Scans package of this class and sub-packages
public class Application { }

@Service // Will be discovered
public class UserService { }
```

**Best practices:**
- Keep @SpringBootApplication at root package
- Use specific base packages to improve startup time
- Use @Primary or @Qualifier when multiple beans of same type exist
- Avoid scanning too broad (like 'com' or 'org')

**Common issue:** If a component isn't being picked up, check:
1. Is it in a scanned package?
2. Does it have a stereotype annotation?
3. Is component scanning enabled?"

---

## Module 2 Summary

### Key Takeaways

1. **IoC (Inversion of Control)**: Framework controls object creation and lifecycle
2. **DI (Dependency Injection)**: Dependencies are injected, not created
3. **Constructor Injection**: Recommended approach (immutable, testable)
4. **ApplicationContext**: Preferred container with enterprise features
5. **Bean Lifecycle**: Constructor → DI → Aware → @PostConstruct → Ready → @PreDestroy → Destroy
6. **Singleton Scope**: Default, one instance per container
7. **Annotations**: Modern approach for configuration
8. **Component Scanning**: Automatic bean discovery

### Best Practices Summary

✅ **DO:**
- Use constructor injection
- Use @PostConstruct and @PreDestroy
- Use singleton scope for stateless services
- Use annotations for your components
- Use Java config for third-party beans
- Keep component scanning specific

❌ **DON'T:**
- Use field injection
- Create circular dependencies
- Have mutable state in singleton beans
- Scan too many packages
- Mix configuration styles unnecessarily

### Interview Preparation Checklist

- [ ] Can explain IoC and DI with examples
- [ ] Know differences between injection types
- [ ] Understand ApplicationContext vs BeanFactory
- [ ] Can describe complete bean lifecycle
- [ ] Know all bean scopes and when to use them
- [ ] Understand configuration approaches
- [ ] Can explain component scanning mechanism
- [ ] Know how to handle multiple beans of same type

### Next Steps

You now have a solid understanding of Spring Core. Next, we'll dive deep into Spring internals to understand what happens under the hood.

**Continue to:** [Module 3: Spring Internals](../03-spring-internals/README.md)

---

## Practice Exercises

1. Create a service with constructor injection and lifecycle methods
2. Implement a prototype-scoped shopping cart
3. Configure beans using all three approaches (XML, annotations, Java config)
4. Create a custom component filter
5. Handle multiple implementations of the same interface
6. Implement a custom bean scope
7. Create a BeanPostProcessor for logging

## Additional Resources

- [Spring Framework Core Documentation](https://docs.spring.io/spring-framework/reference/core.html)
- [Spring IoC Container](https://docs.spring.io/spring-framework/reference/core/beans.html)
- [Spring Bean Scopes](https://docs.spring.io/spring-framework/reference/core/beans/factory-scopes.html)
