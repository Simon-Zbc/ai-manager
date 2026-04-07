---
---

# Performance Code Review Checklist

Use this to identify performance bottlenecks and optimization opportunities.

## Database Queries

- [ ] No N+1 queries (eager load related data)
- [ ] Queries use appropriate indexes
- [ ] Select only needed columns (not `SELECT *`)
- [ ] Joins optimized and necessary
- [ ] Pagination implemented on list endpoints
- [ ] Database query times analyzed and logged
- [ ] Connection pooling configured
- [ ] Query results cached where appropriate

## Loops & Iterations

- [ ] No nested loops over large datasets (O(n²) detected?)
- [ ] Early exit/break when possible
- [ ] Unnecessary iterations removed
- [ ] Array/collection size known before loop
- [ ] No repeated lookups in loops (cache outside loop)

## Algorithms & Complexity

- [ ] Algorithm complexity understood (Big O analysis)
- [ ] Sorting used only when necessary
- [ ] Efficient data structures used (Set vs Array for lookups)
- [ ] Binary search instead of linear where applicable
- [ ] Memoization for expensive repeated calculations

## Memory

- [ ] No memory leaks (event listeners cleaned up)
- [ ] Objects/arrays garbage-collectible after use
- [ ] Large data structures created only when needed
- [ ] Circular references avoided
- [ ] Streaming used for large files (not loaded into memory)

## API Response Times

- [ ] Response times measured and logged
- [ ] Long-running operations made async
- [ ] Endpoints return data in <200ms typical case
- [ ] Timeouts set for external service calls
- [ ] Retries with backoff not hammering failing services

## Caching Strategy

- [ ] Cache headers set on HTTP responses
- [ ] Expensive computations cached (Redis, CDN)
- [ ] Cache invalidation strategy clear
- [ ] Cache keys include version/dependency info
- [ ] Cache TTL appropriate for data freshness

## File Handling

- [ ] Files streamed (not loaded entirely into memory)
- [ ] Large file uploads chunked
- [ ] Temporary files cleaned up
- [ ] File sizes validated before processing
- [ ] Compression used where applicable

## Bundle Size (Frontend)

- [ ] Unused imports removed
- [ ] Tree-shaking enabled in build
- [ ] Code splitting for large bundles
- [ ] Lazy loading for non-critical code
- [ ] Bundle size tracked and monitored

## Rendering (Frontend)

- [ ] Re-renders minimized (proper memo/useMemo)
- [ ] Key props correct in lists (stable keys)
- [ ] Heavy computations outside render
- [ ] Large lists virtualized/paginated
- [ ] Debounce/throttle on frequent events

## Concurrency & Parallelism

- [ ] Work parallelized where possible
- [ ] Thread pools sized appropriately
- [ ] Deadlocks avoided (lock ordering)
- [ ] Async operations don't block main thread
- [ ] Worker threads used for CPU-intensive work

## Network

- [ ] Requests batched where appropriate
- [ ] GraphQL queries optimized (no over-fetching)
- [ ] Compression enabled (gzip on responses)
- [ ] CDN used for static assets
- [ ] HTTP/2 or HTTP/3 configured
- [ ] Unnecessary API calls eliminated

---

Return to [Code Review Skill](../SKILL.md)
