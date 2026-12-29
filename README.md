# Independent Web & API Security Assessment — OWASP Juice Shop

**Status:** In progress  
**Type:** Authorised training-lab assessment  
**Target:** `http://127.0.0.1:3000`  
**Tools:** Kali Linux, Burp Suite Community Edition, Firefox and Docker

OWASP Juice Shop is an intentionally vulnerable training application. This is not a commercial client engagement.

## Progress
- [x] Deploy local target and verify availability.
- [x] Begin web/API reconnaissance.
- [x] Compare guest and authenticated current-user responses.
- [x] Observe BOLA in basket retrieval (F-001).
- [x] Observe basket-item creation request structure.
- [x] Identify basket-item quantity update.
- [x] Verify BOLA in basket-item modification (F-002).
- [ ] Complete API endpoint inventory.
- [x] Conduct a negative mass-assignment test on `POST /profile` (`role=admin` did not change the account role).
- [x] Inspect authenticated `GET /rest/user/whoami` response properties; `role` was not present in the observed response.
- [x] Confirm mass assignment during registration: `POST /api/Users` accepted client-supplied `role: admin` (F-004).
- [x] Verify the new account retained the `admin` role after login.
- [x] Access the Administration page and observe Registered Users and Customer Feedback panels (26 users, 8 feedback entries); no records modified.
- [x] Inspect the administrator page's supporting API requests: `GET /rest/user/authentication-details/` and `GET /api/Feedbacks/` (observed as admin; no records changed).
- [x] Inspect `GET /api/Feedbacks/` response properties: user reference, feedback ID, comment, rating and timestamps (read-only).
- [x] Confirm `GET /api/Feedbacks/` is also readable with a customer session; recorded as intended feedback-carousel access, not a separate finding.
- [x] Inspect the registered-user response schema from `GET /rest/user/authentication-details/`; password values appeared masked in the captured response.
- [x] Verify BFLA: a customer-role session received `200 OK` from `GET /rest/user/authentication-details/` (F-005).
- [ ] Continue property-level authorization testing.
- [ ] Complete final report and retest recommendations.

## Current findings
| ID | Finding | Endpoint | Status |
|---|---|---|---|
| F-001 | Broken Object Level Authorization (BOLA) — basket retrieval | `GET /rest/basket/{basketId}` | Observed in lab |
| F-002 | Broken Object Level Authorization (BOLA) — basket-item modification | `PUT /api/BasketItems/{itemId}` | Verified in lab |
| F-003 | Sensitive password property exposure | `GET /rest/user/whoami?fields=password` | Observed in lab; own account only |
| F-004 | Mass assignment during registration allows administrator role assignment | `POST /api/Users` | Confirmed; admin role verified after login |
| F-005 | Broken Function Level Authorization — customer can access registered-user details | `GET /rest/user/authentication-details/` | Confirmed in lab; customer role verified |
| F-006 | SQL injection in product search | `GET /rest/products/search?q=` | Confirmed by SQL syntax disruption and query disclosure; impact not exploited |

## Repository structure
- `scope/assessment-scope.md`
- `reconnaissance/api-endpoint-inventory.md`
- `findings/`
- `evidence/` — sanitised evidence only
- `final-report/`

## Evidence handling
Never commit bearer tokens, cookies, passwords, email addresses or other personal data. Sanitise evidence before publication.

## Disclaimer
Testing is restricted to the local Juice Shop instance controlled by the tester. No external systems or real users are in scope. Do not present lab findings as findings in another product.
