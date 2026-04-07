---
---

# C# Code Review Guide

Language-specific patterns and best practices for C#.

## Async/Await Patterns

✅ **Async/Await for I/O Operations**

```csharp
public async Task<User> GetUserAsync(int id)
{
    using var client = new HttpClient();
    var response = await client.GetAsync($"https://api.example.com/users/{id}");
    response.EnsureSuccessStatusCode();

    var json = await response.Content.ReadAsStringAsync();
    return JsonConvert.DeserializeObject<User>(json);
}

// Usage - non-blocking
var user = await GetUserAsync(123);
```

❌ **Blocking I/O**

```csharp
public User GetUser(int id)
{
    using var client = new HttpClient();
    var response = client.GetAsync($"https://api.example.com/users/{id}").Result; // BLOCKS!
    var json = response.Content.ReadAsStringAsync().Result; // BLOCKS!
    return JsonConvert.DeserializeObject<User>(json);
}
```

**Why**: Async/await enables non-blocking I/O, improving scalability and responsiveness.

## Null Coalescing & Null Conditional

✅ **Use Null-Coalescing & Null-Conditional**

```csharp
// Null-conditional operator
string email = user?.Email ?? "unknown@email.com";

// Null-coalescing assignment
user.LastName ??= "Unknown";

// Multiple levels
var city = user?.Address?.City ?? "Unknown City";
```

❌ **Defensive Null Checks**

```csharp
string email;
if (user != null && user.Email != null) {
    email = user.Email;
} else if (user != null && user.AlternateEmail != null) {
    email = user.AlternateEmail;
} else {
    email = "unknown@email.com";
}
```

**Why**: Null-conditional operators are concise, readable, and prevent NullReferenceException.

## LINQ & Method Chains

✅ **Use LINQ**

```csharp
var activeAdults = users
    .Where(u => u.Status == "active")
    .Where(u => u.Age >= 18)
    .OrderByDescending(u => u.CreatedDate)
    .Select(u => new { u.Id, u.Email, u.Name })
    .ToList();
```

❌ **Manual Loops**

```csharp
var activeAdults = new List<dynamic>();
foreach (var user in users) {
    if (user.Status == "active" && user.Age >= 18) {
        activeAdults.Add(new { user.Id, user.Email, user.Name });
    }
}
activeAdults = activeAdults.OrderByDescending(u => u.CreatedDate).ToList();
```

**Why**: LINQ is declarative, composable, and enables query optimization.

## Exception Handling

✅ **Specific Exception Types**

```csharp
public async Task<User> GetUserAsync(int id)
{
    try {
        return await userService.GetAsync(id);
    }
    catch (UserNotFoundException ex) {
        logger.LogWarning($"User {id} not found");
        throw;
    }
    catch (DatabaseException ex) {
        logger.LogError(ex, "Database error occurred");
        throw new ApplicationException("Failed to retrieve user", ex);
    }
    catch (OperationCanceledException) {
        logger.LogInformation("Request cancelled");
        throw;
    }
}
```

❌ **Generic Exception**

```csharp
try {
    return userService.GetAsync(id).Result;
} catch (Exception ex) {  // Too broad
    logger.LogError(ex, "Error");
    throw;
}
```

**Why**: Specific exceptions enable appropriate error handling and recovery strategies.

## Dependency Injection

✅ **Constructor Injection**

```csharp
public class UserService {
    private readonly IUserRepository _repository;
    private readonly IEmailService _emailService;
    private readonly ILogger<UserService> _logger;

    public UserService(
        IUserRepository repository,
        IEmailService emailService,
        ILogger<UserService> logger)
    {
        _repository = repository;
        _emailService = emailService;
        _logger = logger;
    }

    public async Task<User> CreateAsync(string email, string name) {
        var user = new User { Email = email, Name = name };
        await _repository.SaveAsync(user);
        await _emailService.SendWelcomeAsync(user);
        return user;
    }
}

// In Startup.cs
services.AddScoped<IUserService, UserService>();
```

❌ **Service Locator Pattern**

```csharp
public class UserService {
    public async Task<User> CreateAsync(string email, string name) {
        var repo = ServiceLocator.GetService<IUserRepository>();  // ANTI-PATTERN
        var emailService = ServiceLocator.GetService<IEmailService>();

        var user = new User { Email = email, Name = name };
        await repo.SaveAsync(user);
        await emailService.SendWelcomeAsync(user);
        return user;
    }
}
```

**Why**: Constructor injection is explicit, testable, and replaceable.

## Properties & Auto-Properties

✅ **Use Auto-Properties**

```csharp
public class User {
    public int Id { get; set; }
    public string Email { get; set; }
    public string Name { get; set; }
    public DateTime CreatedAt { get; set; } = DateTime.UtcNow;

    // With validation
    private int _age;
    public int Age {
        get => _age;
        set => _age = value >= 0 ? value : throw new ArgumentException("Age cannot be negative");
    }
}
```

❌ **Just Public Fields**

```csharp
public class User {
    public int Id;
    public string Email;
    public string Name;
    public int Age;  // No validation, hard to add later
}
```

**Why**: Properties provide encapsulation and enable future validation without API changes.

## Using Statements

✅ **Using Statement for Resources**

```csharp
// Traditional using
using (var file = new StreamWriter("log.txt")) {
    file.WriteLine("User logged in");
}  // File closed and disposed

// C# 8+ using declaration
using var connection = new SqlConnection(connectionString);
await connection.OpenAsync();

var command = connection.CreateCommand();
command.CommandText = "SELECT * FROM Users";
// Connection disposed at end of scope
```

❌ **Manual Disposal**

```csharp
var file = new StreamWriter("log.txt");
file.WriteLine("User logged in");
file.Dispose();  // Manual call, error-prone
```

**Why**: Using ensures resources are disposed even if exceptions occur.

## String Interpolation

✅ **Use String Interpolation**

```csharp
string email = "test@example.com";
int age = 30;

// String interpolation
string message = $"User {email} is {age} years old";

// With expressions
string formatted = $"Amount: {total:C}";  // Currency format
string padded = $"Id: {id:D5}";  // Padded to 5 digits
```

❌ **String Concatenation**

```csharp
string message = "User " + email + " is " + age + " years old";
```

**Why**: String interpolation is more readable and efficient.

## LINQ to Entities (EF Core)

✅ **Efficient LINQ Queries**

```csharp
// Query executes at database
var recentActiveUsers = dbContext.Users
    .Where(u => u.IsActive)
    .Where(u => u.LastLogin > DateTime.UtcNow.AddDays(-30))
    .Include(u => u.Orders)  // Eager load related data
    .OrderByDescending(u => u.CreatedAt)
    .Take(100)
    .ToListAsync();  // Execute query
```

❌ **Inefficient Queries**

```csharp
// Gets ALL users into memory!
var users = dbContext.Users.ToList();
var filtered = users.Where(u => u.IsActive).ToList();
var sorted = filtered.OrderByDescending(u => u.CreatedAt).ToList();
```

**Why**: Applied filtering/ordering at database level is much faster.

## Naming & Conventions

✅ **PascalCase for Public, camelCase for Private**

```csharp
public class UserService {
    private readonly IUserRepository _userRepository;  // Private field, camelCase with underscore

    public async Task<User> GetUserAsync(int id) {  // Public method, PascalCase
        var user = await _userRepository.FindAsync(id);  // Local variable, camelCase
        return user;
    }

    private User ValidateUser(User user) {  // Private method, PascalCase
        if (string.IsNullOrWhiteSpace(user.Email)) {
            throw new ArgumentException("Email required");
        }
        return user;
    }
}
```

❌ **Inconsistent Casing**

```csharp
public class UserService {
    private IUserRepository userRepository;  // No underscore

    public async Task<User> get_user(int id) {  // snake_case (not C# style)
        var User = ...;  // PascalCase for local variable
    }
}
```

**Why**: Consistent conventions improve readability and professional appearance.

## Logging

✅ **Structured Logging with ILogger**

```csharp
var userEmail = "test@example.com";
var userId = 123;

logger.LogInformation("User created: {UserId} with {Email}", userId, userEmail);
logger.LogWarning("Invalid attempt for user {UserId}", userId);
logger.LogError(ex, "Failed to process user {UserId}", userId);
```

❌ **Unstructured Logging**

```csharp
logger.LogInformation($"User created: {userId} with {userEmail}");
```

**Why**: Structured logging enables filtering, parsing, and correlation.

## Record Types (C# 9+)

✅ **Use Records for Data Transfer**

```csharp
// Immutable, value-based equality
public record UserDto(int Id, string Email, string Name);

// Usage
var user1 = new UserDto(1, "test@example.com", "John");
var user2 = new UserDto(1, "test@example.com", "John");

if (user1 == user2) {  // True - value-based equality
    Console.WriteLine("Same user data");
}
```

❌ **Class-Based DTOs**

```csharp
public class UserDto {
    public int Id { get; set; }
    public string Email { get; set; }
    public string Name { get; set; }
    // Must implement Equals, GetHashCode manually
}
```

**Why**: Records reduce boilerplate and provide value semantics by default.

## Common Issues

- [ ] Not awaiting async methods (`.Result` or `.Wait()` on async)
- [ ] Blocking async operations causing deadlocks
- [ ] Catching generic Exception instead of specific types
- [ ] Not using null-conditional operators (?.)
- [ ] Manual LINQ instead of using Where/Select/OrderBy
- [ ] Not disposing resources (missing using statements)
- [ ] N+1 query problems in EF Core (missing Include)
- [ ] Mutable state without protection
- [ ] Hardcoded configuration instead of dependency injection
- [ ] No structured logging

---

Return to [Code Review Skill](../SKILL.md)
