# Security Controls & Testing Documentation

This document records **only** the security controls that are genuinely implemented and verified by automated tests in this repository (`npm test`).

## Implemented & Tested Controls

| Control | Implementation | Verification |
| --- | --- | --- |
| **Security Headers & Strict CSP** | `src/middleware/securityHeaders.js` sets `Content-Security-Policy` (`script-src 'self'`, `object-src 'none'`, `frame-ancestors 'none'`, no `'unsafe-inline'`), `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy`, `Permissions-Policy`, `Cross-Origin-Opener-Policy`, `Cross-Origin-Resource-Policy`, disables `X-Powered-By`, and sends HSTS when TLS/HTTPS is enabled. | `tests/security.test.js` |
| **CSRF Protection & Secure Cookies** | `src/middleware/csrf.js` implements stateless HMAC-SHA256 signed Double-Submit Cookie verification (`csrf_sid` cookie with `HttpOnly`, `SameSite=Strict`, and `Secure` when HTTPS is enabled) matched in constant time (`crypto.timingSafeEqual`) against `X-CSRF-Token` on `POST /api/contact`. | `tests/security.test.js` |
| **Input Validation** | `src/security/validation.js` validates `POST /api/contact` payloads with Zod schemas (type, length bounds, email format) and strips control characters to prevent log injection. Request JSON body size is capped at `32kb`. | `tests/security.test.js` |
| **XSS Prevention & Output Encoding** | Frontend (`public/js/dom.js`) renders all text using `document.createTextNode` / `textContent` and validates URLs against an allowlist (`https:`, `http:`, `mailto:`, `tel:`, `/`). Server (`encodeHtml`) HTML-encodes contact fields before persistence. | `tests/security.test.js` |
| **Rate Limiting** | `src/security/rateLimiter.js` enforces sliding-window IP rate limiting on `/api/` and stricter limits on `POST /api/contact`, returning `429 Too Many Requests` with `Retry-After` and logging blocks. | `tests/security.test.js` |
| **Safe File Download** | `GET /api/resume/download` serves `Saima_Thasleem_Resume.pdf` after checking `%PDF-` magic bytes and sets `Content-Type: application/pdf`, `Content-Disposition: attachment`, and `X-Content-Type-Options: nosniff`. | `tests/api.test.js` |
| **Environment-Based Secret Management** | `src/config/env.js` loads `CSRF_SECRET` from environment variables (`.env`) and refuses startup in `NODE_ENV=production` if missing or weak. | `tests/security.test.js` |
| **Structured Audit Logging** | `src/security/audit.js` records contact submissions, validation rejections, CSRF failures, rate-limit triggers, and resume downloads to `logs/audit.log` (JSONL). | `tests/security.test.js` |
| **HTTPS Support** | `src/server.js` supports native HTTPS via `TLS_ENABLED=true`, plus `FORCE_HTTPS=true` and `TRUST_PROXY=true` for reverse proxies. | `tests/security.test.js` (HSTS header check) |

## Architectural Scope Notes (Database-Free Design)

Per user request, **no database** and **no admin authentication dashboard** are included in this application. Consequently, database-specific controls (SQLite/SQL parameterization, password hashing, admin MFA, RBAC, and admin file upload endpoints) are intentionally omitted rather than claimed.

## Running Automated Security & API Tests

```bash
npm test
```
