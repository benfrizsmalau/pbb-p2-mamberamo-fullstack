# Security Guidelines for pbb-p2-mamberamo-fullstack

This document provides actionable, security-focused guidance for the PBB-P2 Mamberamo Raya application, ensuring alignment with core security principles and the modern full-stack architecture based on Next.js, React, TypeScript, PostgreSQL, and Docker.

## 1. Security by Design
- **Embed security early:** Integrate threat modeling and risk assessments during each feature’s design phase (e.g., user registration, tax calculation services).  
- **Secure defaults:** Ship all modules (API routes, database connections, third-party integrations) with minimal permissions and secure configurations.
- **Defense in depth:** Layer controls (e.g., network filtering + application validation + data encryption) so no single failure leads to full compromise.

## 2. Authentication & Access Control
- **Robust authentication**  
  - Leverage the existing Better Auth library and harden it with strong password policies (≥12 characters, complexity rules) and secure hash (Argon2 or bcrypt with unique salts).
  - Enforce account lockouts or captcha after repeated failed logins to mitigate brute-force attacks.
- **Secure session management**  
  - Use HTTP-only, Secure, `SameSite=Strict` cookies for session tokens.  
  - Rotate session identifiers on login, implement idle and absolute timeouts, and provide server-side logout endpoints to revoke sessions.
- **JWT best practices**  
  - Use strong asymmetric keys (RS256) or a well-protected symmetric key (HS256) stored in a secrets manager.  
  - Validate `alg`, `iss`, `aud`, and enforce `exp` and `iat` claims on every API call.
- **Role-Based Access Control (RBAC)**  
  - Define clear roles: **Wajib Pajak**, **Administrator Pajak**, **Pejabat Penilai**, **Pimpinan Daerah**.  
  - Enforce server-side authorization in Next.js API Routes (`getServerSession`) and on page layouts (redirect unauthorized users).
- **Multi-Factor Authentication (MFA)**  
  - Offer optional TOTP or SMS-based MFA for high-privileged accounts (Administrators, Pejabat Penilai).

## 3. Input Handling & Processing
- **Server-side validation**  
  - Use `zod` or `yup` schemas to validate all request payloads (registration, payment, object registration).  
  - Reject or sanitize unexpected fields.
- **Prevent injection**  
  - Use Drizzle ORM’s parameterized queries to avoid SQL/PostGIS injection.  
  - Validate geometry inputs strictly when enabling PostGIS (e.g., WKB, GeoJSON schema checks).
- **Mitigate XSS**  
  - Sanitize all user-supplied text before rendering (use `DOMPurify` for any rich text).  
  - Enable a strict Content Security Policy in production (e.g., disallow inline scripts/styles).
- **Template & command injection**  
  - Avoid dynamic `eval` or template compilation with user input.  
  - For email templates or document generation, use well-maintained templating engines with auto-escaping.
- **File upload hygiene**  
  - If forms allow file attachments (e.g., proof of payment), restrict file types, scan for malware, store outside `public/`, and serve via a proxy endpoint that enforces authentication.

## 4. Data Protection & Privacy
- **Transport encryption**  
  - Enforce ‎HTTPS (TLS ≥1.2) for all domains; redirect HTTP → HTTPS.  
  - Use HSTS (`Strict-Transport-Security`) with preload and appropriate max-age.
- **Encryption at rest**  
  - Enable database encryption features (e.g., AWS RDS encryption) and disk-level encryption on servers.  
  - Encrypt sensitive environment variables and secrets in transit to vaults (e.g., AWS Secrets Manager).
- **Strong cryptography**  
  - Use AES-256-GCM for any custom encryption, SHA-256 or better for integrity checks.
- **PII protection & data minimization**  
  - Store only required personal data (name, NIK, address) and mask or truncate PII in logs and responses.  
  - Implement data retention policies aligned with local regulations (GDPR-style deletion upon request).

## 5. API & Service Security
- **Rate limiting & throttling**  
  - Use Next.js middleware or an API gateway to enforce per-IP and per-user rate limits on critical endpoints (login, SPPT generation, payment callbacks).
- **CORS configuration**  
  - Restrict `Access-Control-Allow-Origin` to known front-end domains.  
  - Allow only required headers and methods (e.g., `GET`, `POST`) with preflight checks.
- **Input sanitization**  
  - Validate all query parameters, path variables, and JSON bodies using shared validation schemas.
- **Principle of least privilege**  
  - Limit database user roles: create a read-only role for reporting queries, and separate roles for write operations.
- **API versioning**  
  - Prefix routes with `/api/v1/` to allow safe evolution.  
  - Deprecate old versions in a controlled manner.

## 6. Web Application Security Hygiene
- **CSRF protection**  
  - Use anti-CSRF tokens (Synchronizer Token Pattern) for all state-changing endpoints.  
  - Integrate `next-csrf` or similar middleware.
- **Security headers**  
  - `X-Frame-Options: DENY` or `frame-ancestors 'none'` in CSP to prevent clickjacking.  
  - `X-Content-Type-Options: nosniff`.  
  - `Referrer-Policy: strict-origin-when-cross-origin`.
- **Secure cookies**  
  - Enforce `HttpOnly` and `Secure` flags on session/JWT cookies.  
  - Set `SameSite=Strict` unless cross-subdomain SSO is needed.
- **Subresource Integrity (SRI)**  
  - Apply SRI hashes to any third-party CDN scripts or styles loaded in `_document.tsx`.
- **Avoid client-side storage of secrets**  
  - Never store JWTs or sensitive data in `localStorage` or `sessionStorage`—use cookies exclusively.

## 7. Infrastructure & Configuration Management
- **Server hardening**  
  - Disable unused services and default accounts on Linux hosts.  
  - Apply the latest security patches to OS, container runtime, and dependencies.
- **Network security**  
  - Restrict inbound ports (80/443 only).  
  - Use network ACLs or security groups to limit database access to application servers.
- **Secure TLS config**  
  - Disable obsolete protocols (SSLv3, TLS1.0/1.1).  
  - Prefer modern ciphers (AES-GCM, CHACHA20-POLY1305).
- **Configuration as code**  
  - Store Docker Compose, Terraform, and Kubernetes manifests in version control.  
  - Review Infrastructure-as-Code changes through pull requests and automated security scans.
- **Disable debug in production**  
  - Ensure `NEXT_PUBLIC_ENV=production` and `next.config.js` disables verbose error pages.  
  - Remove any `.env` from container images.

## 8. Dependency Management
- **Secure dependency selection**  
  - Vet all libraries (Next.js plugins, Drizzle ORM, React components) for active maintenance and no critical CVEs.
- **Automated scanning**  
  - Integrate SCA tools (e.g., Dependabot, Snyk) to catch newly disclosed vulnerabilities in dependencies.
- **Lockfiles & deterministic builds**  
  - Commit `package-lock.json` and enforce lockfile checks in CI.
- **Minimize footprint**  
  - Remove unused packages.  
  - Prefer lightweight alternatives (e.g., native `Intl.DateTimeFormat` vs. `moment.js`).

## 9. Monitoring, Logging & Incident Response
- **Structured logging**  
  - Centralize logs (e.g., ELK/EFK stack) with request IDs, user IDs (masked), and trace context.
- **Alerting**  
  - Trigger alerts on suspicious activity (multiple login failures, sudden rate-limit hits).
- **Audit trails**  
  - Record critical events: SPPT generation, payment confirmation, role changes.
- **Incident response plan**  
  - Define steps for breach detection, containment, eradication, and recovery.  
  - Schedule regular tabletop exercises.

## 10. Planning for NestJS Migration
- **Security audit of new modules**  
  - Apply the same principles when extracting backend logic into a NestJS service.  
  - Leverage NestJS guards, interceptors, and validation pipes for consistent security policies.
- **API gateway considerations**  
  - If introducing an API gateway (e.g., Kong, AWS API Gateway), centralize authentication, rate limiting, and WAF rules there.

---

By adhering to these guidelines, the pbb-p2-mamberamo-fullstack repository will be fortified with layered defenses, secure by design, and aligned to best practices throughout its lifecycle—from development through production.