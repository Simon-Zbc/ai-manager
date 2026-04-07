# Authentication & Authorization Patterns

## JWT (JSON Web Token) Authentication

Most common for API-based applications, especially with frontend-backend separation.

### How JWT Works

```
1. User Login
   POST /api/auth/login
   { email: "user@test.com", password: "secret" }

   ↓

2. Backend validates credentials
   • Find user by email
   • Compare password hash
   • If valid, generate JWT

   ↓

3. Server returns JWT (don't store password!)
   {
     "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
     "user": { "id": 1, "email": "user@test.com" }
   }

   ↓

4. Frontend stores JWT in localStorage/secure cookie
   localStorage.setItem('token', token)

   ↓

5. Frontend sends JWT with every request
   Headers: { Authorization: "Bearer <token>" }

   ↓

6. Backend validates JWT on protected routes
   • Verify signature
   • Check expiration
   • Extract user info
   • Continue if valid
```

### Server-Side JWT Implementation (Express + Node.js)

```javascript
// config/jwt.js
const jwt = require("jsonwebtoken");

const JWT_SECRET = process.env.JWT_SECRET || "your-secret-key";
const JWT_EXPIRATION = "7d";

function generateToken(userId) {
  return jwt.sign({ userId }, JWT_SECRET, {
    expiresIn: JWT_EXPIRATION,
  });
}

function verifyToken(token) {
  try {
    return jwt.verify(token, JWT_SECRET);
  } catch (error) {
    throw new Error("Invalid or expired token");
  }
}

module.exports = { generateToken, verifyToken };
```

### Auth Middleware (Express)

```javascript
// middleware/auth.js
const { verifyToken } = require("../config/jwt");

function authMiddleware(req, res, next) {
  try {
    // Extract token from Authorization header
    const authHeader = req.headers.authorization;
    if (!authHeader || !authHeader.startsWith("Bearer ")) {
      return res.status(401).json({ error: "Missing or invalid token" });
    }

    const token = authHeader.substring(7); // Remove "Bearer "
    const decoded = verifyToken(token);

    // Attach user info to request
    req.user = { id: decoded.userId };
    next();
  } catch (error) {
    res.status(401).json({ error: error.message });
  }
}

// Optional: Admin-only middleware
function adminMiddleware(req, res, next) {
  if (req.user?.role !== "admin") {
    return res.status(403).json({ error: "Admin access required" });
  }
  next();
}

module.exports = { authMiddleware, adminMiddleware };
```

### Login Endpoint

```javascript
// controllers/authController.js
const { generateToken } = require("../config/jwt");
const bcrypt = require("bcrypt");

class AuthController {
  constructor(userService) {
    this.userService = userService;
  }

  async login(req, res, next) {
    try {
      const { email, password } = req.body;

      // Validate input
      if (!email || !password) {
        return res.status(400).json({ error: "Email and password required" });
      }

      // Authenticate user
      const user = await this.userService.authenticate(email, password);

      // Generate token
      const token = generateToken(user.id);

      // Return token and user info
      res.json({
        token,
        user: {
          id: user.id,
          email: user.email,
          name: user.name,
        },
      });
    } catch (error) {
      next(error);
    }
  }

  async register(req, res, next) {
    try {
      const { email, password, name } = req.body;

      // Validate input
      if (!email || !password || !name) {
        return res.status(400).json({ error: "All fields required" });
      }

      // Register user
      const user = await this.userService.registerUser(email, password, name);

      // Generate token (auto-login after signup)
      const token = generateToken(user.id);

      res.status(201).json({
        token,
        user: {
          id: user.id,
          email: user.email,
          name: user.name,
        },
      });
    } catch (error) {
      next(error);
    }
  }
}

module.exports = AuthController;
```

### Protected Routes

```javascript
// routes/users.js
const express = require("express");
const { authMiddleware, adminMiddleware } = require("../middleware/auth");
const userController = require("../controllers/userController");

const router = express.Router();

// Protected route: requires authentication
router.get("/:id", authMiddleware, (req, res, next) =>
  userController.getProfile(req, res, next),
);

// Admin-only route
router.get("/", authMiddleware, adminMiddleware, (req, res, next) =>
  userController.listUsers(req, res, next),
);

// Public routes (no auth needed)
router.post("/login", (req, res, next) => authController.login(req, res, next));

module.exports = router;
```

## Frontend JWT Integration (React)

### API Client Helper

```javascript
// services/apiClient.js
import axios from "axios";

const apiClient = axios.create({
  baseURL: process.env.REACT_APP_API_URL || "http://localhost:3000",
});

// Add token to every request
apiClient.interceptors.request.use((config) => {
  const token = localStorage.getItem("token");
  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});

// Handle 401 responses (token expired)
apiClient.interceptors.response.use(
  (response) => response,
  (error) => {
    if (error.response?.status === 401) {
      localStorage.removeItem("token");
      window.location.href = "/login";
    }
    return Promise.reject(error);
  },
);

export default apiClient;
```

### useAuth Hook

```javascript
// hooks/useAuth.js
import { useState, useContext, createContext } from "react";
import apiClient from "../services/apiClient";

const AuthContext = createContext();

export function useAuth() {
  return useContext(AuthContext);
}

export function AuthProvider({ children }) {
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState(null);

  const login = async (email, password) => {
    setLoading(true);
    setError(null);
    try {
      const { data } = await apiClient.post("/api/auth/login", {
        email,
        password,
      });
      localStorage.setItem("token", data.token);
      setUser(data.user);
      return data.user;
    } catch (err) {
      setError(err.response?.data?.error || "Login failed");
      throw err;
    } finally {
      setLoading(false);
    }
  };

  const logout = () => {
    localStorage.removeItem("token");
    setUser(null);
  };

  return (
    <AuthContext.Provider value={{ user, login, logout, loading, error }}>
      {children}
    </AuthContext.Provider>
  );
}
```

### Protected Route Component

```javascript
// components/ProtectedRoute.jsx
import { Navigate } from "react-router-dom";
import { useAuth } from "../hooks/useAuth";

export function ProtectedRoute({ children }) {
  const { user, loading } = useAuth();

  if (loading) {
    return <div>Loading...</div>;
  }

  if (!user) {
    return <Navigate to="/login" replace />;
  }

  return children;
}
```

### Login Component

```javascript
// pages/LoginPage.jsx
import { useState } from "react";
import { useNavigate } from "react-router-dom";
import { useAuth } from "../hooks/useAuth";

function LoginPage() {
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");
  const { login, error } = useAuth();
  const navigate = useNavigate();

  const handleSubmit = async (e) => {
    e.preventDefault();
    try {
      await login(email, password);
      navigate("/dashboard");
    } catch (err) {
      // Error is handled by useAuth
    }
  };

  return (
    <form onSubmit={handleSubmit}>
      <input
        type="email"
        value={email}
        onChange={(e) => setEmail(e.target.value)}
        placeholder="Email"
        required
      />
      <input
        type="password"
        value={password}
        onChange={(e) => setPassword(e.target.value)}
        placeholder="Password"
        required
      />
      {error && <p style={{ color: "red" }}>{error}</p>}
      <button type="submit">Login</button>
    </form>
  );
}
```

## OAuth 2.0 (Third-Party Login)

For Google, GitHub, Microsoft logins:

```javascript
// Backend: Handle OAuth callback
app.post("/api/auth/oauth-callback", async (req, res) => {
  const { idToken } = req.body; // Token from frontend

  try {
    // Verify token with OAuth provider
    const decoded = await verifyGoogleToken(idToken);
    const { email, name } = decoded;

    // Find or create user
    let user = await userRepository.findByEmail(email);
    if (!user) {
      user = await userRepository.create({
        email,
        name,
        provider: "google",
      });
    }

    // Generate JWT
    const token = generateToken(user.id);
    res.json({ token, user });
  } catch (error) {
    res.status(401).json({ error: "OAuth verification failed" });
  }
});

// Frontend: Send token after OAuth login
const handleGoogleLogin = async (response) => {
  const { data } = await apiClient.post("/api/auth/oauth-callback", {
    idToken: response.credential,
  });
  localStorage.setItem("token", data.token);
};
```

## Security Best Practices

✅ **DO**

- Hash passwords with bcrypt (never store plain passwords)
- Use HTTPS only (encrypt tokens in transit)
- Set short token expiration (15 min - 1 hour)
- Refresh tokens stored securely on backend
- Validate all inputs on backend
- Use strong JWT secret (use environment variable)
- SameSite cookie attribute if using cookies

❌ **DON'T**

- Store passwords in plain text
- Send tokens in URLs
- Store tokens in plain localStorage if sensitive data (use httpOnly cookies)
- Use weak secrets
- Trust frontend validation alone
- Mix authentication methods without care
- Log tokens or passwords

---

Return to [Fullstack Development Skill](../SKILL.md)
