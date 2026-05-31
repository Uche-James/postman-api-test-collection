# Collection Guide — crAPI Security Test Collection

## Overview

This Postman collection tests OWASP crAPI for security vulnerabilities aligned with the **OWASP API Security Top 10 (2023)**. It contains 20 requests across 5 folders, with automated test scripts that flag vulnerabilities and log findings to the Postman console.

---

## Prerequisites

### 1. crAPI running locally
```bash
git clone https://github.com/OWASP/crAPI.git
cd crAPI
docker-compose up -d
```
Verify it's running: open `http://localhost:8888` in your browser.

### 2. Two test accounts created
Register two accounts manually via the crAPI web UI or API:
- `user_a@test.com` / `Password123!`
- `user_b@test.com` / `Password123!`

Update the environment file if you use different credentials.

### 3. User A has a vehicle added
Log in as User A and add a vehicle via the crAPI UI — the BOLA tests depend on this.

---

## Importing into Postman

1. Open Postman → click **Import** (top left)
2. Select `collection/crAPI_Security_Tests.postman_collection.json` → Import
3. Click **Import** again → select `environments/crAPI_Local.postman_environment.json`
4. In the top-right environment dropdown → select **crAPI Local**

---

## Running the Collection

### Option A — Run All (Collection Runner)
1. Click the collection name in the sidebar
2. Click **Run collection**
3. Keep the default order — authentication requests must run first to populate tokens
4. Click **Run crAPI Security Test Collection**
5. Review results in the runner — red = failed test (potential vulnerability)

### Option B — Run Individual Requests
- Open any request and click **Send**
- Check the **Test Results** tab for pass/fail
- Check the **Console** (bottom bar) for vulnerability warnings

---

## Understanding Test Results

| Result | Meaning |
|---|---|
| ✅ Green — PASS | API behaved securely as expected |
| ❌ Red — FAIL | Potential vulnerability — check console log |
| Console `VULNERABILITY FOUND` | Confirmed security issue — raise as finding |
| Console `CRITICAL VULNERABILITY` | High/Critical severity — document immediately |

---

## Token Flow — How Variables Work

The collection uses **automatic token chaining**:

```
Request 01 (Login User A)  → saves userA_token  → used by requests 05–09, 10–14, 15–18
Request 02 (Login User B)  → saves userB_token  → used by BOLA requests 06–09, 19–20
Request 05 (Get Vehicle)   → saves userA_vehicleId → used by requests 06–07
```

**Run requests in order** — if you skip 01 or 02, subsequent requests will fail with 401.

---

## Manual Steps Required

### userA_orderId
This variable needs to be set manually:
1. Log in as User A via the crAPI UI
2. Place an order in the shop
3. Note the order ID from the confirmation
4. In Postman → Environments → crAPI Local → set `userA_orderId` to that value

---

## Folder-by-Folder Summary

### 🔑 Authentication (Requests 01–04)
Run these first — they set up tokens for everything else.
- 01–02: Normal login — token saved automatically
- 03: Empty password — should return 400 (**currently vulnerable**)
- 04: JWT None algorithm — should return 401 (**currently vulnerable**)

### 🔓 BOLA Testing (Requests 05–09)
Cross-user object access tests — the most critical category.
- 05: Setup only — gets User A's vehicle ID
- 06–07: User B accessing User A's vehicle (**currently vulnerable**)
- 08–09: User B accessing User A's orders (**currently vulnerable**)

### 🧪 Input Validation (Requests 10–14)
Tests for mass assignment, negative values, and injection.
- 10: isAdmin mass assignment (**currently vulnerable**)
- 11: Negative quantity (**currently vulnerable**)
- 12–14: SQL injection, oversized input, XSS via VIN

### 🔐 Session & Token (Requests 15–18)
Token handling and rate limiting.
- 15–16: Unauthenticated/malformed token — should return 401 ✅
- 17: OTP rate limiting (**currently vulnerable**)
- 18: Expired token — should return 401

### 🌐 SSRF (Requests 19–20)
Internal URL injection via community posts.
- 19–20: Cloud metadata and localhost SSRF (**currently vulnerable**)
