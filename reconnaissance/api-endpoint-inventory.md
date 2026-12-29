# API Endpoint Inventory — Initial Reconnaissance

**Target:** Local OWASP Juice Shop at `http://127.0.0.1:3000`  
**Status:** Preliminary; routes observed through normal application browsing and Burp HTTP history.

| Method | Endpoint observed | Initial purpose / observation | Status |
|---|---|---|---|
| GET | `/rest/user/whoami?fields=email` | Current-user information; guest and authenticated responses differed. | Observed |
| GET | `/rest/user/whoami` | Returned authenticated test account's user ID. | Observed |
| GET | `/rest/basket/6` | Returned tester's basket and product data. | Observed |
| GET | `/rest/basket/5` | Returned basket ID 5 and `UserId: 16` when requested with the authenticated test session (user 26). | BOLA read evidence; see F-001 |
| POST | `/api/BasketItems/` | Browser request to add an item; JSON body included `ProductId`, `BasketId`, `quantity`. | Observed |
| PUT | `/api/BasketItems/9` | Updated tester's own basket item; item 9 in basket 6, product 52, quantity observed changing from 2 to 4. | Normal own-basket update observed |
| PUT | `/api/BasketItems/8` | Updated item 8; response identified product 4, basket 5, quantity 2. Basket 5 was identified as owned by user 16 while tester was authenticated as user 26. | BOLA write evidence; see F-002 |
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

## Quantity-update observations

The browser generated `PUT /api/BasketItems/9` when the tester changed an item in their own basket. Its JSON body contained `quantity: 2`; the response returned HTTP `200 OK` and identified item `9`, basket `6`, product `52`, quantity `2`. A later response for item `9` showed quantity `4`.

A separate request, `PUT /api/BasketItems/8`, returned HTTP `200 OK` and identified item `8`, basket `5`, product `4`, quantity `2`. A previously captured `GET /rest/basket/5` response identified basket `5` as belonging to user `16`; the authenticated tester was user `26`. This correlated evidence supports F-002, BOLA in basket-item modification.

A subsequent `GET /rest/basket/6` refreshed the tester's basket view. Do not confuse that GET with the PUT that performs an item update.

## Notes

This is an initial inventory, not a complete API surface map. Add routes only after observing them; do not guess undocumented endpoints. Remove tokens, cookies and personal data from saved evidence.


## Profile-property testing observation

The tester inspected the profile page and observed that username and profile-image settings are editable through separate profile controls. The `POST /profile` form submission normally contained `username=joey`. A controlled test submitted:

```text
username=joey&role=admin
```

The server responded with `302 Found` and redirected to `/profile`. After checking the profile, the role remained `customer` and the username remained `joey`. This is a negative test for role modification through this form: no privilege change was observed. The redirect alone does not prove the `role` parameter was processed. This result does not establish that all user or API update routes enforce property-level authorisation.


## User-property reconnaissance

An authenticated `GET /rest/user/whoami` request returned HTTP `200 OK` and a JSON `user` object containing the observed properties `id`, `email`, `lastLoginIp`, and `profileImage`. The observed values included test-account user ID `26`, `lastLoginIp: 0.0.0.0`, and a default profile-image path. The email value is intentionally omitted from this public record. The `role` property was not present in this response.

A separate negative test submitted `username=joey&role=admin` to `POST /profile`; the response redirected to `/profile` and the profile continued to show role `customer`. No role change was observed through this form. These observations do not establish a BOPLA vulnerability; they provide baseline evidence for further property-level testing.


## Role-property retrieval observation

An authenticated request to `GET /rest/user/whoami?fields=role` returned HTTP `200 OK` and JSON containing the current test user's role:

```json
{
  "user": {
    "role": "customer"
  }
}
```

This is a self-profile read: the authenticated user retrieved their own role, which matched the expected customer role. It is recorded as reconnaissance, **not** as a vulnerability. The response alone does not demonstrate unauthorised property access or modification.


## Password-property response observation

An authenticated request to `GET /rest/user/whoami?fields=password` returned HTTP `200 OK` and a JSON `user.password` property containing a password-related hexadecimal-looking value. The value is redacted from this repository. The response was for the authenticated tester's own account (user ID `26`). The algorithm was not identified, and no other user's credential material was retrieved. See [F-003](../findings/F-003-sensitive-password-property-exposure.md).


## Registration mass-assignment observation

The tester inspected the standard registration request to `POST /api/Users`, which included registration fields (email, password, passwordRepeat, securityQuestion and securityAnswer). An additional top-level `role: admin` property was then supplied in a controlled registration request using a disposable lab account. The server returned `201 Created`, a `Location: /api/Users/27` header, and a JSON response identifying the created account as `id: 27`, `role: admin`, and `isActive: true`. This confirms client-controlled role assignment through registration in the local lab. See [F-004](../findings/F-004-registration-mass-assignment-privilege-escalation.md).

Sensitive registration values and session material are not recorded here.


## Registration role persistence verification

The tester subsequently logged into the newly created disposable account; the profile page displayed `Role: admin`, and the application displayed the Admin Registration challenge as solved. This confirms the assigned role persisted after authentication. No administrative actions beyond viewing the profile were performed.


## Administration page access observation

After the test account was registered with the extra `role: admin` property and authenticated, the tester navigated to `/#/administration`. The page displayed the Administration view with Registered Users and Customer Feedback panels. Pagination showed 1–10 of 26 registered users and 1–8 of 8 feedback entries. The application displayed a successful Admin Section challenge notification. Individual records were not opened or modified. This is impact verification for F-004; inspect Burp HTTP history next to identify the API requests backing these panels.


## Administration API reconnaissance

While viewing the Administration page as the newly elevated administrator account, Burp HTTP history showed these requests:

| Method | Endpoint | Status | Observation |
|---|---|---:|---|
| GET | `/rest/user/authentication-details/` | 200 | JSON response containing a list of registered-user records and account-related properties. The screenshot showed fields including user ID, username, email, password (masked in the displayed response), role, deluxe token, last-login IP, profile-image path, TOTP secret, account-active status and timestamps. Sensitive values are not copied into this inventory. |
| GET | `/api/Feedbacks/` | 200 | JSON response supplying the Customer Feedback panel. |

These requests were generated by the Administration page while authenticated as an administrator. Their availability to an administrator is an observed application behaviour and is not, on its own, a separate vulnerability finding. The observation supports the practical impact of F-004: successful privilege escalation allowed access to the administration interface and its registered-user and customer-feedback panels.

The captured screenshot contains session and account information; do not publish it without redaction.


### Customer feedback API response

The tester inspected the response to `GET /api/Feedbacks/` while authenticated as the administrator. The response returned HTTP `200 OK` and contained feedback records associated with multiple users. The visible record properties included `UserId`, `id`, `comment`, `rating`, `createdAt`, and `updatedAt`. This is consistent with the Customer Feedback administration panel. It is recorded as observed administrator functionality and impact context for F-004, not as a separate access-control vulnerability. No feedback records were modified or deleted. User-identifying details are intentionally omitted.


### Registered-user response field inspection

The tester inspected the response to `GET /rest/user/authentication-details/` without opening individual user records. The visible JSON schema included properties for user ID, username, email, password, role, deluxe token, last-login IP, profile-image path, TOTP secret, active status, and account timestamps (created, updated, deleted and last-login time). In the captured response, password values were represented by asterisks and the visible deluxe-token, last-login-IP and TOTP-secret values were empty. No individual users' values are reproduced in this inventory.

**Interpretation:** the endpoint exposes a broad registered-user object structure to the authenticated administrator. The screenshot shows masked password values; it does not establish that actual passwords or hashes for other users were returned. Because this request was made by an administrator, the response is recorded as impact/reconnaissance evidence for F-004, not as a separate access-control vulnerability. Further conclusions require evidence of what a lower-privileged account can access, which is outside this administrator-only observation.


## Customer-role access-control test of registered-user endpoint

A request to `GET /rest/user/authentication-details/` made with the ordinary customer-authenticated Repeater session returned HTTP `200 OK` and a JSON list of registered-user records. The role for the same Repeater authentication session was verified immediately afterwards using `GET /rest/user/whoami?fields=role`, which returned `{"user":{"role":"customer"}}`. The registered-user response included user-object fields such as ID, username, email, role, masked password, deluxe-token, last-login-IP, profile-image, TOTP-secret, active-status and timestamps. Specific users' values are not reproduced. This supports F-005, BFLA on the registered-user details endpoint. The captured password values appeared masked; no disclosure of other users' actual hashes is claimed.


## Customer-role access to feedback collection

The tester used the ordinary customer-authenticated session to request `GET /api/Feedbacks/`. The endpoint returned HTTP `200 OK` with feedback records associated with multiple user IDs. This is recorded as an observation, **not a BFLA finding**: the Juice Shop server implementation explicitly allows collection-level GET requests for the feedback carousel, while applying an authentication guard to the individual feedback resource route (`/api/Feedbacks/:id`). No feedback records were changed or deleted.


## Product search input-handling test

The tester examined `GET /rest/products/search?q=...`. A baseline `q=apple` request returned `200 OK` with matching products. A single quote (`q=%27`) returned `200 OK` and an empty result. A controlled quote-plus-semicolon input (`q=%27%3B`) returned `500 Internal Server Error`, `SQLITE_ERROR`, and a database syntax error near the injected quote; the response also disclosed the SQL statement constructed by the application. This is documented as F-006, SQL injection evidence in the local lab. No data extraction or modification was attempted.
