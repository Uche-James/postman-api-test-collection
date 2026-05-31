# 📮 Postman API Security Test Collection — OWASP crAPI

> **Target:** OWASP crAPI (Completely Ridiculous API)  
> **Testing Focus:** Security-focused API testing — Authentication, BOLA, Input Validation  
> **Methodology:** OWASP API Security Top 10 (2023)  
> **Tester:** Anene-Ogbe Uchechukwu James  
> **Date:** May 2026  

---

## 📁 Repository Structure

```
postman-api-test-collection/
│
├── README.md                                  ← You are here
│
├── collection/
│   └── crAPI_Security_Tests.postman_collection.json   ← Import this into Postman
│
├── environments/
│   └── crAPI_Local.postman_environment.json   ← Environment variables
│
├── test-results/
│   └── test_run_summary.md                    ← Summary of test execution results
│
└── docs/
    ├── collection_guide.md                    ← How to use this collection
    └── test_cases_documented.md               ← All test cases with expected results
```

---

## 🚀 Quick Start

### 1. Run crAPI locally
```bash
git clone https://github.com/OWASP/crAPI.git
cd crAPI
docker-compose up -d
# API available at: http://localhost:8888
```

### 2. Import into Postman
- Open Postman
- Click **Import** → select `collection/crAPI_Security_Tests.postman_collection.json`
- Click **Import** again → select `environments/crAPI_Local.postman_environment.json`
- Set the environment to **crAPI Local** in the top-right dropdown

### 3. Run the collection
- Click the collection name → **Run Collection**
- All requests execute in order — authentication first, then security tests

---

## 📋 Collection Overview

| Folder | Requests | Focus |
|---|---|---|
| 🔑 Authentication | 4 | Login, token capture, JWT manipulation, auth bypass |
| 🔓 BOLA Testing | 5 | Cross-user object access on vehicle, order, community endpoints |
| 🧪 Input Validation | 5 | Negative values, SQL injection, mass assignment, oversized input |
| 🔐 Session & Token | 4 | Token expiry, logout invalidation, OTP brute force setup |
| 🌐 SSRF | 2 | Internal URL injection via community post endpoint |
| **Total** | **20** | |

---

## 🔬 Security Tests Covered

| Test | OWASP Category | Expected Outcome |
|---|---|---|
| Login with valid credentials | API2 | 200 — JWT token returned |
| Login with empty password | API2 | 400 — Validation error |
| JWT None algorithm bypass | API2 | 401 — Should reject (currently fails) |
| Access another user's vehicle | API1 | 403 — Should be forbidden (currently fails) |
| Access another user's order | API1 | 403 — Should be forbidden (currently fails) |
| Negative transfer amount | API3 | 400 — Should reject (currently fails) |
| Mass assignment — isAdmin | API3 | 400 — Should reject (currently fails) |
| SQL injection in login | API3 | 400 — Should reject |
| OTP endpoint — rapid requests | API4 | 429 — Rate limit (currently fails) |
| SSRF via videoURLs | API7 | 400 — Should block internal URLs (currently fails) |

---

## 🔗 Related Repositories

- [`api-pentest-lab`](https://github.com/Uche-James/api-pentest-lab) — Full VAPT report with detailed findings for each vulnerability this collection tests
- [`qa-test-framework-demo`](https://github.com/Uche-James/qa-test-framework-demo) — QA test framework showing complementary manual testing approach

---

## ⚠️ Disclaimer

This collection was built against **OWASP crAPI** — an intentionally vulnerable API designed for security training. All testing was conducted in a local Docker environment. Never run security-focused test collections against systems you do not own or have explicit written permission to test.

---

## 👤 About the Tester

**Anene-Ogbe Uchechukwu James** — Penetration Tester | QA Engineer  
📧 uchejames43@gmail.com | 🔗 [LinkedIn](https://www.linkedin.com/in/uche-james) | 💻 [GitHub](https://github.com/Uche-James)
