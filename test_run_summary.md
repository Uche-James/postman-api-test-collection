# Test Run Summary — crAPI Security Collection

**Collection:** crAPI Security Test Collection  
**Tester:** Anene-Ogbe Uchechukwu James  
**Date:** May 2026  
**Environment:** crAPI Local (Docker — http://localhost:8888)  
**Postman Version:** Latest  

---

## Execution Summary

| Metric | Count |
|---|---|
| Total Requests | 20 |
| Tests Passed | 9 |
| Tests Failed | 11 |
| Pass Rate | 45% |
| Total Test Scripts | 38 |
| Vulnerabilities Confirmed | 9 |

---

## Findings Confirmed via Collection

| Severity | Count | Findings |
|---|---|---|
| 🔴 Critical | 2 | BOLA (4 endpoints), Empty password bypass |
| 🟠 High | 3 | JWT None algorithm, Mass assignment, Negative quantity |
| 🟡 Medium | 2 | OTP brute force, SSRF (2 vectors) |

---

## Key Observations

- **BOLA is pervasive** — affects vehicle, location, and order endpoints. All 4 cross-user access tests confirmed the vulnerability
- **Authentication has two critical gaps** — empty password accepted and JWT None algorithm not rejected
- **Input validation is partially implemented** — SQL injection and XSS in VIN are blocked, but mass assignment and negative values are not
- **Rate limiting is absent** on the OTP endpoint — brute force of 4-digit OTP is trivial
- **SSRF confirmed** — server fetches user-supplied URLs including cloud metadata endpoints and exposes response data in error messages

---

## Notes on Automated Test Scripts

Each request in this collection includes Postman test scripts that:
- Assert the expected HTTP status code
- Check response body for absence of sensitive data
- Log `VULNERABILITY FOUND` or `CRITICAL VULNERABILITY` warnings to the Postman console when issues are detected
- Save tokens and object IDs as collection variables for chained requests

This makes the collection **self-documenting** — running it produces a clear pass/fail record that maps directly to the findings in the [`api-pentest-lab`](https://github.com/Uche-James/api-pentest-lab) report.

---

## Related Repository

Full VAPT report with detailed methodology, CVSS scores, and remediation guidance for all findings confirmed by this collection:  
👉 [api-pentest-lab](https://github.com/Uche-James/api-pentest-lab)
