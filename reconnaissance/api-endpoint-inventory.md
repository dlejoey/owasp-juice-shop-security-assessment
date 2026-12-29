# API Endpoint Inventory — Initial Reconnaissance

**Target:** Local OWASP Juice Shop at `http://127.0.0.1:3000`  
**Status:** Preliminary; routes observed through normal application browsing and Burp HTTP history.

| Method | Endpoint observed | Initial purpose / observation | Status |
|---|---|---|---|
| GET | `/rest/user/whoami?fields=email` | Current-user information; guest and authenticated responses differed. | Observed |
| GET | `/rest/user/whoami` | Returned authenticated test account's user ID. | Observed |
| GET | `/rest/basket/6` | Returned tester's basket and product data. | Observed |
| GET | `/rest/basket/5` | Returned a different basket with a different owner ID using the same authenticated session. | Observed; see F-001 |
| POST | `/api/BasketItems/` | Browser request to add an item; JSON body included `ProductId`, `BasketId`, `quantity`. | Observed |
| PUT | `/api/BasketItems/9` | Updated a basket item's quantity; response returned HTTP 200 and quantity 2, later quantity 4 for item 9. | Observed on tester's own basket |
| GET | `/rest/products/search?q=` | Product search route observed. | Observed |
| GET | `/rest/products/24/reviews` | Product review route observed. | Observed |
| GET | `/api/Quantities/` | Quantity-related route; conditional request returned `304 Not Modified`. | Observed |
| GET | `/api/Products/{id}` | Product API route; response included public catalogue fields such as ID, name, description and price. | Observed |

## Basket-item creation observation
A browser-generated request was observed with this body (lab identifiers):

```json
{
  "ProductId": 53,
  "BasketId": "6",
  "quantity": 1
}
```

Replaying the same POST after that item already existed returned `500 Internal Server Error` with a database uniqueness-validation error. This was a duplicate-submission result, not a separate confirmed vulnerability.

## Quantity-update observation
The browser generated a `PUT /api/BasketItems/9` request when the user changed an item's quantity. Its JSON body contained `quantity: 2`; the response returned HTTP `200 OK` and identified basket item `9`, basket `6`, product `52`, and quantity `2`. A later response showed quantity `4` for the same item after another change.

A subsequent `GET /rest/basket/6` refreshed the basket view. Do not confuse that GET with the PUT that performs the update.

## Notes
This is an initial inventory, not a complete API surface map. Add routes only after observing them; do not guess undocumented endpoints. Remove tokens, cookies and personal data from saved evidence.
