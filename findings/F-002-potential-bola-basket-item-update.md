# F-002 — Potential BOLA in Basket-Item Modification (Unverified)

## Current status
**Hypothesis only — do not report as a confirmed vulnerability yet.**

The tester observed a successful quantity update on their own basket item using:

```http
PUT /api/BasketItems/9 HTTP/1.1
Host: 127.0.0.1:3000
Authorization: Bearer [REDACTED]
Content-Type: application/json

{
  "quantity": 2
}
```

The response returned HTTP `200 OK` and JSON indicating:
- Basket item ID: `9`
- Basket ID: `6`
- Product ID: `52`
- Quantity: `2`

A later response for the same item showed quantity `4`. This demonstrates normal update behaviour for the tester's own basket item.

The tester also reports changing a different item identifier and successfully changing its quantity. The available screenshots do not establish that this second item belonged to a different user's basket.

## What is required to confirm BOLA
A BOLA finding requires evidence that the same authenticated user can modify an object owned by a different user without authorisation.

Before further changes:
1. Preserve the relevant HTTP history entries and responses.
2. Identify the alternate basket-item ID already changed.
3. Establish the basket ID and owner ID associated with that item from existing response data.
4. Confirm which authenticated test account sent the PUT request.
5. Do not modify additional records simply to strengthen the evidence.

If existing evidence does not establish ownership, mark this issue unverified and do not claim cross-user modification.

## Potential impact if confirmed
If an authenticated user can update another user's basket item, this could allow unauthorised tampering with another customer's basket contents or quantities. Actual impact must be based on verified behaviour.

## Recommended remediation if confirmed
Enforce object-level authorisation on every basket-item read, update and delete operation. Verify that the basket item belongs to a basket owned by the authenticated user before changing it. Add automated cross-user authorisation tests.

## Evidence hygiene
Do not include bearer tokens, cookies, passwords, email addresses or raw Burp exports in public evidence.
