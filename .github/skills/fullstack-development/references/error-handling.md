# Error Handling Patterns

## API Response Error Format

Consistent error format across all endpoints enables frontend error handling:

### Standard Error Response

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid input",
    "details": [
      { "field": "email", "message": "Email is required" },
      { "field": "password", "message": "Password must be 8+ characters" }
    ]
  }
}
```

### With Status Codes

```javascript
// Success
200 OK
201 CREATED
204 NO CONTENT (for DELETE)

// Client Errors
400 BAD REQUEST      (invalid input, malformed request)
401 UNAUTHORIZED     (missing/invalid token)
403 FORBIDDEN        (authenticated but no permission)
404 NOT FOUND        (resource doesn't exist)
409 CONFLICT         (duplicate email, primary key violation)
422 UNPROCESSABLE    (validation failed)
429 TOO MANY REQUESTS (rate limited)

// Server Errors
500 INTERNAL ERROR   (generic server error)
502 BAD GATEWAY      (upstream service down)
503 UNAVAILABLE      (maintenance mode, service overloaded)
```

## Express Global Error Handling

### Custom Error Classes

```javascript
// utils/errors.js
class AppError extends Error {
  constructor(message, statusCode, code = "INTERNAL_ERROR") {
    super(message);
    this.statusCode = statusCode;
    this.code = code;
  }
}

class ValidationError extends AppError {
  constructor(message, details = []) {
    super(message, 400, "VALIDATION_ERROR");
    this.details = details;
  }
}

class NotFoundError extends AppError {
  constructor(resource) {
    super(`${resource} not found`, 404, "NOT_FOUND");
  }
}

class DuplicateError extends AppError {
  constructor(field) {
    super(`${field} already exists`, 409, "DUPLICATE_ENTRY");
  }
}

class UnauthorizedError extends AppError {
  constructor(message = "Unauthorized") {
    super(message, 401, "UNAUTHORIZED");
  }
}

class ForbiddenError extends AppError {
  constructor(message = "Forbidden") {
    super(message, 403, "FORBIDDEN");
  }
}

module.exports = {
  AppError,
  ValidationError,
  NotFoundError,
  DuplicateError,
  UnauthorizedError,
  ForbiddenError,
};
```

### Global Error Handler Middleware

```javascript
// middleware/errorHandler.js
function errorHandler(err, req, res, next) {
  // Log error for debugging
  console.error("Error:", {
    timestamp: new Date().toISOString(),
    path: req.path,
    method: req.method,
    error: err.message,
    stack: err.stack,
  });

  // Default error response
  let statusCode = err.statusCode || 500;
  let errorResponse = {
    error: {
      code: err.code || "INTERNAL_ERROR",
      message: err.message || "Internal server error",
    },
  };

  // Include details if present (validation errors)
  if (err.details) {
    errorResponse.error.details = err.details;
  }

  // Don't expose sensitive error details in production
  if (process.env.NODE_ENV === "production" && statusCode === 500) {
    errorResponse.error.message = "Internal server error";
  }

  res.status(statusCode).json(errorResponse);
}

module.exports = errorHandler;
```

### Using Error Handlers in Controllers

```javascript
// controllers/userController.js
const {
  ValidationError,
  NotFoundError,
  DuplicateError,
} = require("../utils/errors");

async function createUser(req, res, next) {
  try {
    const { email, password, name } = req.body;

    // Validation
    if (!email || !password || !name) {
      throw new ValidationError(
        "Missing required fields",
        [
          !email && { field: "email", message: "Email required" },
          !password && { field: "password", message: "Password required" },
          !name && { field: "name", message: "Name required" },
        ].filter(Boolean),
      );
    }

    // Check if user exists
    const existing = await userService.findByEmail(email);
    if (existing) {
      throw new DuplicateError("Email");
    }

    // Create user
    const user = await userService.createUser(email, password, name);
    res.status(201).json(user);
  } catch (error) {
    next(error); // Pass to error handler middleware
  }
}

async function getUser(req, res, next) {
  try {
    const user = await userService.findById(req.params.id);
    if (!user) {
      throw new NotFoundError("User");
    }
    res.json(user);
  } catch (error) {
    next(error);
  }
}

module.exports = { createUser, getUser };
```

### Setup in Express App

```javascript
// app.js
const express = require("express");
const errorHandler = require("./middleware/errorHandler");
const routes = require("./routes"); // Your routes

const app = express();

app.use(express.json());
app.use("/api", routes);

// Error handling (MUST be last)
app.use(errorHandler);

app.listen(3000);
```

## Frontend Error Handling

### React Error Utils

```javascript
// utils/apiErrors.js
export function getErrorMessage(error) {
  if (error.response?.data?.error?.message) {
    return error.response.data.error.message;
  }
  return error.message || "An error occurred";
}

export function getValidationErrors(error) {
  return error.response?.data?.error?.details || [];
}

export function handleApiError(error, onError) {
  if (error.response?.status === 401) {
    // Handle auth error (redirect to login)
    localStorage.removeItem("token");
    window.location.href = "/login";
  } else if (error.response?.status === 403) {
    // Handle permission error
    onError?.("You do not have permission to perform this action");
  } else {
    onError?.(getErrorMessage(error));
  }
}
```

### React Hook with Error Handling

```javascript
// hooks/useFetch.js
import { useState, useEffect } from "react";
import apiClient from "../services/apiClient";

export function useFetch(url) {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    const fetchData = async () => {
      try {
        setLoading(true);
        const { data } = await apiClient.get(url);
        setData(data);
        setError(null);
      } catch (err) {
        setError({
          code: err.response?.data?.error?.code,
          message: getErrorMessage(err),
        });
        setData(null);
      } finally {
        setLoading(false);
      }
    };

    fetchData();
  }, [url]);

  return { data, loading, error };
}
```

### Component Using Hook

```javascript
// pages/UserList.jsx
import { useFetch } from "../hooks/useFetch";

function UserList() {
  const { data: users, loading, error } = useFetch("/api/users");

  if (loading) return <div>Loading users...</div>;

  if (error) {
    return (
      <div style={{ color: "red" }}>
        <h3>Error loading users</h3>
        <p>{error.message}</p>
        <button onClick={() => window.location.reload()}>Retry</button>
      </div>
    );
  }

  return (
    <ul>
      {users?.map((user) => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
}
```

## Handling Specific Scenarios

### Database Errors

```javascript
// Service layer wraps database errors
async function createUser(userData) {
  try {
    return await db("users").insert(userData);
  } catch (error) {
    if (error.code === "ER_DUP_ENTRY") {
      // MySQL duplicate key
      throw new DuplicateError("Email");
    }
    if (error.code === "23505") {
      // PostgreSQL unique constraint
      throw new DuplicateError("Email");
    }
    throw error;
  }
}
```

### External Service Errors

```javascript
// services/emailService.js
async function sendEmail(to, subject, body) {
  try {
    await emailProvider.send({
      to,
      subject,
      html: body,
    });
  } catch (error) {
    // Log but don't fail if email sending fails
    console.error("Email send failed:", error);
    // In production, you might queue for retry
    return { success: false, error: error.message };
  }
}
```

### Timeout Handling

```javascript
// utils/timeout.js
export function withTimeout(promise, ms) {
  return Promise.race([
    promise,
    new Promise((_, reject) =>
      setTimeout(() => reject(new Error("Request timeout")), ms),
    ),
  ]);
}

// Usage in controller
async function slowOperation(req, res, next) {
  try {
    const result = await withTimeout(expensiveQuery(), 5000);
    res.json(result);
  } catch (error) {
    next(new AppError("Request timeout", 408, "TIMEOUT"));
  }
}
```

## Logging & Monitoring

### Winston Logger (Node.js)

```javascript
// config/logger.js
const winston = require("winston");

const logger = winston.createLogger({
  level: process.env.LOG_LEVEL || "info",
  format: winston.format.json(),
  transports: [
    new winston.transports.File({ filename: "error.log", level: "error" }),
    new winston.transports.File({ filename: "combined.log" }),
  ],
});

if (process.env.NODE_ENV !== "production") {
  logger.add(
    new winston.transports.Console({
      format: winston.format.simple(),
    }),
  );
}

module.exports = logger;
```

### Error Tracking (Sentry)

```javascript
// middleware/sentry.js
const Sentry = require("@sentry/node");

Sentry.init({
  dsn: process.env.SENTRY_DSN,
  environment: process.env.NODE_ENV,
  tracesSampleRate: 0.1,
});

// Use in middleware
app.use(Sentry.Handlers.requestHandler());
app.use(Sentry.Handlers.errorHandler());
```

---

Return to [Fullstack Development Skill](../SKILL.md)
