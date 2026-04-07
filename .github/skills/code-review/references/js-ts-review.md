---
---

# JavaScript/TypeScript Code Review Guide

Language-specific patterns and best practices for JS/TS code.

## TypeScript Usage

✅ **Use TypeScript (Strict Mode)**

```typescript
// tsconfig.json
{
  "compilerOptions": {
    "strict": true,
    "noImplicitAny": true,
    "noImplicitThis": true,
    "strictNullChecks": true
  }
}

// Strict typing prevents runtime errors
function getUserAge(user: User): number {
  return user.age;  // TS error if age missing
}
```

❌ **Loose Typing**

```javascript
// No type checking - errors at runtime
function getUserAge(user) {
  return user.age; // undefined if user.age missing
}
```

**Why**: TypeScript catches errors at compile time, not runtime.

## Async/Await Over Promises

✅ **Use async/await**

```typescript
async function fetchUser(id: number): Promise<User> {
  try {
    const response = await fetch(`/api/users/${id}`);
    if (!response.ok) throw new Error("Not found");
    return response.json();
  } catch (error) {
    logger.error(error);
    throw error;
  }
}
```

❌ **Promise Chains**

```javascript
fetch(`/api/users/${id}`)
  .then((response) => response.json())
  .then((user) => process(user))
  .catch((error) => console.error(error));
```

**Why**: async/await is more readable and error handling is clearer.

## Null Coalescing & Optional Chaining

✅ **Modern Operators**

```typescript
const age = user?.profile?.age ?? 0; // null-safe with default
const name = user?.name || "Unknown";
```

❌ **Manual Checks**

```javascript
const age = user && user.profile && user.profile.age ? user.profile.age : 0;
```

**Why**: Modern operators are concise and eliminate null reference errors.

## Array Methods

✅ **Functional Style**

```typescript
const ages = users
  .filter((u) => u.active)
  .map((u) => u.age)
  .reduce((sum, age) => sum + age, 0);
```

❌ **Imperative Loops**

```javascript
let totalAge = 0;
for (let i = 0; i < users.length; i++) {
  if (users[i].active) {
    totalAge += users[i].age;
  }
}
```

**Why**: Functional style is more declarative and less error-prone.

## Const vs Let vs Var

✅ **Use const by Default**

```typescript
const PI = 3.14159; // Won't be reassigned
let count = 0; // Will be reassigned
// Never use 'var' in modern code
```

❌ **var Everywhere**

```javascript
var message = "Hello"; // Function-scoped, not block-scoped
var count = 0; // Could be reassigned anywhere
```

**Why**: const prevents accidental reassignment; let is block-scoped.

## String Templates

✅ **Template Literals**

```typescript
const message = `Welcome, ${user.name}! You have ${count} messages.`;
```

❌ **String Concatenation**

```javascript
const message = "Welcome, " + user.name + "! You have " + count + " messages.";
```

**Why**: Template literals are more readable and support multiline strings.

## Avoid `any`

✅ **Specific Types**

```typescript
interface User {
  id: number;
  name: string;
  email: string;
}

function processUser(user: User): void {
  console.log(user.name);
}
```

❌ **`any` Type**

```typescript
function processUser(user: any): void {
  // Defeats TypeScript!
  console.log(user.name);
}
```

**Why**: `any` defeats TypeScript's type checking. Use specific types instead.

## Error Handling

✅ **Specific Error Types**

```typescript
try {
  const data = await fetchData();
} catch (error) {
  if (error instanceof NetworkError) {
    logger.error("Network failed, retrying...");
    return retry();
  } else if (error instanceof ValidationError) {
    logger.error("Invalid data received");
    return null;
  }
  throw error;
}
```

❌ **Generic Error Handling**

```javascript
try {
  const data = await fetchData();
} catch (error) {
  console.log("Error:", error); // No specific handling
}
```

**Why**: Specific error handling enables appropriate responses.

## React Hooks (If React)

✅ **Use Hooks**

```typescript
function Counter() {
  const [count, setCount] = useState(0);

  useEffect(() => {
    document.title = `Count: ${count}`;
    return () => {
      document.title = 'React App';  // Cleanup
    };
  }, [count]);

  return <button onClick={() => setCount(count + 1)}>{count}</button>;
}
```

❌ **Class Components (Outdated)**

```javascript
class Counter extends React.Component {
  state = { count: 0 };

  componentDidMount() {
    document.title = `Count: ${this.state.count}`;
  }
  // ... more boilerplate
}
```

**Why**: Hooks are simpler, more composable, and easier to test.

## Linting & Formatting

✅ **Auto-Formatted**

```bash
# ESLint catches errors, Prettier formats code
npm run lint    # Check for issues
npm run format  # Auto-fix formatting
```

Use `.eslintrc.js` and `.prettierrc` for configuration.

## Imports

✅ **Organize Imports**

```typescript
import React from "react"; // Standard library-like
import express from "express";

import { User, Post } from "@app/models"; // Aliases
import { formatDate } from "@app/utils";

import UserCard from "./UserCard"; // Local
```

❌ **Random Order**

```javascript
import UserCard from "./UserCard";
import { User } from "@app/models";
import React from "react";
```

**Why**: Organized imports are easier to scan.

## Constants & Configuration

✅ **Extract to Constants**

```typescript
const API_TIMEOUT_MS = 5000;
const MAX_RETRIES = 3;

export const config = {
  apiBaseUrl: process.env.API_URL || "http://localhost:3000",
  timeout: API_TIMEOUT_MS,
  maxRetries: MAX_RETRIES,
};
```

❌ **Magic Numbers**

```javascript
if (error.code === 429) {
  // Why 429? Rate limit, but not obvious
  wait(5000); // Why 5 seconds?
  retry();
}
```

**Why**: Named constants make intent clear and values easy to change.

## Logging

✅ **Use Logging Library**

```typescript
import { logger } from "@app/logger";

logger.info(`Processing user ${userId}`);
logger.warn(`API latency: ${latencyMs}ms`);
logger.error(`Failed to fetch user`, { error, userId });
```

❌ **console.log()**

```javascript
console.log("Processing user", userId); // Not structured, won't appear in prod logs
```

**Why**: Logging libraries are configurable and appear in production logs.

## Performance

✅ **Memoize Expensive Computations**

```typescript
const memoUsersCount = useMemo(() => {
  return users.filter((u) => u.active).length;
}, [users]);
```

❌ **Recalculate Every Render**

```javascript
const activeCount = users.filter((u) => u.active).length; // Recalculates on every render
```

**Why**: Memoization prevents unnecessary recalculations.

## Testing

```typescript
import { test, expect } from "@jest/globals";

test("calculates total correctly", () => {
  const items = [{ price: 10 }, { price: 20 }];
  const total = calculateTotal(items);
  expect(total).toBe(30);
});

test("throws on empty items", () => {
  expect(() => calculateTotal([])).toThrow();
});
```

**Why**: Clear test names and focused assertions make tests maintainable.

## Common Issues

- [ ] Using `var` instead of `const`/`let`
- [ ] Missing type annotations in TypeScript
- [ ] Using `any` type
- [ ] `console.log` instead of logger
- [ ] Promise chains instead of async/await
- [ ] Not cleaning up subscriptions/event listeners
- [ ] Race conditions in async code
- [ ] Missing null checks

---

Return to [Code Review Skill](../SKILL.md)
