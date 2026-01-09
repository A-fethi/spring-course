# 📚 Spring Framework & Spring Boot - Course Index

## 🎯 Quick Navigation

### 📖 Start Here
- [**Main Course README**](./README.md) - Course overview and structure
- [**Course Summary**](./COURSE_SUMMARY.md) - Complete summary and quick reference

---

## 📚 Course Modules

### Module 1️⃣: Foundations
📁 **Location:** `01-foundations/README.md`

**Topics:**
- What problem Spring solves
- History and evolution of Spring
- Spring vs Java EE
- Spring vs Spring Framework vs Spring Boot
- Monolithic vs Modular design

**Duration:** ~2 hours  
**Difficulty:** ⭐ Beginner

[👉 Start Module 1](./01-foundations/README.md)

---

### Module 2️⃣: Core Spring Framework
📁 **Location:** `02-core-spring/`
- Part 1: `README.md` (IoC, DI, Injection Types)
- Part 2: `README-part2.md` (ApplicationContext, Lifecycle, Scopes)
- Part 3: `README-part3.md` (Annotations, Component Scanning)

**Topics:**
- Inversion of Control (IoC)
- Dependency Injection (DI)
- Constructor vs Setter vs Field Injection
- ApplicationContext vs BeanFactory
- Bean Lifecycle (17 steps)
- Bean Scopes (Singleton, Prototype, Request, Session)
- Annotations vs XML Configuration
- Component Scanning

**Duration:** ~6 hours  
**Difficulty:** ⭐⭐ Beginner-Intermediate

[👉 Start Module 2 - Part 1](./02-core-spring/README.md)  
[👉 Continue to Part 2](./02-core-spring/README-part2.md)  
[👉 Continue to Part 3](./02-core-spring/README-part3.md)

---

### Module 3️⃣: Spring Internals
📁 **Location:** `03-spring-internals/`
- Part 1: `README.md` (Startup, Scanning, Annotations)
- Part 2: `README-part2.md` (Proxying, AOP, Memory)

**Topics:**
- How Spring starts internally
- Classpath scanning with ASM
- How annotations are processed
- Proxying (JDK Dynamic Proxy vs CGLIB)
- AOP internals
- Memory and object management

**Duration:** ~4 hours  
**Difficulty:** ⭐⭐⭐ Advanced

[👉 Start Module 3 - Part 1](./03-spring-internals/README.md)  
[👉 Continue to Part 2](./03-spring-internals/README-part2.md)

---

### Module 4️⃣: Spring MVC
📁 **Location:** `04-spring-mvc/README.md`

**Topics:**
- MVC architecture explained
- DispatcherServlet flow (request → response)
- Controllers, Services, Repositories
- Model, View, ViewResolver
- REST vs MVC
- Validation and Binding

**Duration:** ~3 hours  
**Difficulty:** ⭐⭐ Intermediate

[👉 Start Module 4](./04-spring-mvc/README.md)

---

### Module 5️⃣: Spring Boot Deep Dive
📁 **Location:** `05-spring-boot/README.md`

**Topics:**
- Why Spring Boot was created
- Auto-configuration (how it REALLY works)
- Starters (what they contain)
- Embedded servers (Tomcat, Jetty, Undertow)
- Application properties vs YAML
- Profiles (dev, test, prod)
- Externalized configuration

**Duration:** ~4 hours  
**Difficulty:** ⭐⭐ Intermediate

[👉 Start Module 5](./05-spring-boot/README.md)

---

### Module 6️⃣: Data Access
📁 **Location:** `06-data-access/README.md`

**Topics:**
- JDBC vs JPA vs Hibernate
- Spring Data JPA
- Repositories explained
- Entity lifecycle
- Transactions (@Transactional)

**Duration:** ~3 hours  
**Difficulty:** ⭐⭐ Intermediate

[👉 Start Module 6](./06-data-access/README.md)

---

### Module 7️⃣: Security
📁 **Location:** `07-security/README.md`

**Topics:**
- Spring Security fundamentals
- Authentication vs Authorization
- Filter chain
- JWT authentication
- Role-based access control

**Duration:** ~3 hours  
**Difficulty:** ⭐⭐⭐ Intermediate-Advanced

[👉 Start Module 7](./07-security/README.md)

---

### Module 8️⃣: Advanced Concepts
📁 **Location:** `08-advanced-concepts/README.md`

**Topics:**
- AOP use cases
- Event handling
- Scheduling
- Caching
- Exception handling (global)

**Duration:** ~2 hours  
**Difficulty:** ⭐⭐⭐ Advanced

[👉 Start Module 8](./08-advanced-concepts/README.md)

---

### Module 9️⃣: Testing
📁 **Location:** `09-testing/README.md`

**Topics:**
- Unit testing vs Integration testing
- @SpringBootTest
- MockMvc
- Test slices (@WebMvcTest, @DataJpaTest)

**Duration:** ~3 hours  
**Difficulty:** ⭐⭐ Intermediate

[👉 Start Module 9](./09-testing/README.md)

---

### Module 🔟: Production & Architecture
📁 **Location:** `10-production-architecture/README.md`

**Topics:**
- Layered architecture
- Clean architecture with Spring
- REST API best practices
- Error handling strategy
- Logging
- Performance considerations
- Scaling Spring Boot applications

**Duration:** ~4 hours  
**Difficulty:** ⭐⭐⭐ Advanced

[👉 Start Module 10](./10-production-architecture/README.md)

---

## 🎓 Learning Paths

### Path 1: Beginner to Intermediate (20 hours)
1. Module 1: Foundations
2. Module 2: Core Spring Framework
3. Module 4: Spring MVC
4. Module 5: Spring Boot
5. Module 6: Data Access
6. Module 9: Testing

**Goal:** Build basic Spring Boot applications

---

### Path 2: Interview Preparation (15 hours)
1. Module 2: Core Spring Framework (focus on IoC, DI)
2. Module 3: Spring Internals (understand how it works)
3. Module 5: Spring Boot (auto-configuration)
4. Module 6: Data Access (@Transactional)
5. Module 10: Production & Architecture

**Goal:** Confidently explain Spring in interviews

---

### Path 3: Production Expert (30 hours)
**Complete all modules in order**

**Goal:** Build production-ready, scalable applications

---

## 📊 Progress Tracker

Track your progress through the course:

- [ ] Module 1: Foundations
- [ ] Module 2: Core Spring Framework
  - [ ] Part 1: IoC, DI, Injection Types
  - [ ] Part 2: ApplicationContext, Lifecycle, Scopes
  - [ ] Part 3: Annotations, Component Scanning
- [ ] Module 3: Spring Internals
  - [ ] Part 1: Startup, Scanning, Annotations
  - [ ] Part 2: Proxying, AOP, Memory
- [ ] Module 4: Spring MVC
- [ ] Module 5: Spring Boot
- [ ] Module 6: Data Access
- [ ] Module 7: Security
- [ ] Module 8: Advanced Concepts
- [ ] Module 9: Testing
- [ ] Module 10: Production & Architecture

**Completion:** ___/10 modules

---

## 🎯 Key Concepts by Module

### Must-Know Concepts

**Module 2 (Core Spring):**
- ✅ IoC and DI
- ✅ Constructor injection (recommended)
- ✅ Bean lifecycle
- ✅ Singleton vs Prototype

**Module 3 (Internals):**
- ✅ ApplicationContext refresh cycle
- ✅ JDK Proxy vs CGLIB
- ✅ How AOP works

**Module 5 (Spring Boot):**
- ✅ Auto-configuration with @Conditional
- ✅ Starters
- ✅ Embedded servers

**Module 6 (Data Access):**
- ✅ @Transactional
- ✅ Entity lifecycle
- ✅ Spring Data JPA

**Module 10 (Production):**
- ✅ Layered architecture
- ✅ REST API best practices
- ✅ Error handling
- ✅ Performance optimization

---

## 🔍 Quick Search

### By Topic

**IoC & DI:**
- [Module 2 - Part 1](./02-core-spring/README.md)

**Bean Lifecycle:**
- [Module 2 - Part 2](./02-core-spring/README-part2.md)

**Auto-Configuration:**
- [Module 5](./05-spring-boot/README.md)

**Transactions:**
- [Module 6](./06-data-access/README.md)

**Security:**
- [Module 7](./07-security/README.md)

**Testing:**
- [Module 9](./09-testing/README.md)

**Architecture:**
- [Module 10](./10-production-architecture/README.md)

---

## 📝 Practice Exercises

### Beginner Level
1. Create a simple REST API with CRUD operations
2. Implement dependency injection with constructor injection
3. Configure different profiles (dev, prod)
4. Write unit tests for a service class

### Intermediate Level
1. Build a blog application with authentication
2. Implement caching for expensive operations
3. Create custom auto-configuration
4. Write integration tests with MockMvc

### Advanced Level
1. Design a microservices architecture
2. Implement custom AOP aspects
3. Optimize database queries (N+1 problem)
4. Build a production-ready application with monitoring

---

## 🎓 Certification Readiness

After completing this course, you'll be ready for:

- ✅ **VMware Spring Professional Certification**
- ✅ **Spring Boot Certification**
- ✅ **Technical Interviews** (Junior to Senior level)
- ✅ **Architecture Reviews**
- ✅ **Code Audits**

---

## 📞 Getting Help

### Stuck on a Concept?
1. Re-read the relevant section
2. Check the code examples
3. Review the interview tips
4. Build a small project to practice

### Additional Resources
- [Spring Documentation](https://spring.io/docs)
- [Spring Guides](https://spring.io/guides)
- [Baeldung](https://www.baeldung.com/spring-tutorial)
- [Stack Overflow](https://stackoverflow.com/questions/tagged/spring)

---

## 🚀 Start Your Journey

**Ready to begin?**

👉 [Start with Module 1: Foundations](./01-foundations/README.md)

or

👉 [Read the Course Summary](./COURSE_SUMMARY.md)

---

**Total Course Duration:** ~30 hours  
**Modules:** 10  
**Topics Covered:** 50+  
**Code Examples:** 200+  
**Interview Questions:** 100+

**Good luck on your Spring mastery journey!** 🎓
