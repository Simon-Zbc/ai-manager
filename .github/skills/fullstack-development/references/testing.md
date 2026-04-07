# Testing Strategies for Fullstack Apps

## Testing Pyramid

```
         /\
        /  \ E2E
       /────\  (Few, essential user flows)
      /      \
     /────────\
    /          \ Integration Tests
   /            \ (API endpoints, components)
  /──────────────\
 /                \ Unit Tests
/__________________\ (Services, utilities, components)
(Many, fast, isolated)
```

## Unit Tests

Test individual functions/services in isolation.

### Backend Unit Test (Jest)

```javascript
// __tests__/services/userService.test.js
const UserService = require("../../src/services/userService");
const UserRepository = require("../../src/models/UserRepository");

describe("UserService", () => {
  let userService;
  let mockRepo;

  beforeEach(() => {
    // Mock repository
    mockRepo = {
      findByEmail: jest.fn(),
      create: jest.fn(),
      findById: jest.fn(),
    };

    userService = new UserService(mockRepo);
  });

  describe("registerUser", () => {
    test("should create user if email not exists", async () => {
      mockRepo.findByEmail.mockResolvedValue(null);
      mockRepo.create.mockResolvedValue({ id: 1, email: "test@test.com" });

      const user = await userService.registerUser(
        "test@test.com",
        "password123",
        "Test",
      );

      expect(mockRepo.findByEmail).toHaveBeenCalledWith("test@test.com");
      expect(mockRepo.create).toHaveBeenCalled();
      expect(user.id).toBe(1);
    });

    test("should throw if email already exists", async () => {
      mockRepo.findByEmail.mockResolvedValue({ id: 1 });

      await expect(
        userService.registerUser("test@test.com", "pass", "Test"),
      ).rejects.toThrow();
    });

    test("should validate password strength", async () => {
      await expect(
        userService.registerUser("test@test.com", "short", "Test"),
      ).rejects.toThrow();
    });
  });
});
```

### Frontend Unit Test (Vitest + React Testing Library)

```javascript
// __tests__/components/TodoItem.test.jsx
import { render, screen, fireEvent } from "@testing-library/react";
import TodoItem from "../../src/components/TodoItem";

describe("TodoItem", () => {
  test("renders todo title", () => {
    const todo = { id: 1, title: "Buy groceries", completed: false };
    render(<TodoItem todo={todo} onToggle={() => {}} onDelete={() => {}} />);

    expect(screen.getByText("Buy groceries")).toBeInTheDocument();
  });

  test("calls onToggle when checkbox clicked", () => {
    const onToggle = jest.fn();
    const todo = { id: 1, title: "Test", completed: false };

    render(<TodoItem todo={todo} onToggle={onToggle} onDelete={() => {}} />);

    fireEvent.click(screen.getByRole("checkbox"));
    expect(onToggle).toHaveBeenCalledWith(1);
  });

  test("applies strikethrough when completed", () => {
    const todo = { id: 1, title: "Done", completed: true };
    render(<TodoItem todo={todo} onToggle={() => {}} onDelete={() => {}} />);

    expect(screen.getByText("Done")).toHaveStyle(
      "text-decoration: line-through",
    );
  });
});
```

## Integration Tests

Test multiple components working together (services + database, API endpoints).

### API Integration Test

```javascript
// __tests__/routes/todos.integration.test.js
const request = require("supertest");
const app = require("../../src/app");
const { query } = require("../../src/db");

describe("TODO API Integration", () => {
  let authToken;
  let userId;

  beforeAll(async () => {
    // Setup: Create test user
    const result = await query(
      "INSERT INTO users (email, password_hash, name) VALUES ($1, $2, $3) RETURNING id",
      ["test@test.com", "hashed_password", "Test User"],
    );
    userId = result[0].id;

    // Generate token for testing
    authToken = generateTestToken(userId);
  });

  afterAll(async () => {
    // Cleanup: Remove test data
    await query("DELETE FROM todos WHERE user_id = $1", [userId]);
    await query("DELETE FROM users WHERE id = $1", [userId]);
  });

  describe("POST /api/todos", () => {
    test("should create todo for authenticated user", async () => {
      const response = await request(app)
        .post("/api/todos")
        .set("Authorization", `Bearer ${authToken}`)
        .send({ title: "Test todo" });

      expect(response.status).toBe(201);
      expect(response.body.title).toBe("Test todo");
      expect(response.body.completed).toBe(false);
    });

    test("should reject without auth token", async () => {
      const response = await request(app)
        .post("/api/todos")
        .send({ title: "Test todo" });

      expect(response.status).toBe(401);
    });
  });

  describe("GET /api/todos", () => {
    beforeEach(async () => {
      // Create test todos
      await query("INSERT INTO todos (user_id, title) VALUES ($1, $2)", [
        userId,
        "Todo 1",
      ]);
      await query("INSERT INTO todos (user_id, title) VALUES ($1, $2)", [
        userId,
        "Todo 2",
      ]);
    });

    test("should list user todos", async () => {
      const response = await request(app)
        .get("/api/todos")
        .set("Authorization", `Bearer ${authToken}`);

      expect(response.status).toBe(200);
      expect(response.body.length).toBeGreaterThan(0);
    });
  });
});
```

### React Component Integration

```javascript
// __tests__/components/TodoList.integration.test.jsx
import { render, screen, fireEvent, waitFor } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import TodoList from "../../src/components/TodoList";
import * as apiClient from "../../src/services/apiClient";

jest.mock("../../src/services/apiClient");

describe("TodoList Integration", () => {
  beforeEach(() => {
    jest.clearAllMocks();
  });

  test("should load and display todos", async () => {
    apiClient.get.mockResolvedValue({
      data: [
        { id: 1, title: "Buy milk", completed: false },
        { id: 2, title: "Walk dog", completed: true },
      ],
    });

    render(<TodoList />);

    await waitFor(() => {
      expect(screen.getByText("Buy milk")).toBeInTheDocument();
      expect(screen.getByText("Walk dog")).toBeInTheDocument();
    });
  });

  test("should create new todo", async () => {
    apiClient.get.mockResolvedValue({ data: [] });
    apiClient.post.mockResolvedValue({
      data: { id: 3, title: "New todo", completed: false },
    });

    const user = userEvent.setup();
    render(<TodoList />);

    const input = screen.getByPlaceholderText("Add a new todo...");
    await user.type(input, "New todo");
    await user.click(screen.getByText("Add"));

    await waitFor(() => {
      expect(apiClient.post).toHaveBeenCalled();
    });
  });
});
```

## E2E Tests (Playwright)

Full user flow testing from browser perspective.

```javascript
// e2e/todo-flow.spec.js
const { test, expect } = require("@playwright/test");

test.describe("TODO App E2E", () => {
  test("should complete full todo workflow", async ({ page }) => {
    // Navigate to app
    await page.goto("http://localhost:3001");

    // Login
    await page.fill('input[placeholder="Email"]', "test@test.com");
    await page.fill('input[placeholder="Password"]', "password");
    await page.click('button:has-text("Login")');

    // Wait for redirect to dashboard
    await page.waitForURL("**/dashboard");

    // Add new todo
    await page.fill('input[placeholder="Add a new todo..."]', "Buy groceries");
    await page.click('button:has-text("Add")');

    // Verify todo appears
    await expect(page.locator("text=Buy groceries")).toBeVisible();

    // Toggle todo complete
    await page.click('input[type="checkbox"]');

    // Verify strikethrough
    const todoText = page.locator("text=Buy groceries");
    await expect(todoText).toHaveCSS("text-decoration", "line-through");

    // Delete todo
    await page.click('button:has-text("Delete")');

    // Verify todo removed
    await expect(page.locator("text=Buy groceries")).not.toBeVisible();
  });

  test("should persist todos across reload", async ({ page }) => {
    await page.goto("http://localhost:3001");

    // Login and add todo
    await page.fill('input[type="email"]', "test@test.com");
    await page.fill('input[type="password"]', "password");
    await page.click('button:has-text("Login")');

    await page.fill('input[placeholder="Add a new todo..."]', "Persist test");
    await page.click('button:has-text("Add")');

    // Reload page
    await page.reload();

    // Verify todo still there
    await expect(page.locator("text=Persist test")).toBeVisible();
  });
});
```

## Running Tests

### Backend Tests

```bash
# Run all tests
npm test

# Run specific test file
npm test __tests__/services/userService.test.js

# Run with coverage
npm test -- --coverage

# Watch mode (rerun on file change)
npm test -- --watch
```

### Frontend Tests

```bash
# Vitest
npm run test

# With coverage
npm run test --coverage

# Watch mode
npm run test --watch
```

### E2E Tests

```bash
# Playwright
npm run test:e2e

# Headed mode (see browser)
npm run test:e2e -- --headed

# Debug mode
npm run test:e2e -- --debug
```

## Mocking Patterns

### Mock External Services

```javascript
jest.mock("../services/emailService", () => ({
  sendWelcome: jest.fn().mockResolvedValue(true),
}));
```

### Mock Database

```javascript
jest.mock("../db", () => ({
  query: jest.fn(),
}));

const { query } = require("../db");
query.mockResolvedValue([{ id: 1, name: "Test" }]);
```

### Mock API Responses

```javascript
jest.mock('../services/apiClient');
apiClient.get.mockResolvedValue({ data: [...] });
apiClient.post.mockRejectedValue(new Error('API error'));
```

## Test Best Practices

✅ **DO**

- Write tests for critical business logic
- Test error scenarios, not just happy path
- Use meaningful test descriptions
- Mock external dependencies
- Keep tests isolated (no state between tests)
- Use beforeEach/afterEach for setup/cleanup
- Aim for >80% code coverage on critical paths
- Test user interactions, not implementation details

❌ **DON'T**

- Test framework internals (React, Express)
- Write tests that depend on execution order
- Mock everything (mock only what's needed)
- Test UI pixel-perfect rendering
- Ignore error scenarios
- Skip E2E tests for critical flows

---

Return to [Fullstack Development Skill](../SKILL.md)
