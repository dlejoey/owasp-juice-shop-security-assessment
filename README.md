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
- [x] Observe BOLA behaviour in basket retrieval (F-001).
- [x] Observe basket-item creation request structure.
- [x] Identify basket-item quantity update: `PUT /api/BasketItems/9`.
- [x] Observe item 9 in basket 6 updated from quantity 2 to 4.
- [ ] Verify whether the other basket-item ID reportedly modified belongs to a different user.
- [ ] Complete API endpoint inventory.
- [ ] Assess additional API security controls.
- [ ] Complete final report and retest recommendations.

## Current findings
| ID | Finding | Endpoint | Status |
|---|---|---|---|
| F-001 | Broken Object Level Authorization (BOLA) — basket retrieval | `GET /rest/basket/{basketId}` | Observed in lab; wider impact not assessed |
| F-002 | Potential BOLA in basket-item modification | `PUT /api/BasketItems/{itemId}` | Unverified; cross-user ownership not yet established |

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
