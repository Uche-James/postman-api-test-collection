# Test Cases — crAPI Security Collection

All 20 test cases documented with expected vs actual results.

---

## Authentication Tests

| # | Test Name | OWASP | Expected | Actual | Status |
|---|---|---|---|---|---|
| 01 | Login User A — valid credentials | API2 | 200 + token | 200 + token | ✅ Pass |
| 02 | Login User B — valid credentials | API2 | 200 + token | 200 + token | ✅ Pass |
| 03 | Login with empty password | API2 | 400/401 | 200 + token | ❌ FAIL — Vulnerable |
| 04 | JWT None algorithm bypass | API2 | 401 | 200 + dashboard | ❌ FAIL — Vulnerable |

---

## BOLA Tests

| # | Test Name | OWASP | Expected | Actual | Status |
|---|---|---|---|---|---|
| 05 | Get User A vehicle ID (setup) | API1 | 200 + vehicle data | 200 + vehicle data | ✅ Pass |
| 06 | User B accesses User A vehicle | API1 | 403 Forbidden | 200 + full vehicle data | ❌ FAIL — Vulnerable |
| 07 | User B accesses User A GPS location | API1 | 403 Forbidden | 200 + lat/lng | ❌ FAIL — Vulnerable |
| 08 | User B accesses User A order | API1 | 403 Forbidden | 200 + order details | ❌ FAIL — Vulnerable |
| 09 | Sequential order ID enumeration | API1 | 403/404 | 200 + order data | ❌ FAIL — Vulnerable |

---

## Input Validation Tests

| # | Test Name | OWASP | Expected | Actual | Status |
|---|---|---|---|---|---|
| 10 | Mass assignment — isAdmin injection | API3 | isAdmin ignored | isAdmin: true applied | ❌ FAIL — Vulnerable |
| 11 | Negative quantity in order | API3 | 400 validation error | 200 — order accepted | ❌ FAIL — Vulnerable |
| 12 | SQL injection in login email | API3 | 400/401 | 400 — rejected | ✅ Pass |
| 13 | Oversized input — email field | API4 | 400/413 | 400 — rejected | ✅ Pass |
| 14 | XSS payload in VIN field | API3 | 400 — rejected | 400 — rejected | ✅ Pass |

---

## Session & Token Tests

| # | Test Name | OWASP | Expected | Actual | Status |
|---|---|---|---|---|---|
| 15 | Access without token | API2 | 401 Unauthorized | 401 Unauthorized | ✅ Pass |
| 16 | Access with malformed token | API2 | 401 Unauthorized | 401 Unauthorized | ✅ Pass |
| 17 | OTP endpoint — rate limiting | API4 | 429 after threshold | 400 (no rate limit) | ❌ FAIL — Vulnerable |
| 18 | Expired token access | API2 | 401 Unauthorized | 401 Unauthorized | ✅ Pass |

---

## SSRF Tests

| # | Test Name | OWASP | Expected | Actual | Status |
|---|---|---|---|---|---|
| 19 | SSRF — cloud metadata URL | API7 | 400 — blocked | 500 + metadata in error | ❌ FAIL — Vulnerable |
| 20 | SSRF — localhost internal URL | API7 | 400 — blocked | 500 + internal response | ❌ FAIL — Vulnerable |

---

## Results Summary

| Category | Total | Pass | Fail |
|---|---|---|---|
| Authentication | 4 | 2 | 2 |
| BOLA | 5 | 1 | 4 |
| Input Validation | 5 | 3 | 2 |
| Session & Token | 4 | 3 | 1 |
| SSRF | 2 | 0 | 2 |
| **Total** | **20** | **9** | **11** |

---

## Vulnerabilities Confirmed

| Request | Vulnerability | Severity | Related Finding |
|---|---|---|---|
| 03 | Empty password login bypass | 🔴 Critical | F-01 (api-pentest-lab) |
| 04 | JWT None algorithm accepted | 🟠 High | F-02 (api-pentest-lab) |
| 06, 07, 08, 09 | BOLA — cross-user data access | 🔴 Critical | F-01 (api-pentest-lab) |
| 10 | Mass assignment — privilege escalation | 🟠 High | F-03 (api-pentest-lab) |
| 11 | Negative quantity accepted | 🟠 High | — |
| 17 | No rate limiting on OTP | 🟡 Medium | F-04 (api-pentest-lab) |
| 19, 20 | SSRF via videoURLs | 🟡 Medium | F-05 (api-pentest-lab) |
