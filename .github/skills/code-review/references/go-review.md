---
---

# Go Code Review Guide

Language-specific patterns and best practices for Go.

## Error Handling (The Go Way)

✅ **Return Errors Explicitly**

```go
func GetUser(id string) (*User, error) {
    if id == "" {
        return nil, errors.New("id cannot be empty")
    }

    user, err := db.Query(id)
    if err != nil {
        return nil, fmt.Errorf("database query failed: %w", err)
    }

    return user, nil
}

// Usage - errors are handled at the call site
user, err := GetUser("123")
if err != nil {
    log.Errorf("Failed to get user: %v", err)
    return err
}
```

❌ **Ignoring Errors**

```go
func GetUser(id string) *User {
    user, _ := db.Query(id)  // Error silently discarded!
    return user  // Might be nil and cause panic later
}
```

**Why**: Go's error pattern makes error handling explicit and forces developers to handle failures.

## Defer for Cleanup

✅ **Use Defer**

```go
func ProcessFile(filename string) error {
    file, err := os.Open(filename)
    if err != nil {
        return err
    }
    defer file.Close()  // Guaranteed to close, even if error occurs

    // Read and process file
    data, err := io.ReadAll(file)
    if err != nil {
        return err  // File closes before return
    }

    return nil
}
```

❌ **Manual Cleanup**

```go
func ProcessFile(filename string) error {
    file, err := os.Open(filename)
    if err != nil {
        return err
    }

    data, err := io.ReadAll(file)
    if err != nil {
        file.Close()  // Manual close
        return err
    }

    file.Close()  // Manual close
    return nil
}
```

**Why**: Defer ensures cleanup happens, preventing resource leaks even with multiple return paths.

## Interface-Based Design

✅ **Small, Focused Interfaces**

```go
// Reader is a focused interface
type Reader interface {
    Read(p []byte) (n int, err error)
}

// Many types implement Reader
func Process(r Reader) error {
    data := make([]byte, 1024)
    n, err := r.Read(data)
    if err != nil {
        return err
    }
    // Works with files, network, memory buffers, etc.
    return nil
}
```

❌ **Large Interfaces**

```go
type DataStore interface {
    Read() ([]byte, error)
    Write(data []byte) error
    Delete() error
    Backup() error
    Restore() error
    Encrypt() error
    // Too many responsibilities, hard to implement/mock
}
```

**Why**: Small interfaces are flexible, composable, and easier to implement/test.

## Goroutines & Channels

✅ **Use Channels for Communication**

```go
func FetchUsers(userIds []string) []User {
    ch := make(chan User)

    for _, id := range userIds {
        go func(id string) {
            user, err := fetchUser(id)
            if err != nil {
                log.Error(err)
                return
            }
            ch <- user  // Send result
        }(id)
    }

    results := make([]User, 0)
    for i := 0; i < len(userIds); i++ {
        results = append(results, <-ch)  // Receive result
    }

    return results
}
```

❌ **Shared Memory Without Synchronization**

```go
var results []User  // Shared, no synchronization!

for _, id := range userIds {
    go func(id string) {
        user, err := fetchUser(id)
        if err != nil {
            return
        }
        results = append(results, user)  // RACE CONDITION!
    }(id)
}
```

**Why**: Channels prevent race conditions and make concurrent patterns explicit.

## Nil Receivers

✅ **Handle Nil Receivers**

```go
func (u *User) GetEmail() string {
    if u == nil {
        return ""  // Graceful default
    }
    return u.Email
}

// Or explicit nil check at call site
var user *User
if user != nil {
    email := user.GetEmail()
}
```

❌ **Panic on Nil**

```go
func (u *User) GetEmail() string {
    return u.Email  // Nil pointer dereference crashes!
}

user.GetEmail()  // PANIC if user is nil
```

**Why**: Handling nil prevents crashes and makes code more robust.

## Constants Over Magic Numbers

✅ **Use Constants**

```go
const (
    MaxRetries = 3
    TimeoutSeconds = 30
    DefaultPageSize = 20
)

for i := 0; i < MaxRetries; i++ {
    err := retryOperation()
    if err == nil {
        break
    }
}
```

❌ **Magic Numbers**

```go
for i := 0; i < 3; i++ {  // What does 3 mean?
    err := retryOperation()
    if err == nil {
        break
    }
}
```

**Why**: Named constants are self-documenting and easier to maintain.

## Concurrency Patterns

✅ **Worker Pool Pattern**

```go
func ProcessItems(items []Item, numWorkers int) []Result {
    jobs := make(chan Item, len(items))
    results := make(chan Result, len(items))

    // Start workers
    for i := 0; i < numWorkers; i++ {
        go worker(jobs, results)
    }

    // Send jobs
    for _, item := range items {
        jobs <- item
    }
    close(jobs)

    // Collect results
    var output []Result
    for i := 0; i < len(items); i++ {
        output = append(output, <-results)
    }
    return output
}
```

❌ **Goroutine Per Item**

```go
for _, item := range items {  // Thousands of goroutines?
    go processItem(item)
}
```

**Why**: Worker pools limit resource usage and manage concurrency efficiently.

## Testing

✅ **Table-Driven Tests**

```go
func TestAdd(t *testing.T) {
    tests := []struct {
        name     string
        a        int
        b        int
        expected int
    }{
        {"positive", 2, 3, 5},
        {"negative", -1, -2, -3},
        {"mixed", 5, -3, 2},
        {"zero", 0, 0, 0},
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            result := Add(tt.a, tt.b)
            if result != tt.expected {
                t.Errorf("got %d, expected %d", result, tt.expected)
            }
        })
    }
}
```

❌ **Individual Test Functions**

```go
func TestAddPositive(t *testing.T) { ... }
func TestAddNegative(t *testing.T) { ... }
func TestAddMixed(t *testing.T) { ... }
// Repetitive, hard to maintain
```

**Why**: Table-driven tests are concise, maintainable, and easy to extend.

## Naming Conventions

✅ **Clear, Idiomatic Names**

```go
// Functions: verb first
func (s *Server) Start() error {}
func (s *Server) Stop() error {}
func ParseUser(data []byte) (*User, error) {}

// Variables: short, clear
for i := 0; i < len(items); i++ {}
id := userRequest.ID
err := validateEmail(email)

// Constants: descriptive
const MaxRetries = 3
const TimeoutDuration = 30 * time.Second
```

❌ **Poor Naming**

```go
func u(d []byte) {}  // What?
func (s *Server) InitializeAndStartTheServer() {}  // Too verbose
var x, y, z int
```

**Why**: Go prioritizes clarity and readability.

## Interface Satisfaction

✅ **Implicit Satisfaction**

```go
type Logger interface {
    Log(msg string)
}

type FileLogger struct {
    file *os.File
}

func (fl *FileLogger) Log(msg string) {
    fl.file.WriteString(msg)
}

// FileLogger implicitly satisfies Logger, no explicit declaration needed
func Process(l Logger) {
    l.Log("Processing started")
}
```

❌ **Checking Satisfaction**

```go
// No need for explicit implementations / contracts
// Go's duck typing is by design
```

**Why**: Implicit interfaces enable loose coupling and composition.

## Logging

✅ **Structured Logging**

```go
import "log/slog"

logger := slog.New(slog.NewJSONHandler(os.Stdout))
logger.Info("user processed",
    "user_id", userID,
    "email", user.Email,
    "status", user.Status)
```

❌ **Unstructured Logging**

```go
log.Println(fmt.Sprintf("User %s processed with status %s", userID, status))
```

**Why**: Structured logging enables filtering, parsing, and analysis.

## Context for Cancellation

✅ **Use Context**

```go
func HandleRequest(ctx context.Context, req *Request) error {
    // Operation respects context cancellation
    result, err := queryDatabase(ctx, req.ID)
    if err != nil {
        return err
    }

    return processResult(ctx, result)
}

// Usage with timeout
ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
defer cancel()
HandleRequest(ctx, req)
```

❌ **No Cancellation**

```go
func HandleRequest(req *Request) error {
    // No way to interrupt long-running operations
    result := queryDatabase(req.ID)  // No timeout
    return processResult(result)
}
```

**Why**: Context enables timeouts, cancellation, and deadline propagation.

## Common Issues

- [ ] Not checking errors (ignoring with `_`)
- [ ] Not using defer for resource cleanup
- [ ] Race conditions from shared memory without synchronization
- [ ] Creating too many goroutines (no pooling)
- [ ] Nil pointer dereferences without checking
- [ ] Magic numbers instead of named constants
- [ ] Giant interfaces instead of small, focused ones
- [ ] Not using goroutines for I/O-bound operations
- [ ] Poor error messages (not wrapping with context)
- [ ] No tests or only unit tests without integration tests

---

Return to [Code Review Skill](../SKILL.md)
