# Production Hardening Checklist

Complete this checklist before deploying your fullstack application to production.

## Security

### Authentication & Authorization

- [ ] Passwords hashed with bcrypt or similar (never store plain passwords)
- [ ] JWT or session-based authentication implemented
- [ ] Token expiration configured (short-lived access tokens)
- [ ] Refresh token strategy implemented (if using JWT)
- [ ] Admin/role-based access control (RBAC) configured
- [ ] Protected routes require authentication before database queries
- [ ] Rate limiting on login endpoint (prevent brute force attacks)
- [ ] Account lockout after N failed login attempts
- [ ] Password requirements enforced (min length, complexity)
- [ ] OAuth2 properly secured if used (state parameter validation)

### API Security

- [ ] HTTPS/TLS enabled (never use HTTP in production)
- [ ] CORS properly configured (specify allowed origins, avoid `*`)
- [ ] API rate limiting configured per endpoint and IP
- [ ] Request size limits enforced (prevent huge payloads)
- [ ] Input validation on all endpoints (whitelist valid inputs)
- [ ] SQL injection prevention (use parameterized queries)
- [ ] NoSQL injection prevention (validate all inputs)
- [ ] XSS prevention (sanitize user input, use CSP headers)
- [ ] CSRF protection enabled (if using cookies)
- [ ] Security headers configured (see below)

### Environment & Configuration

- [ ] Sensitive config in environment variables (not in code)
- [ ] `.env` file not committed to version control (.gitignore)
- [ ] Database credentials rotated before production
- [ ] API keys and secrets stored in secure vault (AWS Secrets Manager, Azure Key Vault)
- [ ] Different credentials for dev/staging/production
- [ ] Public API keys clearly marked as public (non-secrets)
- [ ] Database connection strings don't expose passwords in logs
- [ ] Third-party API keys not logged or exposed in error messages

### Database Security

- [ ] Default database user changed (not `root` or `postgres`)
- [ ] Database user has minimal permissions (not superuser)
- [ ] Database backups encrypted and tested for restore
- [ ] Database connections use SSL/TLS
- [ ] Database access restricted to application server (firewall rules)
- [ ] SQL query parameters used (prevent injection)
- [ ] Sensitive data fields encrypted if required by compliance (PII)
- [ ] Database audit logging enabled
- [ ] Unencrypted copies of data not stored in temp files

### Infrastructure Security

- [ ] Firewall rules configured (only required ports open)
- [ ] SSH key-based authentication (not passwords)
- [ ] Unnecessary services disabled on servers
- [ ] OS and dependencies kept up-to-date
- [ ] Security groups/network policies restrict access properly
- [ ] DDoS protection configured
- [ ] WAF (Web Application Firewall) configured if applicable
- [ ] VPN or private networks for sensitive operations

## Monitoring & Logging

### Logging

- [ ] Centralized logging setup (CloudWatch, DataDog, ELK Stack)
- [ ] Sensitive data (passwords, tokens, PII) NOT logged
- [ ] Request/response logging configured (for debugging)
- [ ] Error logging with stack traces captured
- [ ] Log retention policy set (comply with regulations)
- [ ] Logs searchable and queryable
- [ ] Access logs for audit trails

### Monitoring & Alerting

- [ ] Health check endpoint Created (`/health`, `/alive`)
- [ ] Error rate monitoring setup (alert on >5% errors)
- [ ] Response time monitoring (alert on p99 latency spikes)
- [ ] Database connection pool monitoring
- [ ] CPU and memory usage alerts
- [ ] Disk space alerts
- [ ] API endpoint uptime monitoring
- [ ] Alerts configured for critical errors
- [ ] On-call rotation and escalation procedures documented
- [ ] Status page for customers (optional)

### Performance Monitoring

- [ ] APM (Application Performance Monitoring) setup (DataDog, New Relic)
- [ ] Database query performance tracked
- [ ] Slow query log analyzed and optimized
- [ ] N+1 query patterns identified and fixed
- [ ] Cache hit rates monitored
- [ ] API response times tracked by endpoint
- [ ] Frontend performance metrics collected (Core Web Vitals)
- [ ] Error tracking setup (Sentry, Rollbar)

## Performance

### Backend

- [ ] Database queries optimized (proper indexes created)
- [ ] N+1 queries eliminated (use JOIN, eager loading)
- [ ] Connection pooling configured
- [ ] Cache strategy implemented (Redis for hot data)
- [ ] API response compression enabled (gzip)
- [ ] Pagination implemented on list endpoints
- [ ] Timeouts configured for external service calls
- [ ] Async operations for long-running tasks (job queues)
- [ ] Load balancing configured if needed
- [ ] Database sharding/replication for scale

### Frontend

- [ ] Code splitting implemented (lazy loading)
- [ ] Bundle size optimized (<250KB gzipped)
- [ ] Images optimized and compressed
- [ ] CSS/JS minified
- [ ] Static assets cached (CDN)
- [ ] Service worker for offline support (if applicable)
- [ ] Tree-shaking enabled in build
- [ ] Unused dependencies removed

### Infrastructure

- [ ] Auto-scaling configured for traffic spikes
- [ ] CDN configured for static assets
- [ ] Database read replicas for high load (if needed)
- [ ] Load balancing across app servers
- [ ] Geolocation-based routing (if global)

## Data & Backups

### Backups

- [ ] Database automated backups (daily minimum)
- [ ] Backups encrypted and stored off-site
- [ ] Backup retention policy defined
- [ ] Restore procedures tested and documented
- [ ] Disaster recovery runbook prepared
- [ ] RTO (Recovery Time Objective) defined
- [ ] RPO (Recovery Point Objective) defined

### Data Retention

- [ ] Data retention policy complies with regulations (GDPR, etc.)
- [ ] Old data deletion processes automated
- [ ] User data deletion requests handled (right to be forgotten)
- [ ] Data export functionality for users (if required)

## Testing

- [ ] Critical user flows covered with E2E tests
- [ ] API integration tests for all endpoints
- [ ] Security tests (SQL injection, XSS, etc.)
- [ ] Load testing completed (1.5-2x peak expected load)
- [ ] Failover scenarios tested
- [ ] Database migration tested on staging first
- [ ] Error scenarios tested (network errors, timeouts)
- [ ] Authentication flows tested thoroughly

## Deployment & Operations

### Initial Deployment

- [ ] Staging environment matches production
- [ ] Deployment checklist reviewed with team
- [ ] Rollback procedure documented
- [ ] Database migrations tested and reversible
- [ ] secrets securely passed to production
- [ ] Health checks pass after deployment
- [ ] Error tracking active after deployment
- [ ] Monitoring dashboards available

### Ongoing Operations

- [ ] Regular security updates applied
- [ ] Dependencies updated and tested
- [ ] Database maintenance (VACUUM, OPTIMIZE) scheduled
- [ ] Log rotation configured
- [ ] Deployment frequency and process optimized
- [ ] Change management process documented
- [ ] Incident response procedures documented

## Compliance & Legal

- [ ] Privacy policy available and compliant (GDPR, CCPA)
- [ ] Terms of service posted
- [ ] Data processing agreements (if handling customer data)
- [ ] Compliance requirements identified (industry-specific)
- [ ] PII/sensitive data properly protected
- [ ] Audit trail for sensitive operations

## HTTP Security Headers

Add these to all responses:

```javascript
// middleware/securityHeaders.js
function securityHeaders(req, res, next) {
  // Prevent clickjacking
  res.setHeader("X-Frame-Options", "DENY");

  // Enable HSTS (HTTPS enforcement)
  res.setHeader(
    "Strict-Transport-Security",
    "max-age=31536000; includeSubDomains",
  );

  // Prevent MIME type sniffing
  res.setHeader("X-Content-Type-Options", "nosniff");

  // XSS protection
  res.setHeader("X-XSS-Protection", "1; mode=block");

  // Content Security Policy
  res.setHeader(
    "Content-Security-Policy",
    "default-src 'self'; script-src 'self' 'unsafe-inline'; style-src 'self' 'unsafe-inline'",
  );

  // Referrer Policy
  res.setHeader("Referrer-Policy", "strict-origin-when-cross-origin");

  // Cache control (prevent caching of sensitive pages)
  res.setHeader("Cache-Control", "no-store, no-cache, must-revalidate");

  next();
}

// Use in Express app
app.use(securityHeaders);
```

## Pre-Launch Checklist

Run one week before going live:

- [ ] All features working as designed
- [ ] All critical bugs fixed
- [ ] Performance targets met
- [ ] Security audit completed
- [ ] Staging environment matches production
- [ ] Backup and restore tested
- [ ] Monitoring and alerting verified
- [ ] On-call procedures established
- [ ] Runbooks for common issues prepared
- [ ] Customer communication plan ready
- [ ] Team trained on operations/support
- [ ] Incident response plan ready

## Day 1 (Launch Day)

- [ ] Deploy to production during low-traffic window
- [ ] Monitor error rates closely
- [ ] Monitor database load and response times
- [ ] Confirm backups working
- [ ] Smoke tests pass
- [ ] Health checks passing
- [ ] Team on standby for issues
- [ ] Document any deployment issues

## Post-Launch

- [ ] Monitor for first 24 hours intensively
- [ ] Analyze error logs and fix any issues
- [ ] Get customer feedback
- [ ] Review performance metrics
- [ ] Incident postmortem if needed
- [ ] Update runbooks based on learnings

---

Return to [Fullstack Development Skill](../SKILL.md)
