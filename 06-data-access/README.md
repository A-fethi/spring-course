# Module 6: Data Access

## Overview

This module covers data access in Spring, from JDBC to JPA, Spring Data, and transaction management.

## Table of Contents

1. [JDBC vs JPA vs Hibernate](#1-jdbc-vs-jpa-vs-hibernate)
2. [Spring Data JPA](#2-spring-data-jpa)
3. [Repositories Explained](#3-repositories-explained)
4. [Entity Lifecycle](#4-entity-lifecycle)
5. [Transactions (@Transactional)](#5-transactions-transactional)

---

## 1. JDBC vs JPA vs Hibernate

### JDBC (Java Database Connectivity)

```java
// Raw JDBC - Lots of boilerplate
public class UserDao {
    public User findById(Long id) {
        Connection conn = null;
        PreparedStatement stmt = null;
        ResultSet rs = null;
        
        try {
            conn = dataSource.getConnection();
            stmt = conn.prepareStatement("SELECT * FROM users WHERE id = ?");
            stmt.setLong(1, id);
            rs = stmt.executeQuery();
            
            if (rs.next()) {
                User user = new User();
                user.setId(rs.getLong("id"));
                user.setName(rs.getString("name"));
                user.setEmail(rs.getString("email"));
                return user;
            }
        } catch (SQLException e) {
            throw new RuntimeException(e);
        } finally {
            // Close resources
            if (rs != null) try { rs.close(); } catch (SQLException e) {}
            if (stmt != null) try { stmt.close(); } catch (SQLException e) {}
            if (conn != null) try { conn.close(); } catch (SQLException e) {}
        }
        return null;
    }
}
```

### Spring JdbcTemplate

```java
// Spring JdbcTemplate - Less boilerplate
@Repository
public class UserDao {
    
    @Autowired
    private JdbcTemplate jdbcTemplate;
    
    public User findById(Long id) {
        String sql = "SELECT * FROM users WHERE id = ?";
        
        return jdbcTemplate.queryForObject(sql, new Object[]{id}, 
            (rs, rowNum) -> {
                User user = new User();
                user.setId(rs.getLong("id"));
                user.setName(rs.getString("name"));
                user.setEmail(rs.getString("email"));
                return user;
            }
        );
    }
    
    public void save(User user) {
        String sql = "INSERT INTO users (name, email) VALUES (?, ?)";
        jdbcTemplate.update(sql, user.getName(), user.getEmail());
    }
}
```

### JPA (Java Persistence API)

```java
// JPA Entity
@Entity
@Table(name = "users")
public class User {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    @Column(nullable = false)
    private String name;
    
    @Column(unique = true)
    private String email;
    
    // Getters and setters
}

// JPA Repository
@Repository
public class UserRepository {
    
    @PersistenceContext
    private EntityManager entityManager;
    
    public User findById(Long id) {
        return entityManager.find(User.class, id);
    }
    
    public void save(User user) {
        entityManager.persist(user);
    }
    
    public List<User> findAll() {
        return entityManager.createQuery("SELECT u FROM User u", User.class)
            .getResultList();
    }
}
```

### Hibernate (JPA Implementation)

Hibernate is the most popular JPA implementation. Spring Boot auto-configures it when you use spring-boot-starter-data-jpa.

### Comparison

| Feature | JDBC | JdbcTemplate | JPA/Hibernate |
|---------|------|--------------|---------------|
| **Boilerplate** | High | Medium | Low |
| **SQL** | Manual | Manual | Auto-generated |
| **Mapping** | Manual | Manual | Automatic |
| **Caching** | No | No | Yes (L1, L2) |
| **Lazy Loading** | No | No | Yes |
| **Relationships** | Manual | Manual | Automatic |
| **Performance** | Fast | Fast | Good (with tuning) |
| **Learning Curve** | Low | Low | High |

---

## 2. Spring Data JPA

### What is Spring Data JPA?

Spring Data JPA provides repository abstraction on top of JPA, eliminating boilerplate code.

### Basic Repository

```java
// Just define interface - Spring implements it!
public interface UserRepository extends JpaRepository<User, Long> {
    // No implementation needed!
}

// Usage
@Service
public class UserService {
    @Autowired
    private UserRepository userRepository;
    
    public List<User> getAllUsers() {
        return userRepository.findAll();
    }
    
    public User getUser(Long id) {
        return userRepository.findById(id)
            .orElseThrow(() -> new UserNotFoundException(id));
    }
    
    public User saveUser(User user) {
        return userRepository.save(user);
    }
    
    public void deleteUser(Long id) {
        userRepository.deleteById(id);
    }
}
```

### Query Methods

```java
public interface UserRepository extends JpaRepository<User, Long> {
    
    // Spring generates query from method name
    User findByEmail(String email);
    
    List<User> findByNameContaining(String name);
    
    List<User> findByAgeGreaterThan(int age);
    
    List<User> findByNameAndEmail(String name, String email);
    
    List<User> findByNameOrEmail(String name, String email);
    
    List<User> findByOrderByNameAsc();
    
    long countByActive(boolean active);
    
    boolean existsByEmail(String email);
    
    void deleteByEmail(String email);
}
```

### @Query Annotation

```java
public interface UserRepository extends JpaRepository<User, Long> {
    
    // JPQL query
    @Query("SELECT u FROM User u WHERE u.email = ?1")
    User findByEmailJPQL(String email);
    
    // Named parameters
    @Query("SELECT u FROM User u WHERE u.name = :name AND u.age > :age")
    List<User> findByNameAndAge(@Param("name") String name, @Param("age") int age);
    
    // Native SQL query
    @Query(value = "SELECT * FROM users WHERE email = ?1", nativeQuery = true)
    User findByEmailNative(String email);
    
    // Modifying query
    @Modifying
    @Query("UPDATE User u SET u.active = false WHERE u.lastLogin < :date")
    int deactivateInactiveUsers(@Param("date") LocalDateTime date);
}
```

---

## 3. Repositories Explained

### Repository Hierarchy

```
Repository<T, ID>
    ↓
CrudRepository<T, ID>
    ↓
PagingAndSortingRepository<T, ID>
    ↓
JpaRepository<T, ID>
```

### CrudRepository

```java
public interface CrudRepository<T, ID> extends Repository<T, ID> {
    <S extends T> S save(S entity);
    <S extends T> Iterable<S> saveAll(Iterable<S> entities);
    Optional<T> findById(ID id);
    boolean existsById(ID id);
    Iterable<T> findAll();
    Iterable<T> findAllById(Iterable<ID> ids);
    long count();
    void deleteById(ID id);
    void delete(T entity);
    void deleteAll(Iterable<? extends T> entities);
    void deleteAll();
}
```

### PagingAndSortingRepository

```java
public interface PagingAndSortingRepository<T, ID> extends CrudRepository<T, ID> {
    Iterable<T> findAll(Sort sort);
    Page<T> findAll(Pageable pageable);
}

// Usage
@Service
public class UserService {
    @Autowired
    private UserRepository userRepository;
    
    public Page<User> getUsers(int page, int size) {
        Pageable pageable = PageRequest.of(page, size, Sort.by("name").ascending());
        return userRepository.findAll(pageable);
    }
}
```

### JpaRepository

```java
public interface JpaRepository<T, ID> extends PagingAndSortingRepository<T, ID> {
    List<T> findAll();
    List<T> findAll(Sort sort);
    List<T> findAllById(Iterable<ID> ids);
    <S extends T> List<S> saveAll(Iterable<S> entities);
    void flush();
    <S extends T> S saveAndFlush(S entity);
    void deleteInBatch(Iterable<T> entities);
    void deleteAllInBatch();
    T getOne(ID id);
}
```

---

## 4. Entity Lifecycle

### JPA Entity States

```
┌─────────────────────────────────────────┐
│         Entity Lifecycle                │
├─────────────────────────────────────────┤
│                                         │
│  New (Transient)                        │
│  - Just created with 'new'              │
│  - Not associated with EntityManager    │
│  - No database representation           │
│         │                               │
│         │ persist()                     │
│         ▼                               │
│  Managed (Persistent)                   │
│  - Associated with EntityManager        │
│  - Changes tracked                      │
│  - Synchronized with database           │
│         │                               │
│         │ detach() / clear() / close()  │
│         ▼                               │
│  Detached                               │
│  - Was managed, now detached            │
│  - Changes not tracked                  │
│  - Can be reattached with merge()       │
│         │                               │
│         │ remove()                      │
│         ▼                               │
│  Removed                                │
│  - Scheduled for deletion               │
│  - Deleted on flush/commit              │
│                                         │
└─────────────────────────────────────────┘
```

### Example

```java
@Service
public class UserService {
    
    @PersistenceContext
    private EntityManager entityManager;
    
    @Transactional
    public void demonstrateLifecycle() {
        // 1. New (Transient)
        User user = new User();
        user.setName("John");
        user.setEmail("john@example.com");
        // Not tracked by EntityManager
        
        // 2. Managed (Persistent)
        entityManager.persist(user);
        // Now tracked - changes will be saved
        
        user.setName("John Doe"); // Change tracked
        // No need to call save() - auto-saved on flush
        
        // 3. Detached
        entityManager.detach(user);
        // No longer tracked
        
        user.setName("Jane"); // Change NOT tracked
        
        // 4. Reattach
        user = entityManager.merge(user);
        // Managed again - changes tracked
        
        // 5. Removed
        entityManager.remove(user);
        // Scheduled for deletion
        
        entityManager.flush(); // Execute DELETE
    }
}
```

---

## 5. Transactions (@Transactional)

### What is a Transaction?

A transaction is a unit of work that either completely succeeds or completely fails (ACID properties).

### @Transactional Basics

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
        
        // If payment fails (exception thrown):
        // - Order is rolled back (not saved)
        // - Database returns to state before method call
        
        // If both succeed:
        // - Transaction commits
        // - Changes persisted to database
    }
}
```

### Transaction Propagation

```java
@Service
public class UserService {
    
    // REQUIRED (default): Use existing transaction or create new
    @Transactional(propagation = Propagation.REQUIRED)
    public void method1() { }
    
    // REQUIRES_NEW: Always create new transaction, suspend existing
    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void method2() { }
    
    // MANDATORY: Must have existing transaction, else throw exception
    @Transactional(propagation = Propagation.MANDATORY)
    public void method3() { }
    
    // SUPPORTS: Use transaction if exists, else execute non-transactionally
    @Transactional(propagation = Propagation.SUPPORTS)
    public void method4() { }
    
    // NOT_SUPPORTED: Execute non-transactionally, suspend existing transaction
    @Transactional(propagation = Propagation.NOT_SUPPORTED)
    public void method5() { }
    
    // NEVER: Execute non-transactionally, throw exception if transaction exists
    @Transactional(propagation = Propagation.NEVER)
    public void method6() { }
    
    // NESTED: Execute within nested transaction if exists, else like REQUIRED
    @Transactional(propagation = Propagation.NESTED)
    public void method7() { }
}
```

### Transaction Isolation

```java
@Service
public class UserService {
    
    // READ_UNCOMMITTED: Lowest isolation, dirty reads possible
    @Transactional(isolation = Isolation.READ_UNCOMMITTED)
    public void method1() { }
    
    // READ_COMMITTED: Prevents dirty reads
    @Transactional(isolation = Isolation.READ_COMMITTED)
    public void method2() { }
    
    // REPEATABLE_READ: Prevents dirty and non-repeatable reads
    @Transactional(isolation = Isolation.REPEATABLE_READ)
    public void method3() { }
    
    // SERIALIZABLE: Highest isolation, prevents all anomalies
    @Transactional(isolation = Isolation.SERIALIZABLE)
    public void method4() { }
}
```

### Rollback Rules

```java
@Service
public class UserService {
    
    // Rollback on all exceptions (default: only RuntimeException)
    @Transactional(rollbackFor = Exception.class)
    public void method1() throws Exception { }
    
    // Don't rollback on specific exception
    @Transactional(noRollbackFor = BusinessException.class)
    public void method2() { }
    
    // Rollback on specific exceptions
    @Transactional(rollbackFor = {IOException.class, SQLException.class})
    public void method3() { }
}
```

### Read-Only Transactions

```java
@Service
public class UserService {
    
    // Optimization for read-only operations
    @Transactional(readOnly = true)
    public List<User> getAllUsers() {
        return userRepository.findAll();
    }
    
    // Benefits:
    // - Hibernate doesn't track changes (performance)
    // - Database can optimize (some DBs)
    // - Prevents accidental writes
}
```

### 🎯 Interview Tip

**Q: "Explain @Transactional in Spring."**

**A:** "@Transactional ensures database operations execute atomically—either all succeed or all fail.

**How it works:**
- Spring creates AOP proxy around @Transactional methods
- Proxy starts transaction before method
- If method succeeds: commit transaction
- If exception thrown: rollback transaction

**Example:**
```java
@Transactional
public void placeOrder(Order order) {
    orderRepository.save(order); // Operation 1
    paymentService.charge(order); // Operation 2
    // If payment fails, order is rolled back
}
```

**Key attributes:**
- **propagation**: How transactions relate (REQUIRED, REQUIRES_NEW, etc.)
- **isolation**: Concurrency control (READ_COMMITTED, SERIALIZABLE, etc.)
- **rollbackFor**: Which exceptions trigger rollback
- **readOnly**: Optimization for read operations

**Important:**
- Only works on public methods
- Self-invocation doesn't work (proxy bypass)
- Default: rollback only on RuntimeException

**Best practices:**
- Use at service layer, not repository
- Keep transactions short
- Use readOnly=true for queries
- Be careful with propagation REQUIRES_NEW (new transaction = new connection)"

---

## Module 6 Summary

### Key Takeaways

1. **JDBC → JdbcTemplate → JPA**: Progression from manual to automatic
2. **Spring Data JPA**: Repository abstraction, query methods
3. **Entity Lifecycle**: New → Managed → Detached → Removed
4. **@Transactional**: Ensures atomicity, uses AOP proxy
5. **Propagation**: Controls transaction boundaries
6. **Isolation**: Controls concurrency

**Continue to:** [Module 7: Security](../07-security/README.md)
