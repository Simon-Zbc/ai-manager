---
---

# Code Review Template

Use this structure for comprehensive reviews.

## Header

```
## Code Review: [PR Title/Issue ID]

**Author**: (@username)
**Scope**: [Feature/Fix/Refactor]
**Files Changed**: [Count/summary]
**Complexity**: [Simple/Moderate/Complex]
**Review Focus**: [Security/Performance/Architecture/Comprehensive]
```

## Overall Assessment

**Status**: 🟢 Approve / 🟡 Needs Discussion / 🔴 Request Changes

**Summary**: [1-2 sentences on overall quality and readiness]

## Key Strengths ⭐

- **Pattern**: What's done well here? Why does it matter?
- **Pattern**: Another thing that stood out positively

_(Always start positive—this builds trust and context)_

## Critical Issues 🔴 (Block Merge)

### Issue #1: [Title]

**Location**: `file.py:42` in `function_name()`

```python
# Current code
vulnerable_code_here()
```

**Problem**: Why is this an issue? What could break?

**Fix**: What should be done instead?

```python
# Better approach
improved_code_here()
```

**Learn**: Why this matters / resources to understand

---

## High Priority 🟠 (Should Fix)

### Issue #1: [Title]

[Same format as above]

---

## Medium Priority 🟡 (Consider)

### Issue #1: [Title]

[Same format as above]

---

## Low Priority 🟢 (Nice to Have)

### Issue #1: [Title]

[Same format as above]

---

## Learning Opportunities 💡

- **Pattern**: Here's a technique worth remembering
  - Why it's useful
  - When to apply it
  - Resources: [link]

---

## Final Recommendation

**Approve** ✅  
_Ready to merge after [specific items] are addressed_

---

**Completed By**: [@you]  
**Date**: [Date]
