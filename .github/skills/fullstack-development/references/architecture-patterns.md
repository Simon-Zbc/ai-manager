# Architecture Patterns for Fullstack Applications

## Monolithic Architecture (Simple Apps)

Ideal for: TODO app, CRUD app, small dashboards

```
┌─────────────────────────────────────────────────┐
│         Single Frontend Application             │
│         (React, Vue, Angular)                   │
└────────────────┬────────────────────────────────┘
                 │ HTTP/REST
                 ▼
┌─────────────────────────────────────────────────┐
│      Single Backend Server (Monolith)           │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐      │
│  │  Routes  │  │ Services │  │ Models   │      │
│  └──────────┘  └──────────┘  └──────────┘      │
└────────────────┬────────────────────────────────┘
                 │
                 ▼
         ┌──────────────┐
         │ Single       │
         │ Database     │
         │ (PostgreSQL) │
         └──────────────┘
```

**Anatomy of Backend Request:**

1. Request arrives at Route → Route handler/controller
2. Controller calls Service (business logic)
3. Service queries Model (database layer)
4. Response returned with data/error

## Microservices Architecture (Scaling)

For larger applications with independent services

```
Front-End
    ├─ React App
    └── API Gateway (manages routing & auth)
         ├─ User Service
         │  └─ User DB
         ├─ Product Service
         │  └─ Product DB
         ├─ Order Service
         │  └─ Order DB
         └─ Payment Service
            └─ Payment DB
```

## Real-time Architecture

For chat, notifications, live updates

```
┌─────────────────────────────────────────────────┐
│         Frontend (React)                        │
│     ┌──────────────────────┐                    │
│     │  WebSocket Client    │                    │
│     │  (Socket.IO/ws)      │                    │
│     └──────────┬───────────┘                    │
└─────────────────────────────────────────────────┘
                 │ Persistent Connection
                 ▼
┌─────────────────────────────────────────────────┐
│     Backend (Express + Socket.IO/ws)            │
│     ┌──────────────────────┐                    │
│     │ WebSocket Server     │ ◄─── HTTP Upgrade │
│     │ (Connection mgmt)    │                    │
│     └──────────┬───────────┘                    │
│              ┌─┴─────────────────────┐          │
│              ▼                       ▼          │
│     ┌──────────────┐     ┌──────────────┐      │
│     │  REST API    │     │  Message     │      │
│     │  (for setup) │     │  Broadcast   │      │
│     └──────────────┘     └──────────────┘      │
└────────────────┴────────────────────────────────┘
                 │
                 ▼
         ┌──────────────┐
         │ Database +   │
         │ Redis Cache  │
         └──────────────┘
```

## Frontend-Backend Communication

### Request Flow

```
Frontend Component
    │ User Action (click, submit)
    ▼
API Client (Axios/Fetch)
    │ Add auth token header
    │ Validate request data
    ▼
Backend GET /api/users (with token)
    │ Validate token (Auth Middleware)
    │ Verify permissions
    ▼
Controller/Route Handler
    │ Parse request body
    │ Validate input
    ▼
Service Layer (Business Logic)
    │ Query database
    │ Transform data
    ▼
Database Query
    │ Fetch records
    ▼
Response {data: [...], status: 200}
    │ Back to Frontend
    ▼
Frontend State Update & Render
```

### Error Flow

```
Frontend Request
    ▼
Backend Error Occurs
    │ e.g., invalid input, not found, server error
    ▼
Error Handler Middleware
    │ Log error
    │ Format error response
    ▼
Response {error: "message", status: 400/404/500}
    │
    ▼
Frontend Error Handling
    │ Show error to user
    │ Log for debugging
```

## Key Architectural Components

### 1. Frontend Layer (React/Vue/Angular)

- **Responsibility**: User interface, form handling, state management
- **Communicates**: Via REST API or GraphQL only
- **Does NOT**: Access database directly, handle business logic

### 2. API Layer (REST Endpoints)

- **Responsibility**: HTTP endpoints for CRUD operations
- **Communicates**: Frontend (input) and Service Layer (business logic)
- **Standards**: RESTful design, proper HTTP methods, status codes

### 3. Service Layer (Business Logic)

- **Responsibility**: Business rules, validation, data transformation
- **Communicates**: Controllers (above) and Models/Database (below)
- **Examples**: UserService, ProductService, OrderService

### 4. Data Access Layer (Models/Repositories)

- **Responsibility**: Database queries and persistence
- **Communicates**: Service layer above
- **Pattern**: Repository pattern isolates database from services

### 5. Middleware Stack

- **Authentication**: Verify user identity
- **Authorization**: Check permissions
- **Validation**: Validate request data
- **Logging**: Track requests and errors
- **Error Handling**: Catch and format errors

## Common Pattern: Express + React

```javascript
// Backend: Express app structure
app.js
├── POST /api/auth/login          → AuthController.login()    → UserService.authenticate()
├── GET  /api/users/:id           → UserController.getById()  → UserService.findById()
├── POST /api/users               → UserController.create()   → UserService.create()
├── PUT  /api/users/:id           → UserController.update()   → UserService.update()
├── DELETE /api/users/:id         → UserController.delete()   → UserService.delete()
└── Middleware: auth, errorHandler, validation

// Frontend: React component structure
App.jsx
├── pages/
│   ├── LoginPage.jsx
│   │   └── calls apiClient.post('/api/auth/login')
│   └── UserDetailsPage.jsx
│       ├── useEffect(() => fetchUser())
│       └── calls apiClient.get(`/api/users/${id}`)
└── services/
    └── apiClient.js
        ├── axios instance
        ├── baseURL config
        ├── interceptors (add token)
        └── error handling
```

## Development vs Production

### Development Setup (docker-compose)

```yaml
services:
  backend:
    build: ./backend
    ports: ["3000:3000"]
    environment:
      NODE_ENV: development
      DATABASE_URL: postgres://host.docker.internal:5432/myapp_dev

  frontend:
    build: ./frontend
    ports: ["3001:3001"]
    environment:
      REACT_APP_API_URL: http://localhost:3000

  database:
    image: postgres:15
    ports: ["5432:5432"]
    environment:
      POSTGRES_DB: myapp_dev
```

### Production Deployment

```
CloudFront/CDN
    ├─ Static Frontend (S3 hosted)
    └─
Load Balancer (health checks, SSL)
    │
    ├─ Backend Container 1
    ├─ Backend Container 2
    └─ Backend Container N
         │
         └─ RDS Database (managed, backed up)
```

## Technology Decision Matrix

| Requirement            | Solution                              |
| ---------------------- | ------------------------------------- |
| Simple CRUD app        | Express + React + PostgreSQL          |
| API-first architecture | Next.js API routes + React frontend   |
| Real-time features     | Node.js + Socket.IO + Redis           |
| High scale             | Microservices + message queue + CDN   |
| Serverless/minimal ops | Next.js on Vercel + Firebase/Supabase |
| Enterprise patterns    | NestJS + TypeORM + PostgreSQL         |

---

Return to [Fullstack Development Skill](../SKILL.md)
