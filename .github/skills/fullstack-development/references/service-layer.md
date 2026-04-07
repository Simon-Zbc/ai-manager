# Service Layer Patterns

The service layer contains your application's business logic, separate from HTTP routing and database details.

## Why Service Layer Matters

✅ **Reusability**: Business logic not tied to Express/HTTP—can be called from other contexts
✅ **Testability**: Test business logic without mocking HTTP/database; mock only dependencies
✅ **Separation of Concerns**: Routes handle HTTP; services handle logic
✅ **Maintainability**: Easier to understand and modify business rules

## Basic Service Layer Structure

### Express Example

```
backend/src/
├── routes/
│   └── users.js          # HTTP routes
├── controllers/
│   └── userController.js # Request/response handling
├── services/
│   └── userService.js    # Business logic
├── models/
│   └── User.js           # Database model
└── middleware/
    └── auth.js           # Auth middleware
```

### User Service Example (Node.js/Express)

```javascript
// services/userService.js
class UserService {
  constructor(userRepository, emailService, passwordHasher) {
    this.userRepository = userRepository;
    this.emailService = emailService;
    this.passwordHasher = passwordHasher;
  }

  async registrationUser(email, password, name) {
    // Business Logic: Validate email uniqueness
    const existingUser = await this.userRepository.findByEmail(email);
    if (existingUser) {
      throw new Error("Email already registered");
    }

    // Hash password
    const hashedPassword = await this.passwordHasher.hash(password);

    // Save user
    const user = await this.userRepository.create({
      email,
      password: hashedPassword,
      name,
    });

    // Send welcome email
    await this.emailService.sendWelcome(email, name);

    return { id: user.id, email: user.email, name: user.name };
  }

  async authenticate(email, password) {
    const user = await this.userRepository.findByEmail(email);
    if (!user) {
      throw new Error("User not found");
    }

    const isValidPassword = await this.passwordHasher.compare(
      password,
      user.password,
    );
    if (!isValidPassword) {
      throw new Error("Invalid password");
    }

    return { id: user.id, email: user.email, name: user.name };
  }

  async getUserProfile(userId) {
    const user = await this.userRepository.findById(userId);
    if (!user) {
      throw new Error("User not found");
    }
    return user;
  }
}

module.exports = UserService;
```

### Controller Using Service

```javascript
// controllers/userController.js
class UserController {
  constructor(userService) {
    this.userService = userService;
  }

  async register(req, res, next) {
    try {
      const { email, password, name } = req.body;
      const user = await this.userService.registerUser(email, password, name);
      res.status(201).json(user);
    } catch (error) {
      next(error); // Pass to error handler middleware
    }
  }

  async login(req, res, next) {
    try {
      const { email, password } = req.body;
      const user = await this.userService.authenticate(email, password);
      const token = generateJWT(user.id);
      res.json({ token, user });
    } catch (error) {
      next(error);
    }
  }

  async getProfile(req, res, next) {
    try {
      const user = await this.userService.getUserProfile(req.user.id);
      res.json(user);
    } catch (error) {
      next(error);
    }
  }
}

module.exports = UserController;
```

## Dependency Injection Pattern

Wire up services with dependencies at startup:

```javascript
// app.js or di-container.js
const UserRepository = require("./models/UserRepository");
const UserService = require("./services/userService");
const UserController = require("./controllers/userController");
const PasswordHasher = require("./utils/passwordHasher");
const EmailService = require("./services/emailService");

// Create instances
const passwordHasher = new PasswordHasher();
const emailService = new EmailService();
const userRepository = new UserRepository();

// Inject dependencies
const userService = new UserService(
  userRepository,
  emailService,
  passwordHasher,
);
const userController = new UserController(userService);

// Use in routes
router.post("/register", (req, res, next) =>
  userController.register(req, res, next),
);
```

## Repository Pattern (Data Access)

Services don't directly query database; they use repositories:

```javascript
// models/UserRepository.js
class UserRepository {
  constructor(db) {
    this.db = db;
  }

  async findById(id) {
    return await this.db("users").where({ id }).first();
  }

  async findByEmail(email) {
    return await this.db("users").where({ email }).first();
  }

  async create(userData) {
    const [id] = await this.db("users").insert(userData);
    return this.findById(id);
  }

  async update(id, userData) {
    await this.db("users").where({ id }).update(userData);
    return this.findById(id);
  }

  async delete(id) {
    return await this.db("users").where({ id }).delete();
  }

  async list(filters = {}, limit = 20, offset = 0) {
    let query = this.db("users");
    if (filters.role) query = query.where("role", filters.role);
    return await query.limit(limit).offset(offset);
  }
}

module.exports = UserRepository;
```

## Python Example (FastAPI)

```python
# services/user_service.py
class UserService:
    def __init__(self, user_repo: UserRepository, email_service: EmailService):
        self.user_repo = user_repo
        self.email_service = email_service

    def register_user(self, email: str, password: str, name: str) -> UserDTO:
        # Validate email uniqueness
        if self.user_repo.find_by_email(email):
            raise ValueError("Email already registered")

        # Hash password
        hashed_password = hash_password(password)

        # Create user
        user = self.user_repo.create(
            email=email,
            password=hashed_password,
            name=name
        )

        # Send welcome email
        self.email_service.send_welcome(email, name)

        return UserDTO.from_model(user)

    def authenticate(self, email: str, password: str) -> UserDTO:
        user = self.user_repo.find_by_email(email)
        if not user or not verify_password(password, user.password):
            raise ValueError("Invalid credentials")
        return UserDTO.from_model(user)
```

## Go Example (Gin)

```go
// services/user_service.go
type UserService struct {
    repo UserRepository
    email EmailService
}

func (s *UserService) RegisterUser(ctx context.Context, email, password, name string) (*UserDTO, error) {
    // Check email uniqueness
    if _, err := s.repo.FindByEmail(ctx, email); err == nil {
        return nil, fmt.Errorf("email already registered")
    }

    // Hash password
    hashedPassword, err := hashPassword(password)
    if err != nil {
        return nil, err
    }

    // Create user
    user, err := s.repo.Create(ctx, &User{
        Email: email,
        Password: hashedPassword,
        Name: name,
    })
    if err != nil {
        return nil, err
    }

    // Send welcome email
    s.email.SendWelcome(ctx, email, name)

    return UserToDTO(user), nil
}
```

## Service Composition Pattern

For complex flows, compose multiple services:

```javascript
// services/orderService.js
class OrderService {
  constructor(orderRepository, paymentService, inventoryService, emailService) {
    this.orderRepository = orderRepository;
    this.paymentService = paymentService;
    this.inventoryService = inventoryService;
    this.emailService = emailService;
  }

  async createOrder(userId, items, shippingAddress) {
    try {
      // Validate inventory
      for (const item of items) {
        const available = await this.inventoryService.checkStock(
          item.productId,
          item.quantity,
        );
        if (!available) {
          throw new Error(`Insufficient stock for ${item.productId}`);
        }
      }

      // Calculate total
      const total = items.reduce(
        (sum, item) => sum + item.price * item.quantity,
        0,
      );

      // Process payment
      const payment = await this.paymentService.charge(userId, total);
      if (!payment.success) {
        throw new Error("Payment failed");
      }

      // Create order
      const order = await this.orderRepository.create({
        userId,
        items,
        shippingAddress,
        paymentId: payment.id,
        status: "confirmed",
      });

      // Update inventory
      for (const item of items) {
        await this.inventoryService.decreaseStock(
          item.productId,
          item.quantity,
        );
      }

      // Send confirmation email
      await this.emailService.sendOrderConfirmation(userId, order);

      return order;
    } catch (error) {
      // If anything fails, log and throw
      console.error("Order creation failed:", error);
      throw error;
    }
  }
}
```

## Testing Services

Services are easy to test because dependencies can be mocked:

```javascript
// __tests__/userService.test.js
const UserService = require("../services/userService");

describe("UserService", () => {
  let userService, mockRepo, mockEmail, mockHasher;

  beforeEach(() => {
    // Create mocks
    mockRepo = {
      findByEmail: jest.fn(),
      create: jest.fn(),
    };
    mockEmail = {
      sendWelcome: jest.fn(),
    };
    mockHasher = {
      hash: jest.fn(() => Promise.resolve("hashed")),
    };

    // Inject mocks
    userService = new UserService(mockRepo, mockEmail, mockHasher);
  });

  test("registerUser should hash password and save", async () => {
    mockRepo.findByEmail.mockResolvedValue(null);
    mockRepo.create.mockResolvedValue({ id: 1, email: "test@test.com" });

    await userService.registerUser("test@test.com", "password", "Test User");

    expect(mockHasher.hash).toHaveBeenCalledWith("password");
    expect(mockRepo.create).toHaveBeenCalled();
    expect(mockEmail.sendWelcome).toHaveBeenCalled();
  });

  test("registerUser should throw if email exists", async () => {
    mockRepo.findByEmail.mockResolvedValue({ id: 1 });

    await expect(
      userService.registerUser("test@test.com", "pass", "User"),
    ).rejects.toThrow();
  });
});
```

## Anti-Patterns to Avoid

❌ **Services calling other services directly** → Use dependency injection instead
❌ **Business logic in controllers** → Move to services
❌ **Hard-coded configuration** → Inject via constructor
❌ **Services tightly coupled to frameworks** → Framework-agnostic logic
❌ **No error handling in services** → Use custom exceptions
❌ **God services** → Keep services focused on specific domain (UserService, OrderService, etc.)

---

Return to [Fullstack Development Skill](../SKILL.md)
