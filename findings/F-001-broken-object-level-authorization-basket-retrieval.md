# F-001 — Broken Object Level Authorization (BOLA) in Basket Retrieval

## Summary
An authenticated test account retrieved a different user's shopping basket by changing the basket identifier in the request path. The alternate response identified a different owner while the request continued to use the tester's authenticated session. This behaviour is consistent with Broken Object Level Authorization (BOLA), also commonly described as IDOR.

## Details
- **Target:** Local OWASP Juice Shop training instance
- **Endpoint:** `GET /rest/basket/{basketId}`
- **Method:** `GET`
- **Authentication:** Authenticated test session; Bearer token omitted
- **Status:** Observed in the authorised lab; broader impact remains unassessed
- **Severity:** Provisional; final severity depends on data sensitivity and wider access-control behaviour.

## Evidence
The tester used `GET /rest/user/whoami` to establish that the authenticated test account had user ID `26`. Email and token values are excluded.

### Request A — Own basket
```http
GET /rest/basket/6 HTTP/1.1
Host: 127.0.0.1:3000
Authorization: Bearer [REDACTED]
```

Observed:
- HTTP `200 OK`
- Basket ID `6`
- `UserId` `26`
- Response included products added by the tester's account.

### Request B — Alternate basket identifier
The tester changed only the basket identifier and retained the same authenticated session.

```http
GET /rest/basket/5 HTTP/1.1
Host: 127.0.0.1:3000
Authorization: Bearer [REDACTED]
```

Observed:
- HTTP `200 OK`
- Basket ID `5`
- `UserId` `16`
- Response included different basket product information.

No modification of the other basket was performed.

## Impact
The application returned basket information associated with a different user without enforcing ownership for this object-level request. In a real shopping application, this could disclose another customer's basket contents and shopping interests.

The evidence does **not** demonstrate exposure of payment-card data, credentials, the other user's email address, or the ability to modify another user's basket. These impacts must not be claimed.

## Recommended remediation
- Enforce object-level authorisation on every basket read and write operation.
- Derive user identity from the validated session or token.
- Verify that the requested basket belongs to the authenticated user before returning it.
- Reject unauthorised cross-user access with `403 Forbidden` or a non-disclosing `404 Not Found`.
- Apply ownership checks consistently across related basket endpoints.
- Add automated cross-user authorisation tests using separate test accounts.

Do not rely on unguessable identifiers or frontend restrictions instead of server-side authorisation.

## Limitations and follow-up
This is an intentionally vulnerable training application, not a production engagement. The finding is based on controlled read-only requests and returned owner IDs. Additional testing is needed to map related basket endpoints and determine consistency. Retesting should confirm that a user can retrieve only baskets they are authorised to access.

## Evidence hygiene
Bearer tokens, cookies, passwords, email addresses and other personal data are omitted. Never commit raw Burp exports or screenshots containing session credentials.
