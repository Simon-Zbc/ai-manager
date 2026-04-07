# TODO App Starter

Complete fullstack TODO application example using Express + React + PostgreSQL.

## Quick Start Project Structure

```
todo-app/
├── backend/
│   ├── src/
│   │   ├── app.js              # Express setup
│   │   ├── routes/
│   │   │   ├── auth.js         # Login/register
│   │   │   └── todos.js        # CRUD todos
│   │   ├── controllers/
│   │   │   ├── authController.js
│   │   │   └── todoController.js
│   │   ├── services/
│   │   │   ├── userService.js
│   │   │   └── todoService.js
│   │   ├── middleware/
│   │   │   ├── auth.js
│   │   │   └── errorHandler.js
│   │   ├── models/
│   │   │   ├── UserRepository.js
│   │   │   └── TodoRepository.js
│   │   └── db.js               # Database setup
│   ├── .env.example
│   └── package.json
│
├── frontend/
│   ├── src/
│   │   ├── App.jsx
│   │   ├── pages/
│   │   ├── components/
│   │   ├── hooks/
│   │   ├── services/
│   │   └── styles/
│   └── package.json
│
└── docker-compose.yml
```

## API Endpoints

```
POST   /api/auth/register       # Create account
POST   /api/auth/login          # Login
POST   /api/todos               # Create todo
GET    /api/todos               # List todos (authenticated)
PUT    /api/todos/:id           # Update todo
DELETE /api/todos/:id           # Delete todo
```

## Backend Setup

### 1. Database Schema

```sql
-- users table
CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  email VARCHAR(255) UNIQUE NOT NULL,
  password_hash VARCHAR(255) NOT NULL,
  name VARCHAR(255) NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- todos table
CREATE TABLE todos (
  id SERIAL PRIMARY KEY,
  user_id INTEGER NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  title VARCHAR(255) NOT NULL,
  description TEXT,
  completed BOOLEAN DEFAULT FALSE,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_todos_user_id ON todos(user_id);
```

### 2. Express App Structure

```javascript
// backend/src/app.js
const express = require("express");
const cors = require("cors");
const authRoutes = require("./routes/auth");
const todoRoutes = require("./routes/todos");
const { authMiddleware } = require("./middleware/auth");
const errorHandler = require("./middleware/errorHandler");

const app = express();

// Middleware
app.use(cors());
app.use(express.json());

// Routes
app.post("/api/auth/register", (req, res, next) =>
  require("./controllers/authController").register(req, res, next),
);
app.post("/api/auth/login", (req, res, next) =>
  require("./controllers/authController").login(req, res, next),
);

// Protected routes
app.use("/api/todos", authMiddleware, todoRoutes);

// Health check
app.get("/health", (req, res) => res.json({ status: "ok" }));

// Error handling
app.use(errorHandler);

module.exports = app;
```

### 3. Service Layer

```javascript
// backend/src/services/todoService.js
class TodoService {
  constructor(todoRepository) {
    this.todoRepository = todoRepository;
  }

  async createTodo(userId, { title, description }) {
    if (!title || title.trim() === "") {
      throw new Error("Title is required");
    }

    return await this.todoRepository.create({
      user_id: userId,
      title: title.trim(),
      description: description?.trim() || null,
      completed: false,
    });
  }

  async listTodos(userId, filters = {}) {
    const { completed } = filters;
    return await this.todoRepository.findByUserId(userId, completed);
  }

  async updateTodo(userId, todoId, data) {
    // Verify ownership
    const todo = await this.todoRepository.findById(todoId);
    if (todo.user_id !== userId) {
      throw new Error("Not authorized");
    }

    return await this.todoRepository.update(todoId, data);
  }

  async deleteTodo(userId, todoId) {
    // Verify ownership
    const todo = await this.todoRepository.findById(todoId);
    if (todo.user_id !== userId) {
      throw new Error("Not authorized");
    }

    return await this.todoRepository.delete(todoId);
  }
}

module.exports = TodoService;
```

### 4. Database Connection

```javascript
// backend/src/db.js
const { Pool } = require("pg");

const pool = new Pool({
  connectionString: process.env.DATABASE_URL,
});

async function query(text, params) {
  const start = Date.now();
  try {
    const result = await pool.query(text, params);
    console.log(`Query executed in ${Date.now() - start}ms`);
    return result.rows;
  } catch (error) {
    console.error("Database error:", error);
    throw error;
  }
}

module.exports = { query, pool };
```

## Frontend Setup

### 1. API Client Service

```javascript
// frontend/src/services/apiClient.js
import axios from "axios";

const apiClient = axios.create({
  baseURL: process.env.REACT_APP_API_URL || "http://localhost:3000",
});

// Add token to requests
apiClient.interceptors.request.use((config) => {
  const token = localStorage.getItem("token");
  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});

// Handle auth errors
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

### 2. Authentication Hook

```javascript
// frontend/src/hooks/useAuth.js
import { useState, useCallback } from "react";
import apiClient from "../services/apiClient";

export function useAuth() {
  const [user, setUser] = useState(() => {
    const stored = localStorage.getItem("user");
    return stored ? JSON.parse(stored) : null;
  });
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState(null);

  const login = useCallback(async (email, password) => {
    setLoading(true);
    setError(null);
    try {
      const { data } = await apiClient.post("/api/auth/login", {
        email,
        password,
      });
      localStorage.setItem("token", data.token);
      localStorage.setItem("user", JSON.stringify(data.user));
      setUser(data.user);
      return data.user;
    } catch (err) {
      const message = err.response?.data?.error || "Login failed";
      setError(message);
      throw new Error(message);
    } finally {
      setLoading(false);
    }
  }, []);

  const register = useCallback(async (email, password, name) => {
    setLoading(true);
    setError(null);
    try {
      const { data } = await apiClient.post("/api/auth/register", {
        email,
        password,
        name,
      });
      localStorage.setItem("token", data.token);
      localStorage.setItem("user", JSON.stringify(data.user));
      setUser(data.user);
      return data.user;
    } catch (err) {
      const message = err.response?.data?.error || "Registration failed";
      setError(message);
      throw new Error(message);
    } finally {
      setLoading(false);
    }
  }, []);

  const logout = useCallback(() => {
    localStorage.removeItem("token");
    localStorage.removeItem("user");
    setUser(null);
  }, []);

  return { user, loading, error, login, register, logout };
}
```

### 3. TODO List Component

```javascript
// frontend/src/components/TodoList.jsx
import { useEffect, useState } from "react";
import apiClient from "../services/apiClient";

function TodoList() {
  const [todos, setTodos] = useState([]);
  const [newTitle, setNewTitle] = useState("");
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  // Fetch todos on mount
  useEffect(() => {
    fetchTodos();
  }, []);

  const fetchTodos = async () => {
    try {
      setLoading(true);
      const { data } = await apiClient.get("/api/todos");
      setTodos(data);
    } catch (err) {
      setError("Failed to fetch todos");
    } finally {
      setLoading(false);
    }
  };

  const addTodo = async (e) => {
    e.preventDefault();
    if (!newTitle.trim()) return;

    try {
      const { data } = await apiClient.post("/api/todos", {
        title: newTitle,
      });
      setTodos([...todos, data]);
      setNewTitle("");
    } catch (err) {
      setError("Failed to create todo");
    }
  };

  const toggleTodo = async (id, completed) => {
    try {
      const { data } = await apiClient.put(`/api/todos/${id}`, {
        completed: !completed,
      });
      setTodos(todos.map((t) => (t.id === id ? data : t)));
    } catch (err) {
      setError("Failed to update todo");
    }
  };

  const deleteTodo = async (id) => {
    try {
      await apiClient.delete(`/api/todos/${id}`);
      setTodos(todos.filter((t) => t.id !== id));
    } catch (err) {
      setError("Failed to delete todo");
    }
  };

  if (loading) return <div>Loading...</div>;

  return (
    <div className="todo-list">
      {error && <p style={{ color: "red" }}>{error}</p>}

      <form onSubmit={addTodo}>
        <input
          value={newTitle}
          onChange={(e) => setNewTitle(e.target.value)}
          placeholder="Add a new todo..."
          required
        />
        <button type="submit">Add</button>
      </form>

      <ul>
        {todos.map((todo) => (
          <li key={todo.id}>
            <input
              type="checkbox"
              checked={todo.completed}
              onChange={() => toggleTodo(todo.id, todo.completed)}
            />
            <span
              style={{
                textDecoration: todo.completed ? "line-through" : "none",
              }}
            >
              {todo.title}
            </span>
            <button onClick={() => deleteTodo(todo.id)}>Delete</button>
          </li>
        ))}
      </ul>
    </div>
  );
}

export default TodoList;
```

## Docker Compose for Development

```yaml
# docker-compose.yml
version: "3"
services:
  db:
    image: postgres:15
    environment:
      POSTGRES_DB: todoapp
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
    ports:
      - "5432:5432"
    volumes:
      - ./init.sql:/docker-entrypoint-initdb.d/init.sql

  backend:
    build: ./backend
    ports:
      - "3000:3000"
    environment:
      DATABASE_URL: postgresql://postgres:postgres@db:5432/todoapp
      NODE_ENV: development
    depends_on:
      - db

  frontend:
    build: ./frontend
    ports:
      - "3001:3001"
    environment:
      REACT_APP_API_URL: http://localhost:3000
    depends_on:
      - backend
```

## Environment Files

```bash
# backend/.env.example
DATABASE_URL=postgresql://user:password@localhost:5432/todoapp
NODE_ENV=development
JWT_SECRET=your-secret-key
PORT=3000
FRONTEND_URL=http://localhost:3001
```

```bash
# frontend/.env.example
REACT_APP_API_URL=http://localhost:3000
```

## Running the App

```bash
# Start all services
docker-compose up

# Or run locally:
# Terminal 1: Backend
cd backend
npm install
npm start

# Terminal 2: Frontend
cd frontend
npm install
npm start

# Backend runs on http://localhost:3000
# Frontend runs on http://localhost:3001
```

## Next Steps to Enhance

- [ ] Add filters (all, completed, active)
- [ ] Add due dates and reminders
- [ ] Add todo categories/tags
- [ ] Real-time updates with WebSocket
- [ ] Email notifications
- [ ] Dark mode theme
- [ ] Mobile app with React Native
- [ ] Share todos with other users
- [ ] Recurring todos
- [ ] Subtasks/checklist items

---

Return to [Fullstack Development Skill](../SKILL.md)
