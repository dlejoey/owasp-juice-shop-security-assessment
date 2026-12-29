# F-002 — Broken Object Level Authorization (BOLA) in Basket-Item Modification

## Summary

An authenticated test account (user ID `26`) was able to modify a basket item associated with basket ID `5`, which the application identified as belonging to user ID `16`. The tester changed the item identifier in a `PUT` request and received a successful response showing the item remained associated with basket `5` and its quantity was updated.

This is evidence of Broken Object Level Authorization (BOLA) affecting a write operation, also described as an IDOR-style authorization failure.

## Assessment details

- **Target:** Local OWASP Juice Shop training instance
- **Endpoint:** `PUT /api/BasketItems/{itemId}`
- **Observed item:** `8`
- **Method:** `PUT`
- **Authenticated test account:** User ID `26`
- **Associated basket owner:** User ID `16` (established from the previously captured `GET /rest/basket/5` response)
- **Observed response:** HTTP `200 OK`
- **Updated field:** `quantity`
- **Status:** Verified in the authorised lab based on correlated request and response evidence
- **Severity:** Provisional. Final severity depends on the wider impact and business context.

## Evidence and observations

### 1. Establishing the authenticated user's identity

The authenticated test account was identified through `GET /rest/user/whoami` as user ID `26`. Authentication token and personal account details are intentionally omitted.

### 2. Establishing the basket owner

A request made using the same authenticated session:

```http
GET /rest/basket/5 HTTP/1.1
Host: 127.0.0.1:3000
Authorization: Bearer [REDACTED]
```

returned HTTP `200 OK` and JSON identifying:
- Basket ID: `5`
- `UserId`: `16`

### 3. Updating an item associated with that basket

The tester changed the item identifier in the update request to `8`. The captured request was:

```http
PUT /api/BasketItems/8 HTTP/1.1
Host: 127.0.0.1:3000
Authorization: Bearer [REDACTED]
Content-Type: application/json

{
  "quantity": 2
}
```

The response returned HTTP `200 OK` and JSON identifying:
- Basket item ID: `8`
- Product ID: `4`
- Basket ID: `5`
- Quantity: `2`

The same authenticated session was used. Correlating the response's Basket ID `5` with the basket-owner response establishes that the updated item was associated with user ID `16`, not the authenticated test account (user ID `26`).

No further modification was performed after collecting this evidence.

## Security impact

An authenticated user may be able to change another user's basket item quantity without being authorised to modify that basket. In a real shopping application, this could allow tampering with another customer's intended order contents or quantities and could affect checkout expectations.

The evidence demonstrates a quantity update on an item associated with another user's basket. It does **not** establish payment manipulation, completed purchases, financial loss, or access to the other user's credentials or payment information. Those impacts must not be claimed.

## Recommended remediation

- Enforce object-level authorisation on every basket-item read, update and delete operation.
- Derive the requesting user's identity from the validated authentication context.
- Before updating a basket item, load its parent basket and verify that the basket belongs to the authenticated user.
- Reject unauthorised cross-user modifications with an appropriate `403 Forbidden` or non-disclosing `404 Not Found` response.
- Apply ownership checks consistently across all basket and basket-item endpoints.
- Add automated tests that attempt to read and modify another test account's basket items.

Do not rely on the secrecy or unpredictability of basket-item identifiers or frontend restrictions instead of server-side authorisation.

## Limitations and follow-up

- This is an intentionally vulnerable training application, not a production client engagement.
- The finding is based on correlated responses from the same authenticated lab session: `whoami`, basket `5`, and the update response for item `8`.
- No further cross-user modifications are necessary to demonstrate the issue.
- Retesting should confirm that a user cannot update a basket item belonging to a different account.

## Evidence hygiene

Bearer tokens, cookies, passwords, email addresses and other personal data are redacted or omitted. Never commit raw Burp exports or screenshots containing session credentials.
