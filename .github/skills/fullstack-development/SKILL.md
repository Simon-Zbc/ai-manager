---
name: fullstack-development
description: "Comprehensive fullstack application development guide covering backend architecture, service layer design, API integration, authentication, realtime features, and production hardening. Use when: developing fullstack apps, designing REST APIs, scaffolding backend services, building TODO/CRUD/realtime/chat apps with Express+React, Next.js API, Node.js, Python, Go, .NET backends, implementing error handling, managing authentication & config, setting up API clients, implementing websockets/SSE, and hardening for production."
user-invocable: true
disable-model-invocation: false
---

# Fullstack Application Development

A complete workflow for building production-ready fullstack applications with proper architecture, service layer design, API patterns, authentication, and deployment readiness.

## When to Use This Skill

✅ **Definitely use when:**

- Building new fullstack applications (frontend + backend)
- Designing REST or GraphQL API architecture
- Setting up backend services and scaffolding
- Creating TODO, CRUD, realtime, or chat applications
- Implementing service layers and business logic
- Designing authentication and authorization flows
- Adding realtime features (WebSocket/SSE)
- Preparing applications for production deployment
- Integrating frontend and backend systems

❌ **Do NOT use when:**

- Working on pure frontend UI only (use Frontend Developer agent)
- Styling/CSS-only work
- Database schema design only (without service/API layers)
- Unrelated to fullstack integration

## Supported Tech Stacks

### Frontend

- React, Vue.js, Angular, Next.js, Nuxt, Svelte

### Backend Frameworks

- **Node.js**: Express.js, Next.js API Routes, NestJS
- **Python**: FastAPI, Flask, Django
- **Go**: Gin, Echo
- **.NET/C#**: ASP.NET Core
- **Others**: Java, Ruby on Rails

### Databases

- PostgreSQL, MySQL, MongoDB, Cosmos DB, SQLite
- Redis for caching

## Core Workflow

### Phase 1: Architecture & Planning

1. **Define Requirements**
   - Feature list and user flows
   - Performance targets (response time, throughput)
   - Scale expectations (users, requests/sec)
   - Security & compliance needs

2. **Design System Architecture**
   - See [Architecture Patterns](./references/architecture-patterns.md)
   - Frontend-backend separation & API contracts
   - Database design and relationships
   - Authentication strategy (JWT, OAuth, Session)
   - Error handling and validation approach

3. **Plan Service Layer**
   - See [Service Layer Patterns](./references/service-layer.md)
   - Business logic boundaries
   - Data access patterns
   - External service integrations

4. **Design Data Flow**
   - Request/response contracts
   - Error scenarios and edge cases
   - Real-time update patterns (if needed)

### Phase 2: Backend Development

1. **Setup Project Structure**

   ```
   backend/
   ├── src/
   │   ├── routes/        # API endpoints
   │   ├── controllers/   # Request handlers
   │   ├── services/      # Business logic
   │   ├── models/        # Database models/schemas
   │   ├── middleware/    # Auth, validation, logging
   │   ├── utils/         # Helpers, converters
   │   ├── config/        # Configuration, env vars
   │   └── db/            # Database setup
   ├── tests/             # Test suites
   ├── .env              # Environment variables (not committed)
   ├── .env.example      # Template env file
   └── package.json      # Dependencies
   ```

2. **Implement Service Layer**
   - Service classes for business logic
   - Database models and repositories
   - Validation and error handling
   - Refer to [Service Layer Patterns](./references/service-layer.md)

3. **Implement Authentication**
   - User model with password hashing (bcrypt)
   - JWT token generation and validation
   - Middleware for protecting routes
   - Refer to [Authentication Patterns](./references/auth-patterns.md)

4. **Create REST API**
   - Standard REST endpoints (GET, POST, PUT, DELETE)
   - Proper HTTP status codes
   - Request validation
   - Response formatting
   - Error handling with consistent error responses

5. **Implement Error Handling**
   - Custom error classes
   - Global error middleware
   - Logging for debugging
   - See [Error Handling Patterns](./references/error-handling.md)

### Phase 3: Frontend-Backend Integration

1. **Setup API Client**
   - HTTP client (Axios, Fetch, React Query, SWR)
   - Base URL configuration
   - Request interceptors for auth headers
   - Error handling and retry logic

2. **Implement Authentication Flow**
   - Login/signup forms
   - Token storage and management
   - Auto-logout on token expiration
   - Protected routes

3. **Integrate API Calls**
   - Data fetching in components/pages
   - Loading, error, and success states
   - Caching strategies
   - Request deduplication

4. **Handle File Uploads**
   - Form multipart/form-data setup
   - File validation and limits
   - Progress tracking
   - See [File Upload Patterns](./references/file-uploads.md)

### Phase 4: Advanced Features

1. **Real-time Data**
   - WebSocket setup (Socket.IO, ws)
   - Server-sent events (SSE)
   - Event subscriptions and unsubscriptions
   - See [Realtime Patterns](./references/realtime.md)

2. **Notifications**
   - Email notifications
   - SMS via third-party services
   - In-app real-time notifications

3. **File Management**
   - Cloud storage (AWS S3, Azure Blob)
   - CDN integration for static assets
   - Image optimization and compression

### Phase 5: Testing & Quality

1. **Backend Testing**
   - Unit tests for services
   - Integration tests for API endpoints
   - Database seeding and cleanup
   - Mock external services

2. **Frontend Testing**
   - Component unit tests
   - API integration tests
   - E2E tests for critical user flows

3. **Performance Testing**
   - Load testing
   - Database query analysis
   - API response time profiling

### Phase 6: Production Hardening

1. **Security**
   - Environment variable management
   - Input validation and sanitization
   - SQL injection prevention (use parameterized queries)
   - CORS configuration
   - Rate limiting
   - See [Security Hardening Checklist](./references/hardening-checklist.md)

2. **Monitoring & Logging**
   - Centralized logging
   - Error tracking (Sentry, DataDog)
   - Performance monitoring (APM)
   - Health check endpoints

3. **Deployment**
   - Docker containerization
   - Environment-specific configurations
   - Database migrations
   - Rolling deployment strategy

## Common Application Patterns

### 1. Simple TODO App

**Tech Stack**: React + Express + PostgreSQL

- User authentication
- CRUD operations on todos
- Basic filters (all, active, completed)
- Real-time updates (optional)

See starter template: [todo-app template](./templates/todo-app-starter.md)

### 2. CRUD Application

**Tech Stack**: React + Node.js/Python + Database

- Create, read, update, delete resources
- Pagination and filtering
- Search functionality
- File attachments
- Audit trails (created/updated timestamps, user tracking)

### 3. Real-time Chat App

**Tech Stack**: React + Node.js + WebSocket + MongoDB

- User authentication
- Message persistence
- Real-time message delivery (WebSocket)
- Typing indicators
- Message history
- Notifications

See [Realtime Patterns](./references/realtime.md)

### 4. Analytics Dashboard

**Tech Stack**: Next.js/React + Node.js + TimeSeries Database

- Data aggregation and transformations
- Caching (Redis) for fast queries
- Real-time data updates
- Export functionality (CSV, PDF)
- Performance optimization for large datasets

## Key Design Principles

1. **Separation of Concerns**: Clean boundaries between frontend, API, services, and database
2. **Single Responsibility**: Each function/class has one reason to change
3. **DRY (Don't Repeat Yourself)**: Reusable components, utilities, and patterns
4. **Error Handling First**: Plan for failures before implementation
5. **Performance from Day One**: Cache strategically, avoid N+1 queries, optimize queries
6. **Security by Default**: Validate all inputs, authenticate all endpoints, encrypt sensitive data
7. **Testability**: Write testable code from start; design for isolation
8. **Observability**: Log important events, track metrics, monitor in production

## Anti-Patterns to Avoid

- ❌ Frontend directly accessing database (use APIs)
- ❌ No input validation or error handling
- ❌ Hard-coded API URLs in frontend
- ❌ Credentials in code or .env in version control
- ❌ No authentication on backend endpoints
- ❌ Synchronous file I/O or heavy operations in request handlers
- ❌ N+1 database queries (use eager loading, batch queries)
- ❌ No pagination on list endpoints
- ❌ Inconsistent error response formats
- ❌ No rate limiting on APIs
- ❌ Secrets and passwords logged in output

## Project Structure Template

```
fullstack-app/
├── frontend/
│   ├── src/
│   │   ├── components/        # UI components
│   │   ├── pages/             # Page routes
│   │   ├── hooks/             # Custom React hooks
│   │   ├── services/          # API client service
│   │   ├── store/             # State management
│   │   ├── types/             # TypeScript types
│   │   └── App.jsx            # Entry point
│   └── package.json
│
├── backend/
│   ├── src/
│   │   ├── routes/            # API route definitions
│   │   ├── controllers/       # Request handlers
│   │   ├── services/          # Business logic
│   │   ├── models/            # Database schemas
│   │   ├── middleware/        # Auth, validation, etc.
│   │   ├── utils/             # Helpers
│   │   ├── config/            # Configuration
│   │   └── app.js             # Express app setup
│   ├── tests/                 # Test files
│   ├── migrations/            # Database migrations
│   ├── seeds/                 # Test data seeding
│   ├── .env.example           # Environment template
│   └── package.json
│
├── docker-compose.yml         # Local development environment
├── .gitignore                 # Version control exclusions
└── README.md                  # Project documentation
```

## Success Criteria

✅ **Architecture Health**

- Clear separation between frontend and backend
- Modular, testable code
- Consistent API design
- Proper error handling throughout

✅ **Security**

- No credentials in code
- Input validation on all endpoints
- Proper authentication and authorization
- CORS properly configured
- Rate limiting on APIs

✅ **Performance**

- API response times <200ms for typical queries
- No N+1 database queries
- Frontend bundle <250KB (gzipped)
- Database queries optimized with proper indexes

✅ **Reliability**

- > 85% test coverage
- Graceful error handling and recovery
- Monitoring and alerting in place
- Clear deployment process

✅ **Developer Experience**

- Clear documentation
- Easy local setup
- Consistent code style
- Reusable components and patterns

## Reference Materials

- [Architecture Patterns](./references/architecture-patterns.md) - System design and topology
- [Service Layer Patterns](./references/service-layer.md) - Business logic organization
- [Authentication Patterns](./references/auth-patterns.md) - Secure user authentication
- [Error Handling Patterns](./references/error-handling.md) - Consistent error responses
- [Real-time Patterns](./references/realtime.md) - WebSocket and SSE implementation
- [File Upload Patterns](./references/file-uploads.md) - Handling file uploads
- [Security Hardening Checklist](./references/hardening-checklist.md) - Production readiness
- [Testing Strategies](./references/testing.md) - Comprehensive test plans

## Next Steps

1. Choose your tech stack from supported options
2. Design your system architecture using [Architecture Patterns](./references/architecture-patterns.md)
3. Implement service layer following [Service Layer Patterns](./references/service-layer.md)
4. Setup authentication using [Authentication Patterns](./references/auth-patterns.md)
5. Implement REST API with proper error handling
6. Integrate frontend with API
7. Add tests and quality checks
8. Apply [Security Hardening Checklist](./references/hardening-checklist.md) before deployment

---

**Ready to build a production-quality fullstack application. Provide your requirements and I'll guide you through architecture, implementation, and deployment.**
