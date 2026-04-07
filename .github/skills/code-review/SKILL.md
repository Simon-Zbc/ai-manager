---
name: code-review
description: "Constructive code review with focus on accuracy, maintainability, security, and performance. Provides mentoring-style feedback with inline comments, categorized issues, suggested fixes, best practices, and learning opportunities. Use when: reviewing pull requests, code quality checks, learning from code, architectural feedback, security audit, performance review, onboarding code standards."
user-invocable: true
disable-model-invocation: false
---

# Code Review Skill

A comprehensive code review process that combines technical rigor with mentoring—teaching through every comment, not gatekeeping.

## When to Use This Skill

✅ **Definitely use for:**

- Pull request reviews (before merge)
- Code quality assessments
- Security-sensitive code review
- Performance-critical sections
- Architectural or design pattern feedback
- Onboarding new team members (teach standards)
- Learning from existing codebases
- Pre-deployment reviews

❌ **Not ideal for:**

- Formatting/linting issues (use automated tools)
- Trivial typos (use spell-checkers)
- Style that's already standardized in your codebase

## Core Philosophy

🎯 **Mentor, Not Gatekeeper**

- Every comment teaches something
- Explain _why_, not just _what_
- Celebrate good patterns
- Suggest improvements with context
- Help understand tradeoffs

🎯 **Constructive & Practical**

- Focus on high-impact issues first
- Suggest actionable improvements
- Provide code examples
- Explain severity and urgency

🎯 **Comprehensive Coverage**

- **Correctness**: Does it do what it should?
- **Security**: Are there vulnerabilities?
- **Performance**: Could it be optimized?
- **Maintainability**: Will future devs understand?
- **Testability**: Can it be tested effectively?
- **Architecture**: Does it fit the system design?
- **Error Handling**: What breaks when things go wrong?

## Review Process

### Phase 1: Initial Context Gathering

1. **Understand the Change**
   - What problem does this solve?
   - What's the expected impact? (feature, fix, refactor)
   - Is there a related issue/ticket?
   - Are there any design decisions to understand?

2. **Review Context**
   - Related code in the codebase
   - Dependencies and integrations
   - Performance requirements
   - Security constraints

### Phase 2: Code Analysis (8 Lenses)

Systematically review through these lenses:

#### 1. **Correctness** ✅

- Does the code do what it claims to do?
- Are edge cases handled?
- Are assumptions documented?
- Logic errors or off-by-one mistakes?

#### 2. **Security** 🔒

- Input validation and sanitization?
- Authentication/authorization checks?
- Secrets/credentials hardcoded?
- SQL injection, XSS, CSRF vulnerabilities?
- Proper error messages (no info leakage)?

#### 3. **Performance** ⚡

- N+1 query problems?
- Unnecessary iterations or loops?
- Memory leaks (resource cleanup)?
- Caching opportunities?
- Database query optimization?

#### 4. **Maintainability** 📖

- Clear variable/function names?
- Function length and single responsibility?
- Magic numbers or hardcoded values?
- Comments explaining _why_, not _what_?
- Consistent with codebase patterns?

#### 5. **Testability** 🧪

- Can this be tested in isolation?
- Are dependencies mockable?
- Test coverage adequate?
- Are error scenarios tested?

#### 6. **Architecture & Design** 🏗️

- Follows established patterns?
- Appropriate abstractions?
- Coupling and cohesion?
- SOLID principles respected?

#### 7. **Error Handling** ⚠️

- Are errors caught and handled?
- Are failures logged?
- Graceful degradation?
- Retry logic where needed?

#### 8. **Documentation** 📝

- Complex logic explained?
- Public APIs documented?
- README updated if needed?
- Architecture diagrams if complex?

### Phase 3: Issue Categorization

Rate each finding by severity and value:

```
🔴 CRITICAL (Must fix before merge)
   - Security vulnerability
   - Data loss risk
   - System-breaking bug
   - Data corruption

🟠 HIGH (Should fix before merge)
   - Major logic error
   - Performance degradation
   - Maintainability blocker
   - Missing error handling

🟡 MEDIUM (Consider fixing)
   - Better approach exists
   - Performance improvement
   - Code clarity issue
   - Incomplete test coverage

🟢 LOW (Nice to have)
   - Style suggestion
   - Documentation improvement
   - Refactoring opportunity
   - Best practice learning

💡 LEARNING (Knowledge share)
   - Pattern worth knowing
   - Alternative approach
   - Best practice example
```

### Phase 4: Feedback Delivery

Structure feedback as:

```
[CATEGORY] [SEVERITY] | Location

What: Clear description of the issue
Why: Why it matters (performance, maintainability, etc.)
Example: Show the current code
Better: Suggest an improved approach with code sample
Learn: Link to docs, patterns, or resources
```

### Phase 5: Summary & Approve

Provide:

- **Overall Assessment**: Quality level, readiness to merge
- **Key Strengths**: What's done well
- **Action Items**: Categorized by severity
- **Learning Opportunities**: Patterns/practices to remember
- **Recommendation**: Approve, request changes, or comment

## Review Template

See [Review Template](./checklists/review-template.md)

## Language-Specific Guides

- [Python Review Guide](./references/python-review.md)
- [JavaScript/TypeScript Review Guide](./references/js-ts-review.md)
- [Java Review Guide](./references/java-review.md)
- [Go Review Guide](./references/go-review.md)
- [SQL Review Guide](./references/sql-review.md)
- [.NET/C# Review Guide](./references/csharp-review.md)

## Common Issues Across Languages

See [Language-Agnostic Patterns](./references/patterns-agnostic.md)

## Review Checklists

- [Security Checklist](./checklists/security.md)
- [Performance Checklist](./checklists/performance.md)
- [Architecture Checklist](./checklists/architecture.md)
- [Testing Checklist](./checklists/testing.md)

## Feedback Examples

### Good ✅ vs Bad ❌ Comments

❌ **Bad (Gatekeeping)**

> "This is inefficient"

✅ **Good (Mentoring)**

> "This loops through the entire array for each item, making it O(n²). We could use a Set to make lookups O(1) instead. See [here](link) for an example of this pattern."

---

❌ **Bad**

> "Wrong variable name"

✅ **Good**

> "Variable `x` is hard to understand in context. Names like `x` work for simple math, but here we're processing user data. Try `user_id` or `customer_count` to make the code self-documenting."

---

❌ **Bad**

> "Add error handling"

✅ **Good**

> "This API call could fail (timeout, network error, etc.). Currently, if it does, the whole request fails silently. Add a try-catch block and either retry with exponential backoff or return a fallback response. Here's an example: [code]"

## Anti-Patterns to Avoid in Reviews

❌ **Bikeshedding**: Arguing about formatting/style instead of logic
❌ **Perfectionism**: Requiring 100% test coverage or refactoring
❌ **Gatekeeping**: Making reviews an approval hurdle instead of collaboration
❌ **Vague Feedback**: "Make it better" without specifics
❌ **Tone-Deaf**: Harsh or dismissive tone
❌ **Out of Context**: Comments without explaining why
❌ **Duplicating Tools**: Pointing out linting issues that automated tools catch

## Mentoring Principles in Reviews

1. **Explain the "Why"**
   - Why does this pattern matter?
   - Why is this a security risk?
   - Why optimize here vs there?

2. **Show Better Ways**
   - Provide code examples
   - Link to documentation
   - Share team conventions

3. **Celebrate Good Code**
   - Point out patterns that work well
   - Positive reinforcement
   - Recognize clever solutions

4. **Ask Instead of Tell**
   - "Have you considered...?"
   - "What about this approach...?"
   - Collaborative tone

5. **Prioritize by Impact**
   - Critical issues first
   - Suggestions last
   - Helps authors focus

## Code Review as Teaching Tool

### For New Team Members

- Reference the codebase patterns
- Point to similar implementations
- Link to architectural docs
- Praise when standards are followed

### For Growing Skills

- Provide resource links
- Suggest areas to research
- Highlight learning opportunities
- Ask questions to prompt thinking

### For Architectural Decisions

- Explain pattern rationale
- Show tradeoffs
- Document decision rationale
- Reference architecture docs

## Metrics & Feedback Loops

Track review quality:

- ✅ How often are comments actionable?
- ✅ Do learnings stick? (are similar issues repeated?)
- ✅ Does the team feel empowered, not gatekept?
- ✅ Are critical issues caught pre-merge?
- ✅ Is feedback becoming less needed over time?

## Tools to Combine With

- **Linters** (ESLint, Pylint, Checkstyle): Automated style & simple issues
- **Type Checkers** (TypeScript, mypy): Type correctness
- **Security Scanners** (Bandit, Snyk, SonarQube): Vulnerability detection
- **Performance Tools** (Profilers, load testing): Quantified performance
- **This Skill**: Human judgment, architecture, patterns, mentoring

## Next Steps

1. **Ask**: Provide code and ask what you'd like reviewed (general or specific focus)
2. **I'll Review**: Analyze through 8 lenses, categorize by severity
3. **Feedback**: Inline comments + summary + learning opportunities
4. **Action**: Implement suggestions, learn patterns

## Example Prompts

- _"Review this authentication middleware, focus on security"_
- _"I refactored this database query—is it maintainable and performant?"_
- _"Teach me how to improve this component's testability"_
- _"Is this error handling robust? What could break?"_
- _"Review this pull request like you're mentoring a junior developer"_
- _"This code works but feels clunky—any refactoring suggestions?"_

---

**Ready to review your code with constructive, teaching-focused feedback. Share the code and let me know your focus area (security, performance, architecture, etc.) or I'll give you a comprehensive review.**
