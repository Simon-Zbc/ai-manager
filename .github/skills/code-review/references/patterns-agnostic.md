---
---

# Language-Agnostic Code Review Patterns

Common patterns and anti-patterns that appear across all languages.

## Naming Conventions

✅ **Good Names**

```
user_count - Clear what's being counted
fetch_user_by_id() - Verb + object + details
MAX_RETRY_ATTEMPTS - Constants in CAPS_SNAKE_CASE
is_valid - Boolean predicates start with is_/has_/can_
```

❌ **Bad Names**

```
u - Meaningless single letter
temp_var - "Temp" implies temporary but lives forever
do_stuff() - Vague verb
data - Too generic
```

**Learning**: Good names are self-documenting. They tell future readers (including yourself) what the value/function does.

---

## Magic Numbers

❌ **Anti-pattern**

```python
if user.age > 18:  # Magic number—why 18?
    allow_purchase()
```

✅ **Better**

```python
LEGAL_PURCHASE_AGE = 18

if user.age > LEGAL_PURCHASE_AGE:
    allow_purchase()
```

**Why**: Magic numbers hide intent. Named constants make business rules explicit and easy to change.

---

## Deep Nesting

❌ **Anti-pattern**

```python
def process_order(order):
    if order:
        if order.items:
            for item in order.items:
                if item.price > 0:
                    if user.has_permission():
                        process_item(item)
```

✅ **Better**

```python
def process_order(order):
    if not order or not order.items:
        return

    for item in order.items:
        if item.price > 0 and user.has_permission():
            process_item(item)
```

**Why**: Deep nesting ("pyramid of doom") makes code hard to follow. Early returns and combining conditions flatten it.

---

## Error Handling

❌ **Anti-pattern**

```python
try:
    result = risky_operation()
except:  # Catches everything!
    pass
```

✅ **Better**

```python
try:
    result = risky_operation()
except TimeoutError as e:
    logger.error(f"Operation timed out: {e}")
    return None  # or retry, or raise
except ValueError as e:
    logger.warning(f"Invalid input: {e}")
    raise  # Let caller handle
```

**Why**: Catching all exceptions masks bugs. Specific exception handling makes failures clear and debuggable.

---

## Comments

❌ **Bad Comments**

```python
# Loop through users
for user in users:
    # Increment i
    i += 1
```

✅ **Good Comments**

```python
# Using index to track position for duplicate detection
# (Can't rely on user ID as they may be reused)
for i, user in enumerate(users):
    validate_unique_position(user, i)
```

**Why**: Good comments explain _why_, not _what_. Code shows what; comments show why it's done this way.

---

## Function Length

❌ **Anti-pattern: 200-line function**

```python
def process_payment(card, amount):
    # Validates card
    # Checks fraud
    # Calls API
    # Logs transaction
    # Notifies user
    # Updates database
    # Sends confirmation email
    # ... 150 more lines
```

✅ **Better: Separate concerns**

```python
def process_payment(card, amount):
    validate_card(card)
    check_fraud(card, amount)
    transaction = charge_card(card, amount)
    log_transaction(transaction)
    notify_user(transaction)
    return transaction
```

**Why**: Long functions are hard to test, understand, and change. Each function should do one thing well.

---

## Data Mutation

❌ **Anti-pattern**

```python
def apply_discount(users):
    for user in users:
        user.price = user.price * 0.9  # Modifying input!
    return users
```

✅ **Better**

```python
def apply_discount(users, discount):
    return [
        {**user, 'price': user['price'] * (1 - discount)}
        for user in users
    ]
```

**Why**: Mutating inputs causes surprise bugs. Pure functions (no side effects) are easier to reason about.

---

## Type Safety

❌ **Anti-pattern**

```python
def calculate_total(items):
    total = 0
    for item in items:  # What if item is None?
        total += item.price  # What if price is missing?
    return total
```

✅ **Better**

```python
from typing import List

def calculate_total(items: List[Item]) -> float:
    """Calculate total price of items.

    Args:
        items: Non-empty list of items with price attribute

    Returns:
        Sum of all item prices

    Raises:
        ValueError: If items is empty
        TypeError: If item missing price attribute
    """
    if not items:
        raise ValueError("Items list cannot be empty")

    return sum(item.price for item in items)
```

**Why**: Type hints and documentation make expectations clear. Type checkers catch errors early.

---

## Conditionals

❌ **Anti-pattern**

```python
if condition_a:
    if condition_b:
        if condition_c:
            do_something()
```

✅ **Better**

```python
if condition_a and condition_b and condition_c:
    do_something()
```

Or even better:

```python
if should_process():
    do_something()

def should_process():
    return condition_a and condition_b and condition_c
```

**Why**: Combine simple conditions or extract to named functions. Makes intent clearer.

---

## Null/None Handling

❌ **Anti-pattern**

```python
def get_user_email(user):
    return user.profile.contact.email  # Crashes if any is None
```

✅ **Better**

```python
def get_user_email(user: Optional[User]) -> Optional[str]:
    return user?.profile?.contact?.email  # Safe navigation (if language supports)
```

Or:

```python
def get_user_email(user):
    if user and user.profile and user.profile.contact:
        return user.profile.contact.email
    return None
```

**Why**: Null/None references are "billion-dollar mistakes." Handle them explicitly.

---

## Logging

❌ **Anti-pattern**

```python
def process_payment(card, amount):
    print(f"Processing payment: {card.number}")  # Never use print!
```

✅ **Better**

```python
def process_payment(card, amount):
    logger.info(f"Processing payment for ${amount}")  # No sensitive data
    try:
        charge_card(card, amount)
    except PaymentError as e:
        logger.error(f"Payment failed: {e}")
        raise
```

**Why**: Use logging framework, not print. Never log sensitive data (passwords, card numbers, tokens).

---

## Testing

❌ **Anti-pattern: One giant test**

```python
def test_user():
    user = User("john", "password")
    assert user.name == "john"
    assert user.is_active
    # ... 100 more assertions
```

✅ **Better: Focused tests**

```python
def test_user_creation_with_name():
    user = User("john", "password")
    assert user.name == "john"

def test_new_user_is_active():
    user = User("john", "password")
    assert user.is_active

def test_user_password_hashed():
    user = User("john", "password")
    assert user.password != "password"  # Hashed
```

**Why**: Small, focused tests reveal exactly what broke when they fail. One assertion per test when possible.

---

## Resources

- Clean Code (book) - Robert C. Martin
- Code Complete (book) - Steve McConnell
- Refactoring (book) - Martin Fowler
- Your language's style guide (PEP8, Google Style Guide, etc.)

---

Return to [Code Review Skill](../SKILL.md)
