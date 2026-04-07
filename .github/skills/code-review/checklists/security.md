---
---

# Security Code Review Checklist

When reviewing code with security focus, use this checklist to catch common vulnerabilities.

## Authentication & Secrets

- [ ] No hard-coded passwords, API keys, or credentials
- [ ] Secrets loaded from environment variables or secure vaults
- [ ] `.env` files/config files not committed to version control
- [ ] Default credentials changed or removed
- [ ] Authentication checks before sensitive operations
- [ ] Session tokens/JWTs properly validated
- [ ] Password hashing using strong algorithms (bcrypt, Argon2)
- [ ] Passwords not logged or exposed in error messages

## Input Validation

- [ ] All user inputs validated on backend (not just frontend)
- [ ] Input length/type restrictions enforced
- [ ] Special characters escaped or sanitized
- [ ] File uploads restricted by type and size
- [ ] File paths validated (no path traversal attacks)

## SQL Injection Prevention

- [ ] Parameterized queries used (not string concatenation)
- [ ] Raw SQL queries avoided
- [ ] ORM used correctly (not bypassed)
- [ ] Database user has minimal required permissions
- [ ] Database connection uses SSL/TLS

## XSS (Cross-Site Scripting)

- [ ] User input escaped in HTML templates
- [ ] No `innerHTML` with user data (use `textContent`)
- [ ] No `eval()` or `Function()` with user input
- [ ] Content Security Policy headers set
- [ ] Third-party scripts reviewed for XSS risks

## CSRF (Cross-Site Request Forgery)

- [ ] CSRF tokens required on state-changing requests
- [ ] SameSite cookie attributes set
- [ ] Origin/Referer headers validated for sensitive ops

## API Security

- [ ] Rate limiting implemented to prevent abuse
- [ ] API keys not in URLs (use headers)
- [ ] HTTPS/TLS enforced (no HTTP)
- [ ] CORS properly configured (no overly permissive origins)
- [ ] Response headers secure (X-Frame-Options, etc.)

## Authorization

- [ ] Endpoint checks user permissions before returning data
- [ ] Object-level access control enforced (not just role-based)
- [ ] No privilege escalation via parameter tampering
- [ ] Admin functions restricted to admin role
- [ ] Users can't access others' data by changing IDs

## Error Handling

- [ ] No sensitive data in error messages (stack traces, keys, paths)
- [ ] Generic error messages to users ("Something went wrong")
- [ ] Detailed errors logged server-side for debugging
- [ ] Exception handling proper (not silently failing)

## Dependencies

- [ ] No known vulnerabilities in dependencies (check npm audit, pip audit)
- [ ] Dependencies up-to-date (or documented reason for old version)
- [ ] Unnecessary dependencies removed
- [ ] Dependency versions pinned in lock files

## Data Protection

- [ ] Sensitive data encrypted in transit (HTTPS)
- [ ] Sensitive data encrypted at rest if applicable
- [ ] PII has limited access (need-to-know principle)
- [ ] Deletion of data on user request (GDPR compliance)
- [ ] Audit logs for sensitive operations

## Cryptography

- [ ] Strong algorithms used (not MD5 or SHA1 for hashing)
- [ ] Random number generation crypto-secure (not `Math.random()`)
- [ ] Proper IV (initialization vector) usage
- [ ] Key management secure (rotated regularly)

## Common Vulnerabilities (OWASP Top 10)

- [ ] A01:2021 Broken Access Control → permissions checked
- [ ] A02:2021 Cryptographic Failures → data encrypted
- [ ] A03:2021 Injection → parameterized queries
- [ ] A04:2021 Insecure Design → threat model reviewed
- [ ] A05:2021 Security Misconfiguration → configs reviewed
- [ ] A06:2021 Vulnerable Components → dependencies checked
- [ ] A07:2021 Auth Failures → auth flows secure
- [ ] A08:2021 Data Integrity Failures → validation done
- [ ] A09:2021 Logging & Monitoring → logging adequate
- [ ] A10:2021 SSRF → external URL validation done

---

Return to [Code Review Skill](../SKILL.md)
