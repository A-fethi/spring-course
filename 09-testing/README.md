# Module 9: Testing

## Overview

Testing is crucial for production-ready applications. This module covers unit testing, integration testing, and Spring Boot test features.

## Table of Contents

1. [Unit Testing vs Integration Testing](#1-unit-testing-vs-integration-testing)
2. [@SpringBootTest](#2-springboottest)
3. [MockMvc](#3-mockmvc)
4. [Test Slices](#4-test-slices)

---

## 1. Unit Testing vs Integration Testing

### Unit Testing

**Tests individual components in isolation**

```java
// Unit test - No Spring context
public class UserServiceTest {
    
    private UserService userService;
    private UserRepository userRepository;
    private EmailService emailService;
    
    @BeforeEach
    void setUp() {
        // Mock dependencies
        userRepository = mock(UserRepository.class);
        emailService = mock(EmailService.class);
        
        // Create service with mocks
        userService = new UserService(userRepository, emailService);
    }
    
    @Test
    void testCreateUser() {
        // Given
        User user = new User("John", "john@example.com");
        when(userRepository.save(any(User.class))).thenReturn(user);
        
        // When
        User result = userService.create(user);
        
        // Then
        assertNotNull(result);
        assertEquals("John", result.getName());
        verify(userRepository, times(1)).save(user);
        verify(emailService, times(1)).sendWelcomeEmail(user);
    }
    
    @Test
    void testFindById_NotFound() {
        // Given
        when(userRepository.findById(1L)).thenReturn(Optional.empty());
        
        // When & Then
        assertThrows(UserNotFoundException.class, () -> {
            userService.findById(1L);
        });
    }
}
```

**Characteristics:**
- ✅ Fast (no Spring context)
- ✅ Isolated (tests one component)
- ✅ Use mocks for dependencies
- ✅ Run frequently during development

### Integration Testing

**Tests multiple components together**

```java
// Integration test - With Spring context
@SpringBootTest
@AutoConfigureMockMvc
class UserControllerIntegrationTest {
    
    @Autowired
    private MockMvc mockMvc;
    
    @Autowired
    private UserRepository userRepository;
    
    @BeforeEach
    void setUp() {
        userRepository.deleteAll();
    }
    
    @Test
    void testCreateUser() throws Exception {
        String userJson = """
            {
                "name": "John Doe",
                "email": "john@example.com"
            }
            """;
        
        mockMvc.perform(post("/api/users")
                .contentType(MediaType.APPLICATION_JSON)
                .content(userJson))
            .andExpect(status().isCreated())
            .andExpect(jsonPath("$.name").value("John Doe"))
            .andExpect(jsonPath("$.email").value("john@example.com"));
        
        // Verify database
        List<User> users = userRepository.findAll();
        assertEquals(1, users.size());
        assertEquals("John Doe", users.get(0).getName());
    }
    
    @Test
    void testGetUser() throws Exception {
        // Given
        User user = new User("John", "john@example.com");
        user = userRepository.save(user);
        
        // When & Then
        mockMvc.perform(get("/api/users/" + user.getId()))
            .andExpect(status().isOk())
            .andExpect(jsonPath("$.name").value("John"))
            .andExpect(jsonPath("$.email").value("john@example.com"));
    }
}
```

**Characteristics:**
- ⚠️ Slower (loads Spring context)
- ✅ Tests real interactions
- ✅ Uses real database (or test database)
- ✅ Run before commits/deployments

### Comparison

| Aspect | Unit Test | Integration Test |
|--------|-----------|------------------|
| **Speed** | Fast (milliseconds) | Slow (seconds) |
| **Scope** | Single class | Multiple components |
| **Dependencies** | Mocked | Real or test doubles |
| **Spring Context** | No | Yes |
| **Database** | No | Yes (test DB) |
| **When to Run** | Frequently | Before commit |
| **Purpose** | Verify logic | Verify integration |

---

## 2. @SpringBootTest

### Basic Usage

```java
@SpringBootTest
class ApplicationTests {
    
    @Autowired
    private UserService userService;
    
    @Test
    void contextLoads() {
        assertNotNull(userService);
    }
}
```

### Web Environment Options

```java
// 1. MOCK (default) - Mock web environment
@SpringBootTest(webEnvironment = WebEnvironment.MOCK)
@AutoConfigureMockMvc
class UserControllerTest {
    @Autowired
    private MockMvc mockMvc;
}

// 2. RANDOM_PORT - Real web environment, random port
@SpringBootTest(webEnvironment = WebEnvironment.RANDOM_PORT)
class UserControllerTest {
    @LocalServerPort
    private int port;
    
    @Autowired
    private TestRestTemplate restTemplate;
    
    @Test
    void testGetUser() {
        String url = "http://localhost:" + port + "/api/users/1";
        ResponseEntity<User> response = restTemplate.getForEntity(url, User.class);
        assertEquals(HttpStatus.OK, response.getStatusCode());
    }
}

// 3. DEFINED_PORT - Real web environment, defined port
@SpringBootTest(webEnvironment = WebEnvironment.DEFINED_PORT)
class UserControllerTest {
    // Uses server.port from application.properties
}

// 4. NONE - No web environment
@SpringBootTest(webEnvironment = WebEnvironment.NONE)
class ServiceTest {
    // Just Spring context, no web
}
```

### Test Configuration

```java
@SpringBootTest(
    classes = Application.class,
    properties = {
        "spring.datasource.url=jdbc:h2:mem:testdb",
        "spring.jpa.hibernate.ddl-auto=create-drop"
    }
)
class UserServiceTest {
    // Test with specific configuration
}
```

### Test Database

```java
// Use H2 in-memory database for tests
@SpringBootTest
@AutoConfigureTestDatabase(replace = Replace.ANY)
class UserRepositoryTest {
    @Autowired
    private UserRepository userRepository;
    
    @Test
    void testSaveUser() {
        User user = new User("John", "john@example.com");
        User saved = userRepository.save(user);
        
        assertNotNull(saved.getId());
        assertEquals("John", saved.getName());
    }
}
```

---

## 3. MockMvc

### Basic MockMvc

```java
@SpringBootTest
@AutoConfigureMockMvc
class UserControllerTest {
    
    @Autowired
    private MockMvc mockMvc;
    
    @Test
    void testGetAllUsers() throws Exception {
        mockMvc.perform(get("/api/users"))
            .andExpect(status().isOk())
            .andExpect(content().contentType(MediaType.APPLICATION_JSON))
            .andExpect(jsonPath("$").isArray());
    }
    
    @Test
    void testCreateUser() throws Exception {
        String userJson = """
            {
                "name": "John Doe",
                "email": "john@example.com"
            }
            """;
        
        mockMvc.perform(post("/api/users")
                .contentType(MediaType.APPLICATION_JSON)
                .content(userJson))
            .andExpect(status().isCreated())
            .andExpect(jsonPath("$.name").value("John Doe"))
            .andExpect(jsonPath("$.email").value("john@example.com"))
            .andExpect(jsonPath("$.id").exists());
    }
    
    @Test
    void testUpdateUser() throws Exception {
        String userJson = """
            {
                "name": "Jane Doe",
                "email": "jane@example.com"
            }
            """;
        
        mockMvc.perform(put("/api/users/1")
                .contentType(MediaType.APPLICATION_JSON)
                .content(userJson))
            .andExpect(status().isOk())
            .andExpect(jsonPath("$.name").value("Jane Doe"));
    }
    
    @Test
    void testDeleteUser() throws Exception {
        mockMvc.perform(delete("/api/users/1"))
            .andExpect(status().isNoContent());
    }
    
    @Test
    void testGetUser_NotFound() throws Exception {
        mockMvc.perform(get("/api/users/999"))
            .andExpect(status().isNotFound());
    }
}
```

### Advanced MockMvc

```java
@SpringBootTest
@AutoConfigureMockMvc
class AdvancedMockMvcTest {
    
    @Autowired
    private MockMvc mockMvc;
    
    @Test
    void testWithHeaders() throws Exception {
        mockMvc.perform(get("/api/users")
                .header("Authorization", "Bearer token123")
                .header("Accept-Language", "en-US"))
            .andExpect(status().isOk());
    }
    
    @Test
    void testWithParams() throws Exception {
        mockMvc.perform(get("/api/users")
                .param("page", "0")
                .param("size", "10")
                .param("sort", "name,asc"))
            .andExpect(status().isOk())
            .andExpect(jsonPath("$.content").isArray());
    }
    
    @Test
    void testValidation() throws Exception {
        String invalidUser = """
            {
                "name": "",
                "email": "invalid-email"
            }
            """;
        
        mockMvc.perform(post("/api/users")
                .contentType(MediaType.APPLICATION_JSON)
                .content(invalidUser))
            .andExpect(status().isBadRequest())
            .andExpect(jsonPath("$.name").exists())
            .andExpect(jsonPath("$.email").exists());
    }
    
    @Test
    void testAndPrint() throws Exception {
        mockMvc.perform(get("/api/users"))
            .andDo(print()) // Print request/response details
            .andExpect(status().isOk());
    }
}
```

### Mocking Services in Controller Tests

```java
@WebMvcTest(UserController.class)
class UserControllerUnitTest {
    
    @Autowired
    private MockMvc mockMvc;
    
    @MockBean
    private UserService userService;
    
    @Test
    void testGetUser() throws Exception {
        // Given
        User user = new User(1L, "John", "john@example.com");
        when(userService.findById(1L)).thenReturn(user);
        
        // When & Then
        mockMvc.perform(get("/api/users/1"))
            .andExpect(status().isOk())
            .andExpect(jsonPath("$.name").value("John"))
            .andExpect(jsonPath("$.email").value("john@example.com"));
        
        verify(userService, times(1)).findById(1L);
    }
}
```

---

## 4. Test Slices

### @WebMvcTest (Controller Layer)

```java
@WebMvcTest(UserController.class)
class UserControllerTest {
    
    @Autowired
    private MockMvc mockMvc;
    
    @MockBean
    private UserService userService;
    
    @Test
    void testGetAllUsers() throws Exception {
        List<User> users = Arrays.asList(
            new User(1L, "John", "john@example.com"),
            new User(2L, "Jane", "jane@example.com")
        );
        
        when(userService.findAll()).thenReturn(users);
        
        mockMvc.perform(get("/api/users"))
            .andExpect(status().isOk())
            .andExpect(jsonPath("$", hasSize(2)))
            .andExpect(jsonPath("$[0].name").value("John"))
            .andExpect(jsonPath("$[1].name").value("Jane"));
    }
}
```

**Benefits:**
- ✅ Only loads web layer
- ✅ Faster than @SpringBootTest
- ✅ Services are mocked

### @DataJpaTest (Repository Layer)

```java
@DataJpaTest
class UserRepositoryTest {
    
    @Autowired
    private UserRepository userRepository;
    
    @Autowired
    private TestEntityManager entityManager;
    
    @Test
    void testFindByEmail() {
        // Given
        User user = new User("John", "john@example.com");
        entityManager.persist(user);
        entityManager.flush();
        
        // When
        User found = userRepository.findByEmail("john@example.com");
        
        // Then
        assertNotNull(found);
        assertEquals("John", found.getName());
    }
    
    @Test
    void testSaveUser() {
        User user = new User("Jane", "jane@example.com");
        User saved = userRepository.save(user);
        
        assertNotNull(saved.getId());
        assertEquals("Jane", saved.getName());
    }
}
```

**Benefits:**
- ✅ Only loads JPA components
- ✅ Uses in-memory database (H2)
- ✅ Transactions rolled back after each test

### @RestClientTest (REST Client)

```java
@RestClientTest(UserClient.class)
class UserClientTest {
    
    @Autowired
    private UserClient userClient;
    
    @Autowired
    private MockRestServiceServer server;
    
    @Test
    void testGetUser() {
        // Given
        String expectedJson = """
            {
                "id": 1,
                "name": "John",
                "email": "john@example.com"
            }
            """;
        
        server.expect(requestTo("/api/users/1"))
            .andRespond(withSuccess(expectedJson, MediaType.APPLICATION_JSON));
        
        // When
        User user = userClient.getUser(1L);
        
        // Then
        assertNotNull(user);
        assertEquals("John", user.getName());
    }
}
```

### @JsonTest (JSON Serialization)

```java
@JsonTest
class UserJsonTest {
    
    @Autowired
    private JacksonTester<User> json;
    
    @Test
    void testSerialize() throws Exception {
        User user = new User(1L, "John", "john@example.com");
        
        JsonContent<User> result = json.write(user);
        
        assertThat(result).hasJsonPathNumberValue("$.id");
        assertThat(result).extractingJsonPathStringValue("$.name")
            .isEqualTo("John");
        assertThat(result).extractingJsonPathStringValue("$.email")
            .isEqualTo("john@example.com");
    }
    
    @Test
    void testDeserialize() throws Exception {
        String content = """
            {
                "id": 1,
                "name": "John",
                "email": "john@example.com"
            }
            """;
        
        User user = json.parse(content).getObject();
        
        assertThat(user.getId()).isEqualTo(1L);
        assertThat(user.getName()).isEqualTo("John");
        assertThat(user.getEmail()).isEqualTo("john@example.com");
    }
}
```

### Test Slice Comparison

| Annotation | What It Tests | What It Loads |
|------------|---------------|---------------|
| **@SpringBootTest** | Full application | Everything |
| **@WebMvcTest** | Controllers | Web layer only |
| **@DataJpaTest** | Repositories | JPA components |
| **@RestClientTest** | REST clients | REST client config |
| **@JsonTest** | JSON serialization | Jackson config |

---

## Best Practices

### 1. Test Naming

```java
// Good naming convention
@Test
void findById_WhenUserExists_ReturnsUser() { }

@Test
void findById_WhenUserNotFound_ThrowsException() { }

@Test
void createUser_WithValidData_SavesUser() { }

@Test
void createUser_WithDuplicateEmail_ThrowsException() { }
```

### 2. AAA Pattern (Arrange-Act-Assert)

```java
@Test
void testCreateUser() {
    // Arrange (Given)
    User user = new User("John", "john@example.com");
    when(userRepository.save(any(User.class))).thenReturn(user);
    
    // Act (When)
    User result = userService.create(user);
    
    // Assert (Then)
    assertNotNull(result);
    assertEquals("John", result.getName());
    verify(userRepository).save(user);
}
```

### 3. Use @BeforeEach for Setup

```java
@SpringBootTest
class UserServiceTest {
    
    @Autowired
    private UserRepository userRepository;
    
    @BeforeEach
    void setUp() {
        userRepository.deleteAll();
    }
    
    @Test
    void testFindAll() {
        // Test with clean database
    }
}
```

### 4. Test Coverage

```bash
# Run tests with coverage
mvn test jacoco:report

# View coverage report
target/site/jacoco/index.html
```

---

## Module 9 Summary

### Key Takeaways

1. **Unit Tests**: Fast, isolated, use mocks
2. **Integration Tests**: Slower, test real interactions
3. **@SpringBootTest**: Full application context
4. **MockMvc**: Test web layer without HTTP server
5. **Test Slices**: Load only necessary components (@WebMvcTest, @DataJpaTest)

### Testing Pyramid

```
        /\
       /  \
      / UI \
     /------\
    /        \
   /Integration\
  /------------\
 /              \
/   Unit Tests   \
------------------

More unit tests (fast, many)
Fewer integration tests (slower)
Even fewer UI tests (slowest)
```

### 🎯 Interview Tip

**Q: "How do you test Spring Boot applications?"**

**A:** "I use a combination of unit and integration tests:

**Unit Tests:**
- Test individual components in isolation
- Use Mockito to mock dependencies
- Fast execution, no Spring context
- Example: Testing service logic

**Integration Tests:**
- Use @SpringBootTest to load full context
- Test multiple components together
- Use MockMvc for controller testing
- Use test database (H2) for repository testing

**Test Slices:**
- @WebMvcTest: Test controllers only
- @DataJpaTest: Test repositories only
- Faster than @SpringBootTest

**Example:**
```java
@WebMvcTest(UserController.class)
class UserControllerTest {
    @Autowired
    private MockMvc mockMvc;
    
    @MockBean
    private UserService userService;
    
    @Test
    void testGetUser() throws Exception {
        when(userService.findById(1L)).thenReturn(user);
        
        mockMvc.perform(get(\"/api/users/1\"))
            .andExpect(status().isOk())
            .andExpect(jsonPath(\"$.name\").value(\"John\"));
    }
}
```

**Best practices:**
- Follow testing pyramid (many unit, fewer integration)
- Use AAA pattern (Arrange-Act-Assert)
- Aim for 80%+ code coverage
- Test edge cases and error scenarios"

**Continue to:** [Module 10: Production & Architecture](../10-production-architecture/README.md)
