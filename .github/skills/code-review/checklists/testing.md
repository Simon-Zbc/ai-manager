---
---

# Testing Code Review Checklist

Ensure code has appropriate test coverage and test quality.

## Test Coverage

- [ ] Critical business logic tested
- [ ] Error scenarios covered
- [ ] Edge cases included
- [ ] Coverage metrics >80% for critical paths
- [ ] No testing of framework internals

## Unit Tests

- [ ] Tests are isolated (no inter-test dependencies)
- [ ] Tests run in any order
- [ ] Tests are fast (<100ms each)
- [ ] Mocks/stubs appropriate (not mocking too much)
- [ ] Test names describe what they test
- [ ] Single assertion or logical group
- [ ] Arrange-Act-Assert structure clear

## Integration Tests

- [ ] Real dependencies used (DB, external services mocked)
- [ ] Full flow tested (request → response)
- [ ] Database state properly set up and torn down
- [ ] Tests independent (one's failure doesn't affect others)
- [ ] Timeout handling tested

## Mocking & Test Doubles

- [ ] Mocks used for external services/APIs
- [ ] Stubs simulate external behavior
- [ ] Spies verify interactions
- [ ] Not over-mocking (tests too isolated)
- [ ] Mock behavior realistic

## Error Scenarios

- [ ] Network timeouts tested
- [ ] Database connection failures handled
- [ ] Invalid input tested
- [ ] Permissions denied scenarios tested
- [ ] Resource limits tested (e.g., null values)

## Frontend Tests

- [ ] Component renders correctly
- [ ] User interactions work (clicks, typing)
- [ ] Props passed correctly
- [ ] State changes reflected in UI
- [ ] Accessibility tested (ARIA, keyboard nav)

## Fixtures & Factories

- [ ] Test data clearly defined
- [ ] Data generators reusable
- [ ] Factories provide realistic data
- [ ] Seed data appropriate

## Assertions

- [ ] Assertions are clear and specific
- [ ] Error messages helpful when test fails
- [ ] Not over-asserting (every line of code)
- [ ] Business-level assertions (not implementation)

## Test Maintainability

- [ ] Tests are easy to understand
- [ ] Test code follows same standards as production code
- [ ] Utilities extracted for common test patterns
- [ ] Test code DRY (no duplication)
- [ ] Tests updated when requirements change

## Performance Testing

- [ ] Load testing for critical endpoints
- [ ] Memory leak tests for long-running operations
- [ ] Stress tests for limits
- [ ] Performance benchmarks set and tracked

## Flaky Test Prevention

- [ ] Tests don't depend on timing (no sleep-based tests)
- [ ] Tests don't depend on global state
- [ ] Random data in tests makes them fail consistently (not flaky)
- [ ] Platform-specific issues handled

## Documentation

- [ ] Complex test logic explained
- [ ] Why a test exists documented (not just what)
- [ ] Test fixtures documented if non-obvious
- [ ] How to run tests documented
- [ ] New test patterns documented for team

---

Return to [Code Review Skill](../SKILL.md)
