---
---

# Architecture Code Review Checklist

For reviewing code structure, design patterns, and system design.

## Single Responsibility Principle

- [ ] Each function has one reason to change
- [ ] Classes don't do too many things
- [ ] Separation of concerns clear (UI, logic, data)
- [ ] Utility functions focused and generic
- [ ] Service layer separate from HTTP routing

## Abstraction & Encapsulation

- [ ] Appropriate abstractions used (not under/over-engineered)
- [ ] Implementation details hidden behind interfaces
- [ ] Dependencies injected (testable)
- [ ] Public vs private visibility correct
- [ ] No tight coupling between modules

## Design Patterns

- [ ] Established patterns used where applicable
- [ ] No reinventing the wheel (use known solutions)
- [ ] Pattern used correctly (no anti-patterns)
- [ ] Design patterns documented if not obvious

## Code Reusability

- [ ] No copy-paste code (DRY principle)
- [ ] Common functionality extracted to utilities
- [ ] Shared components used across codebase
- [ ] Helper functions generic enough to reuse

## Configuration & Constants

- [ ] Magic numbers/strings extracted to named constants
- [ ] Configuration centralized (not scattered)
- [ ] Environment-specific config handled correctly
- [ ] Configuration documented

## Error Handling Architecture

- [ ] Error handling strategy consistent
- [ ] Custom exception layers appropriate (not all generic)
- [ ] Error recovery paths designed
- [ ] Errors propagated/logged appropriately
- [ ] No silent failures

## API Design

- [ ] REST endpoints semantic (proper HTTP verbs)
- [ ] Response format consistent
- [ ] Versioning strategy clear (if needed)
- [ ] Error responses standardized
- [ ] Pagination/filtering consistent

## Database Schema

- [ ] Schema normalized appropriately (not over-normalized)
- [ ] Relationships clear and enforced
- [ ] Data types chosen correctly
- [ ] Indexes designed for query patterns
- [ ] Nullable fields justified

## Logging & Observability

- [ ] Sufficient logging for debugging
- [ ] Structured logging (JSON, not ad-hoc)
- [ ] Log levels used appropriately
- [ ] Sensitive data not logged
- [ ] Performance metrics collected

## Event Handling

- [ ] Event-driven parts clearly designed
- [ ] Event subscriptions managed (cleanup)
- [ ] Event dependencies clear
- [ ] Circular event dependencies avoided

## Testing Architecture

- [ ] Unit tests isolated and fast
- [ ] Integration tests comprehensive
- [ ] E2E tests cover critical paths
- [ ] Test doubles (mocks, stubs) appropriate
- [ ] Test fixtures reusable and maintainable

## Documentation & Comments

- [ ] Complex logic explained (not just _what_, but _why_)
- [ ] Architectural decisions documented
- [ ] Public APIs documented
- [ ] Assumptions documented
- [ ] Important gotchas noted

## Consistency

- [ ] Naming conventions followed (camelCase, snake_case, etc.)
- [ ] File structure mirrors architecture
- [ ] Similar problems solved similarly
- [ ] Indentation/formatting consistent
- [ ] Code style aligns with team standards

## Maintenance & Evolution

- [ ] Code can be changed without cascading effects
- [ ] Adding features doesn't require rewriting existing code
- [ ] Deprecations handled gracefully
- [ ] Backwards compatibility considered
- [ ] Technical debt tracked and communicated

---

Return to [Code Review Skill](../SKILL.md)
