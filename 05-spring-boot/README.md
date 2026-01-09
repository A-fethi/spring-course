# Module 5: Spring Boot (DEEP DIVE)

## Overview

Spring Boot revolutionized Spring development with auto-configuration and convention over configuration. This module explains how it really works under the hood.

## Table of Contents

1. [Why Spring Boot Was Created](#1-why-spring-boot-was-created)
2. [Auto-Configuration (How It REALLY Works)](#2-auto-configuration-how-it-really-works)
3. [Starters (What They Contain)](#3-starters-what-they-contain)
4. [Embedded Servers](#4-embedded-servers)
5. [Application Properties vs YAML](#5-application-properties-vs-yaml)
6. [Profiles](#6-profiles)
7. [Externalized Configuration](#7-externalized-configuration)

---

## 1. Why Spring Boot Was Created

### Problems with Traditional Spring

```java
// Traditional Spring - LOTS of configuration

// 1. web.xml
<web-app>
    <servlet>
        <servlet-name>dispatcher</servlet-name>
        <servlet-class>org.springframework.web.servlet.DispatcherServlet</servlet-class>
    </servlet>
    <servlet-mapping>
        <servlet-name>dispatcher</servlet-name>
        <url-pattern>/</url-pattern>
    </servlet-mapping>
</web-app>

// 2. applicationContext.xml
<beans>
    <context:component-scan base-package="com.example"/>
    <mvc:annotation-driven/>
    
    <bean id="dataSource" class="org.apache.commons.dbcp.BasicDataSource">
        <property name="driverClassName" value="com.mysql.jdbc.Driver"/>
        <property name="url" value="jdbc:mysql://localhost:3306/mydb"/>
        <property name="username" value="root"/>
        <property name="password" value="password"/>
    </bean>
    
    <bean id="entityManagerFactory" class="org.springframework.orm.jpa.LocalContainerEntityManagerFactoryBean">
        <property name="dataSource" ref="dataSource"/>
        <property name="packagesToScan" value="com.example.model"/>
        <property name="jpaVendorAdapter">
            <bean class="org.springframework.orm.jpa.vendor.HibernateJpaVendorAdapter"/>
        </property>
    </bean>
    
    <bean id="transactionManager" class="org.springframework.orm.jpa.JpaTransactionManager">
        <property name="entityManagerFactory" ref="entityManagerFactory"/>
    </bean>
    
    <tx:annotation-driven/>
</beans>

// 3. pom.xml - Individual dependencies
<dependencies>
    <dependency>
        <groupId>org.springframework</groupId>
        <artifactId>spring-core</artifactId>
        <version>5.3.10</version>
    </dependency>
    <dependency>
        <groupId>org.springframework</groupId>
        <artifactId>spring-web</artifactId>
        <version>5.3.10</version>
    </dependency>
    <dependency>
        <groupId>org.springframework</groupId>
        <artifactId>spring-webmvc</artifactId>
        <version>5.3.10</version>
    </dependency>
    <!-- 20+ more dependencies... -->
</dependencies>

// 4. Deploy to external Tomcat
```

### Spring Boot Solution

```java
// Spring Boot - Minimal configuration

// 1. Main class
@SpringBootApplication
public class Application {
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}

// 2. application.properties
spring.datasource.url=jdbc:mysql://localhost:3306/mydb
spring.datasource.username=root
spring.datasource.password=password
spring.jpa.hibernate.ddl-auto=update

// 3. pom.xml - Starter dependencies
<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-data-jpa</artifactId>
    </dependency>
    <dependency>
        <groupId>mysql</groupId>
        <artifactId>mysql-connector-java</artifactId>
    </dependency>
</dependencies>

// 4. Run with: java -jar app.jar
// Embedded Tomcat included!
```

### Spring Boot Goals

1. **Rapid Development**: Get started in minutes
2. **Convention Over Configuration**: Sensible defaults
3. **Standalone**: Embedded server, no deployment needed
4. **Production-Ready**: Metrics, health checks, externalized config
5. **No Code Generation**: Pure Java configuration
6. **No XML**: Annotation-based

---

## 2. Auto-Configuration (How It REALLY Works)

### @SpringBootApplication Breakdown

```java
@SpringBootApplication
public class Application { }

// Equivalent to:
@Configuration          // Marks as configuration class
@EnableAutoConfiguration // Enables auto-configuration
@ComponentScan          // Scans for components
public class Application { }
```

### Auto-Configuration Process

```
1. @EnableAutoConfiguration triggers
   ↓
2. Loads META-INF/spring.factories
   ↓
3. Finds all auto-configuration classes
   ↓
4. Evaluates @Conditional annotations
   ↓
5. Creates beans if conditions met
   ↓
6. Beans available in ApplicationContext
```

### Example: DataSource Auto-Configuration

```java
// Spring Boot's DataSourceAutoConfiguration (simplified)
@Configuration
@ConditionalOnClass({DataSource.class, EmbeddedDatabaseType.class})
@EnableConfigurationProperties(DataSourceProperties.class)
public class DataSourceAutoConfiguration {
    
    @Bean
    @ConditionalOnMissingBean
    public DataSource dataSource(DataSourceProperties properties) {
        // Create DataSource based on properties
        return DataSourceBuilder
            .create()
            .url(properties.getUrl())
            .username(properties.getUsername())
            .password(properties.getPassword())
            .build();
    }
}

// Conditions:
// 1. @ConditionalOnClass: Only if DataSource class is on classpath
// 2. @ConditionalOnMissingBean: Only if user hasn't defined their own DataSource
```

### Common @Conditional Annotations

```java
// 1. Class-based
@ConditionalOnClass(DataSource.class)
// Activates if DataSource class is on classpath

@ConditionalOnMissingClass("com.example.SomeClass")
// Activates if class is NOT on classpath

// 2. Bean-based
@ConditionalOnBean(DataSource.class)
// Activates if DataSource bean exists

@ConditionalOnMissingBean(DataSource.class)
// Activates if DataSource bean doesn't exist

// 3. Property-based
@ConditionalOnProperty(name = "feature.enabled", havingValue = "true")
// Activates if property matches value

// 4. Resource-based
@ConditionalOnResource(resources = "classpath:config.properties")
// Activates if resource exists

// 5. Web application
@ConditionalOnWebApplication
// Activates only in web applications

// 6. Expression-based
@ConditionalOnExpression("${feature.enabled:false} and ${env} == 'prod'")
// Activates if SpEL expression is true
```

### 🔍 Under the Hood: spring.factories

```properties
# META-INF/spring.factories (in spring-boot-autoconfigure.jar)

org.springframework.boot.autoconfigure.EnableAutoConfiguration=\
org.springframework.boot.autoconfigure.admin.SpringApplicationAdminJmxAutoConfiguration,\
org.springframework.boot.autoconfigure.aop.AopAutoConfiguration,\
org.springframework.boot.autoconfigure.cache.CacheAutoConfiguration,\
org.springframework.boot.autoconfigure.data.jpa.JpaRepositoriesAutoConfiguration,\
org.springframework.boot.autoconfigure.jdbc.DataSourceAutoConfiguration,\
org.springframework.boot.autoconfigure.orm.jpa.HibernateJpaAutoConfiguration,\
org.springframework.boot.autoconfigure.transaction.TransactionAutoConfiguration,\
org.springframework.boot.autoconfigure.web.servlet.DispatcherServletAutoConfiguration,\
org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration
# ... 100+ more auto-configuration classes
```

### Auto-Configuration Report

```bash
# Run with debug mode
java -jar app.jar --debug

# Or in application.properties
debug=true
```

**Output:**
```
============================
CONDITIONS EVALUATION REPORT
============================

Positive matches:
-----------------
DataSourceAutoConfiguration matched:
  - @ConditionalOnClass found required classes 'DataSource', 'EmbeddedDatabaseType'
  
JpaRepositoriesAutoConfiguration matched:
  - @ConditionalOnClass found required class 'JpaRepository'
  - @ConditionalOnProperty matched

Negative matches:
-----------------
MongoAutoConfiguration:
  Did not match:
    - @ConditionalOnClass did not find required class 'MongoClient'
    
RabbitAutoConfiguration:
  Did not match:
    - @ConditionalOnClass did not find required class 'RabbitTemplate'
```

### Custom Auto-Configuration

```java
// 1. Create auto-configuration class
@Configuration
@ConditionalOnClass(MyService.class)
@EnableConfigurationProperties(MyServiceProperties.class)
public class MyServiceAutoConfiguration {
    
    @Bean
    @ConditionalOnMissingBean
    public MyService myService(MyServiceProperties properties) {
        return new MyService(properties.getApiKey());
    }
}

// 2. Create properties class
@ConfigurationProperties(prefix = "myservice")
public class MyServiceProperties {
    private String apiKey;
    
    // Getters and setters
}

// 3. Create META-INF/spring.factories
org.springframework.boot.autoconfigure.EnableAutoConfiguration=\
com.example.autoconfigure.MyServiceAutoConfiguration

// 4. Usage in application.properties
myservice.api-key=your-api-key-here
```

---

## 3. Starters (What They Contain)

### What is a Starter?

A **starter** is a dependency descriptor that brings in all required dependencies for a specific feature.

### Popular Starters

```xml
<!-- Web applications -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>
<!-- Includes: spring-web, spring-webmvc, tomcat, jackson, validation -->

<!-- Data JPA -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>
<!-- Includes: spring-data-jpa, hibernate, jdbc -->

<!-- Security -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>
<!-- Includes: spring-security-core, spring-security-config, spring-security-web -->

<!-- Testing -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-test</artifactId>
    <scope>test</scope>
</dependency>
<!-- Includes: junit, mockito, spring-test, assertj, hamcrest -->
```

### Starter Dependency Tree

```
spring-boot-starter-web
├── spring-boot-starter
│   ├── spring-boot
│   ├── spring-boot-autoconfigure
│   └── spring-boot-starter-logging
├── spring-boot-starter-json
│   └── jackson-databind
├── spring-boot-starter-tomcat
│   └── tomcat-embed-core
├── spring-web
└── spring-webmvc
```

### Creating Custom Starter

```xml
<!-- my-service-spring-boot-starter -->
<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter</artifactId>
    </dependency>
    <dependency>
        <groupId>com.example</groupId>
        <artifactId>my-service-autoconfigure</artifactId>
    </dependency>
    <dependency>
        <groupId>com.example</groupId>
        <artifactId>my-service-core</artifactId>
    </dependency>
</dependencies>
```

---

## 4. Embedded Servers

### Supported Servers

```xml
<!-- Tomcat (default) -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>

<!-- Jetty -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
    <exclusions>
        <exclusion>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-tomcat</artifactId>
        </exclusion>
    </exclusions>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-jetty</artifactId>
</dependency>

<!-- Undertow -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
    <exclusions>
        <exclusion>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-tomcat</artifactId>
        </exclusion>
    </exclusions>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-undertow</artifactId>
</dependency>
```

### Server Configuration

```properties
# application.properties

# Port
server.port=8080

# Context path
server.servlet.context-path=/api

# Session timeout
server.servlet.session.timeout=30m

# Tomcat-specific
server.tomcat.max-threads=200
server.tomcat.max-connections=10000

# SSL
server.ssl.enabled=true
server.ssl.key-store=classpath:keystore.p12
server.ssl.key-store-password=password
server.ssl.key-store-type=PKCS12
```

### Programmatic Configuration

```java
@Configuration
public class ServerConfig {
    
    @Bean
    public WebServerFactoryCustomizer<TomcatServletWebServerFactory> customizer() {
        return factory -> {
            factory.setPort(8080);
            factory.setContextPath("/api");
            factory.addConnectorCustomizers(connector -> {
                connector.setMaxPostSize(10485760); // 10MB
            });
        };
    }
}
```

---

## 5. Application Properties vs YAML

### Properties Format

```properties
# application.properties

# Server
server.port=8080
server.servlet.context-path=/api

# Database
spring.datasource.url=jdbc:mysql://localhost:3306/mydb
spring.datasource.username=root
spring.datasource.password=password

# JPA
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true

# Logging
logging.level.root=INFO
logging.level.com.example=DEBUG
logging.file.name=app.log
```

### YAML Format

```yaml
# application.yml

server:
  port: 8080
  servlet:
    context-path: /api

spring:
  datasource:
    url: jdbc:mysql://localhost:3306/mydb
    username: root
    password: password
  
  jpa:
    hibernate:
      ddl-auto: update
    show-sql: true
    properties:
      hibernate:
        format_sql: true

logging:
  level:
    root: INFO
    com.example: DEBUG
  file:
    name: app.log
```

### @ConfigurationProperties

```java
@ConfigurationProperties(prefix = "app")
@Component
public class AppProperties {
    
    private String name;
    private String version;
    private Security security = new Security();
    
    public static class Security {
        private String secretKey;
        private int tokenExpiration;
        
        // Getters and setters
    }
    
    // Getters and setters
}
```

```yaml
# application.yml
app:
  name: My Application
  version: 1.0.0
  security:
    secret-key: my-secret-key
    token-expiration: 3600
```

---

## 6. Profiles

### Profile-Specific Configuration

```
application.properties          # Default
application-dev.properties      # Development
application-test.properties     # Testing
application-prod.properties     # Production
```

```properties
# application.properties
spring.profiles.active=dev

# application-dev.properties
spring.datasource.url=jdbc:mysql://localhost:3306/mydb_dev
logging.level.root=DEBUG

# application-prod.properties
spring.datasource.url=jdbc:mysql://prod-server:3306/mydb
logging.level.root=WARN
```

### Profile-Specific Beans

```java
@Configuration
@Profile("dev")
public class DevConfig {
    @Bean
    public DataSource dataSource() {
        // H2 in-memory database for development
        return new EmbeddedDatabaseBuilder()
            .setType(EmbeddedDatabaseType.H2)
            .build();
    }
}

@Configuration
@Profile("prod")
public class ProdConfig {
    @Bean
    public DataSource dataSource() {
        // Production database
        HikariDataSource dataSource = new HikariDataSource();
        dataSource.setJdbcUrl("jdbc:mysql://prod-server:3306/mydb");
        return dataSource;
    }
}
```

### Activating Profiles

```bash
# Command line
java -jar app.jar --spring.profiles.active=prod

# Environment variable
export SPRING_PROFILES_ACTIVE=prod

# application.properties
spring.profiles.active=dev

# Programmatically
SpringApplication app = new SpringApplication(Application.class);
app.setAdditionalProfiles("dev");
app.run(args);
```

---

## 7. Externalized Configuration

### Configuration Priority (Highest to Lowest)

```
1. Command line arguments
2. SPRING_APPLICATION_JSON
3. ServletConfig init parameters
4. ServletContext init parameters
5. JNDI attributes
6. Java System properties
7. OS environment variables
8. Profile-specific properties (application-{profile}.properties)
9. Application properties (application.properties)
10. @PropertySource annotations
11. Default properties
```

### Example

```properties
# application.properties
server.port=8080

# application-prod.properties
server.port=9090

# Command line
java -jar app.jar --server.port=7070

# Result: Port 7070 (command line wins)
```

### Environment Variables

```bash
# Set environment variable
export SPRING_DATASOURCE_URL=jdbc:mysql://localhost:3306/mydb
export SPRING_DATASOURCE_USERNAME=root

# Spring Boot converts:
# SPRING_DATASOURCE_URL → spring.datasource.url
```

---

## Module 5 Summary

### Key Takeaways

1. **Auto-Configuration**: Uses @Conditional annotations to configure beans automatically
2. **Starters**: Dependency descriptors that bring in all required libraries
3. **Embedded Servers**: Tomcat/Jetty/Undertow embedded, no external deployment
4. **Properties**: Externalized configuration with profiles
5. **Convention Over Configuration**: Sensible defaults, minimal setup

### 🎯 Interview Tip

**Q: "How does Spring Boot auto-configuration work?"**

**A:** "Spring Boot auto-configuration uses @EnableAutoConfiguration which:

1. **Loads** auto-configuration classes from META-INF/spring.factories
2. **Evaluates** @Conditional annotations on each class
3. **Creates** beans only if conditions are met

**Example:**
```java
@Configuration
@ConditionalOnClass(DataSource.class) // Only if DataSource on classpath
@ConditionalOnMissingBean(DataSource.class) // Only if user hasn't defined one
public class DataSourceAutoConfiguration {
    @Bean
    public DataSource dataSource() {
        // Auto-configure DataSource
    }
}
```

**Key points:**
- Reads spring-boot-starter dependencies
- Configures beans based on classpath
- Respects user configuration (@ConditionalOnMissingBean)
- Can be disabled: `@SpringBootApplication(exclude = DataSourceAutoConfiguration.class)`

**Starters** bundle related dependencies (e.g., spring-boot-starter-web includes Spring MVC, Tomcat, Jackson).

**Embedded servers** eliminate need for external Tomcat—just run `java -jar app.jar`."

**Continue to:** [Module 6: Data Access](../06-data-access/README.md)
