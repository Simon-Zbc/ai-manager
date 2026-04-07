---
---

# Python Code Review Guide

Language-specific patterns and anti-patterns for Python code.

## Style & Conventions

Follow [PEP 8](https://pep8.org/) unless project specifies otherwise.

- [ ] Use 4 spaces for indentation (not tabs)
- [ ] Naming: snake_case for functions/variables, CAPS_SNAKE_CASE for constants, PascalCase for classes
- [ ] Line length max 79 characters (PEP 8) or 88 (Black formatter)
- [ ] Imports organized: standard lib → third-party → local
- [ ] Docstrings for all public functions/classes/modules

## Type Hints

✅ **Use Type Hints**

```python
def fetch_user(user_id: int) -> Optional[User]:
    """Fetch user by ID.

    Args:
        user_id: Unique user identifier

    Returns:
        User object or None if not found
    """
    ...
```

❌ **Without Type Hints**

```python
def fetch_user(user_id):  # Type not clear
    """Fetch user"""
    ...
```

**Why**: Type hints make code self-documenting and enable static analysis (mypy).

## List/Dict Comprehensions

✅ **Use Comprehensions**

```python
squared = [x**2 for x in numbers]
evens = {k: v for k, v in data.items() if k % 2 == 0}
```

❌ **Inefficient Approach**

```python
squared = []
for x in numbers:
    squared.append(x**2)
```

**Why**: Comprehensions are more Pythonic, faster, and more readable.

## Context Managers

✅ **Use `with` Statement**

```python
with open('file.txt', 'r') as f:
    content = f.read()
```

❌ **Forget to Close**

```python
f = open('file.txt', 'r')
content = f.read()
# f never closed!
```

**Why**: Context managers ensure cleanup (file close, connection release, etc.).

## Exception Handling

✅ **Specific Exceptions**

```python
try:
    user = fetch_user(user_id)
except UserNotFound:
    return None
except DatabaseError as e:
    logger.error(f"DB error: {e}")
    raise
```

❌ **Catch-All**

```python
try:
    user = fetch_user(user_id)
except Exception:  # Too broad!
    pass
```

**Why**: Specific exceptions make debugging easier and prevent hiding real bugs.

## None/Optional

✅ **Handle None Explicitly**

```python
def get_age(user: Optional[User]) -> Optional[int]:
    if user is None:
        return None
    return user.age

# Or use None coalescing
user_age = user.age if user else 0
```

❌ **Risk AttributeError**

```python
def get_age(user):
    return user.age  # Crashes if user is None
```

**Why**: None errors are common. Explicit handling prevents crashes.

## String Formatting

✅ **f-strings (Python 3.6+)**

```python
name = "Alice"
age = 30
message = f"{name} is {age} years old"
```

❌ **Old-Style**

```python
message = "%s is %d years old" % (name, age)
message = "{} is {} years old".format(name, age)
```

**Why**: f-strings are faster and more readable.

## Functions & Arguments

✅ **Clear Function Signatures**

```python
def process_data(
    data: List[Dict],
    validate: bool = True,
    timeout_seconds: int = 30
) -> Dict[str, Any]:
    """Process input data with validation."""
    ...
```

❌ **Vague Arguments**

```python
def process_data(d, v=True, t=30):  # Unclear what d, v, t mean
    ...
```

**Why**: Clear names and type hints make function usage obvious.

## Imports

✅ **Organize Imports**

```python
import sys  # Standard library
import json

import requests  # Third-party
from fastapi import FastAPI

from app.models import User  # Local
from app.db import Database
```

❌ **Random Order**

```python
from app.models import User
import requests
import sys
from app.db import Database
```

**Why**: Organized imports are easier to scan and follow Python convention.

## Mutable Default Arguments

❌ **Anti-pattern**

```python
def add_user(user, users=[]):  # [] is created once, shared across calls!
    users.append(user)
    return users
```

✅ **Better**

```python
def add_user(user, users: Optional[List] = None) -> List:
    if users is None:
        users = []
    users.append(user)
    return users
```

**Why**: Mutable defaults are shared between function calls, causing hidden bugs.

## Logging

✅ **Use Logging Module**

```python
import logging

logger = logging.getLogger(__name__)

logger.info(f"Processing user {user_id}")
logger.error(f"Failed to fetch user: {error}")
```

❌ **Use print()**

```python
print(f"Processing user {user_id}")  # Not searchable in logs, no levels
```

**Why**: Logging framework is configurable, searchable, and production-ready.

## Database Queries

✅ **Use ORM or Parameterized Queries**

```python
# With ORM (SQLAlchemy)
user = session.query(User).filter(User.id == user_id).first()

# Parameterized query
cursor.execute("SELECT * FROM users WHERE id = %s", (user_id,))
```

❌ **String Concatenation (SQL Injection!)**

```python
query = f"SELECT * FROM users WHERE id = {user_id}"  # NEVER!
```

**Why**: Parameterized queries/ORM prevent SQL injection attacks.

## Performance

✅ **Use Generators for Large Data**

```python
def read_large_file(file_path):
    with open(file_path) as f:
        for line in f:
            yield line.strip()

# Process without loading entire file
for line in read_large_file('big.txt'):
    process(line)
```

❌ **Load Everything**

```python
lines = open('big.txt').readlines()  # Loads entire file into memory
for line in lines:
    process(line)
```

**Why**: Generators are memory-efficient for large datasets.

## Testing

```python
import pytest

def test_user_creation():
    user = User(name="Alice", age=30)
    assert user.name == "Alice"
    assert user.age == 30

def test_user_too_young():
    with pytest.raises(ValueError):
        User(name="Bob", age=-5)
```

**Why**: Pytest is Pythonic and concise.

## Common Issues

- [ ] Forgotten colons (`:`) at end of lines
- [ ] Indentation inconsistency (tabs vs spaces)
- [ ] Mutable default arguments
- [ ] Not closing file handles
- [ ] Exception handling too broad
- [ ] No type hints in modern Python
- [ ] String formatting with `%` instead of f-strings
- [ ] Not validating user input

---

Return to [Code Review Skill](../SKILL.md)
