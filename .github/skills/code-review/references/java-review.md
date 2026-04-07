---
---

# Java Code Review Guide

Language-specific patterns and best practices for Java code.

## Null Safety

✅ **Use Optional**

```java
public Optional<User> findUser(String email) {
    return userRepository.findByEmail(email);
}

// Usage
User user = findUser("test@test.com")
    .orElseThrow(() -> new UserNotFoundException("User not found"));
```

❌ **Null References**

```java
public User findUser(String email) {
    return userRepository.findByEmail(email);  // Returns null
}

// Usage
User user = findUser("test@test.com");
if (user != null) {  // Defensively check everywhere
    process(user);
}
```

**Why**: Optional makes null handling explicit and prevents NullPointerException.

## Streams & Functional Style

✅ **Use Streams**

```java
List<Integer> ages = users.stream()
    .filter(User::isActive)
    .map(User::getAge)
    .collect(Collectors.toList());

users.stream()
    .filter(u -> u.getAge() > 18)
    .forEach(this::sendVerification);
```

❌ **Imperative Loops**

```java
List<Integer> ages = new ArrayList<>();
for (User user : users) {
    if (user.isActive()) {
        ages.add(user.getAge());
    }
}
```

**Why**: Streams are more declarative and support parallel processing.

## Exception Handling

✅ **Specific Exceptions**

```java
try {
    user = userService.getUser(id);
} catch (UserNotFoundException e) {
    logger.warn(f"User {id} not found");
    return ResponseEntity.notFound().build();
} catch (DatabaseException e) {
    logger.error("Database error", e);
    return ResponseEntity.status(500).build();
}
```

❌ **Catch-All**

```java
try {
    user = userService.getUser(id);
} catch (Exception e) {  // Too broad
    logger.error("Error: " + e);
    throw new RuntimeException(e);
}
```

**Why**: Specific exceptions enable appropriate error handling and logging.

## Immutability

✅ **Immutable Objects**

```java
public final class User {
    private final String email;
    private final String name;
    private final int age;

    public User(String email, String name, int age) {
        this.email = email;
        this.name = name;
        this.age = age;
    }

    public String getEmail() { return email; }
    // No setters - immutable!
}
```

❌ **Mutable Objects**

```java
public class User {
    public String email;  // Public mutable field
    public String name;

    public void setEmail(String email) {
        this.email = email;  // Can be changed anywhere
    }
}
```

**Why**: Immutable objects prevent bugs, enable thread safety, and simplify reasoning.

## Dependency Injection

✅ **Injected Dependencies**

```java
@Service
public class UserService {
    private final UserRepository userRepository;
    private final EmailService emailService;

    public UserService(UserRepository userRepository, EmailService emailService) {
        this.userRepository = userRepository;
        this.emailService = emailService;
    }

    public void registerUser(String email, String password) {
        User user = userRepository.save(new User(email, password));
        emailService.sendWelcome(user);
    }
}
```

❌ **Hard-Coded Dependencies**

```java
public class UserService {
    public void registerUser(String email, String password) {
        // Creating new instances tightly couples code
        UserRepository repo = new UserRepository();
        EmailService emailService = new EmailService();

        User user = repo.save(new User(email, password));
        emailService.sendWelcome(user);
    }
}
```

**Why**: Dependency injection enables testing, flexibility, and loose coupling.

## Logging

✅ **Use Logging Framework**

```java
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

private static final Logger logger = LoggerFactory.getLogger(UserService.class);

logger.info("Processing user registration for email: {}", email);
logger.debug("User object: {}", user);  // Log level can be disabled
logger.error("Registration failed for user: {}", email, exception);
```

❌ **System.out.println**

```java
System.out.println("Processing user: " + email);  // Not configurable, not in production logs
System.err.println("Error: " + e.getMessage());
```

**Why**: Logging frameworks are configurable, filterable, and production-ready.

## String Building

✅ **Use StringBuilder for Concatenation**

```java
StringBuilder sql = new StringBuilder();
sql.append("SELECT * FROM users WHERE ");
sql.append("id = ").append(userId);
// More efficient than string concatenation
```

✅ **String Formatter/Templates**

```java
String message = String.format("User %s created with email %s", name, email);
String sql = """
    SELECT * FROM users
    WHERE id = ?
    """;  // Text blocks (Java 13+)
```

❌ **String Concatenation in Loops**

```java
String result = "";
for (String item : items) {
    result = result + item;  // Creates new string each iteration - O(n²)!
}
```

**Why**: String concatenation creates new objects; StringBuilder reuses buffer.

## Collections

✅ **Use Appropriate Collections**

```java
Set<String> uniqueEmails = new HashSet<>(emails);  // Fast lookup
List<User> ordered = new ArrayList<>(users);  // Indexed access
Map<String, User> usersByEmail = new HashMap<>();  // Key-value lookups
```

❌ **Always Use ArrayList**

```java
List<String> list = new ArrayList<>();
// ... add thousands of items
if (list.contains("specific-value")) {  // O(n) every time!
    // ...
}
```

**Why**: Different collections have different performance characteristics. Choose wisely.

## Annotations & Validation

✅ **Use Bean Validation**

```java
@Entity
public class User {
    @NotBlank(message = "Email required")
    @Email
    private String email;

    @Size(min = 8, message = "Password must be 8+ characters")
    private String password;

    @Min(0)
    @Max(120)
    private int age;
}

@PostMapping("/users")
public ResponseEntity<User> create(@Valid @RequestBody User user) {
    // user is automatically validated before this runs
    return userService.create(user);
}
```

❌ **Manual Validation**

```java
public User create(User user) {
    if (user.getEmail() == null || user.getEmail().isBlank()) {
        throw new IllegalArgumentException("Email required");
    }
    if (user.getPassword().length() < 8) {
        throw new IllegalArgumentException("Password too short");
    }
    // ... more manual checks
    return userRepository.save(user);
}
```

**Why**: Annotations are declarative and integrate with frameworks.

## SQL Queries

✅ **Use Parameterized Queries (JPA/Hibernate)**

```java
@Repository
public interface UserRepository extends JpaRepository<User, Long> {
    Optional<User> findByEmail(String email);  // Parameterized
}

// Or raw SQL with parameters
String sql = "SELECT * FROM users WHERE id = ?";
User user = jdbcTemplate.queryForObject(sql, new Object[]{userId}, new UserRowMapper());
```

❌ **String Concatenation (SQL Injection!)**

```java
String sql = "SELECT * FROM users WHERE id = " + userId;  // NEVER!
User user = jdbcTemplate.queryForObject(sql, new UserRowMapper());
```

**Why**: Parameterized queries prevent SQL injection attacks.

## Testing

```java
@Test
void testUserCreation() {
    User user = new User("test@test.com", "password", 25);

    assertEquals("test@test.com", user.getEmail());
    assertEquals(25, user.getAge());
}

@Test
void testInvalidAge() {
    assertThrows(IllegalArgumentException.class, () -> {
        new User("test@test.com", "password", -5);
    });
}
```

**Why**: Clear test names and focused assertions.

## Common Issues

- [ ] Using null instead of Optional
- [ ] Mutable objects when immutability needed
- [ ] Catching general Exception instead of specific types
- [ ] Using System.out.println instead of logger
- [ ] String concatenation in loops
- [ ] Manual validation instead of annotations
- [ ] SQL injection via string concatenation
- [ ] No null checks on parameters

---

Return to [Code Review Skill](../SKILL.md)
