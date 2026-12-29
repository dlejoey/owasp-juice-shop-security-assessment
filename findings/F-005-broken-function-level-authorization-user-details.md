# F-005 — Broken Function Level Authorization on Registered-User Details Endpoint

## Summary

An authenticated account with the ordinary `customer` role was able to call the registered-user details endpoint and receive a successful response containing a list of user records. The endpoint is used by the Administration interface to populate registered-user information.

This is consistent with Broken Function Level Authorization (BFLA): the server did not enforce the administrator-only role requirement for this function.

## Assessment details

- **Target:** Local OWASP Juice Shop training instance
- **Endpoint:** `GET /rest/user/authentication-details/` (the captured request was also sent without the trailing slash)
- **Method:** `GET`
- **Test identity:** Authenticated customer account
- **Role verification:** A subsequent request using the same Repeater authentication session, `GET /rest/user/whoami?fields=role`, returned `{"user":{"role":"customer"}}`
- **Observed response:** HTTP `200 OK` from the registered-user details endpoint
- **Status:** Confirmed in the authorised local lab
- **Severity:** High (provisional; assess actual returned fields and deployment context before assigning a production severity)

## Evidence

### 1. Verify the requesting account's role

Using the same Repeater session that was used to call the registered-user details endpoint, the tester sent:

```http
GET /rest/user/whoami?fields=role HTTP/1.1
Host: 127.0.0.1:3000
Authorization: Bearer [REDACTED]
```

The server returned HTTP `200 OK`:

```json
{
  "user": {
    "role": "customer"
  }
}
```

### 2. Call the administration-related endpoint as that customer

With that customer-authenticated session, the tester requested:

```http
GET /rest/user/authentication-details/ HTTP/1.1
Host: 127.0.0.1:3000
Authorization: Bearer [REDACTED]
```

The server returned HTTP `200 OK` with a JSON list of registered-user records. The response included user-object fields such as user ID, username, email, role, password, deluxe token, last-login IP, profile-image path, TOTP-secret field, account-active status and timestamps.

In the captured response, password values appeared masked with asterisks; visible deluxe-token, last-login-IP and TOTP-secret fields in the inspected record were empty. This report does not claim that actual password hashes or TOTP secrets for other users were disclosed.

The response contained registered-user information beyond the requesting customer's own profile. Specific users' personal values are intentionally omitted.

## Security impact

An ordinary authenticated customer could access an administration-related function and retrieve a list of registered-user records. Depending on the fields populated in a deployment, this could expose user-account metadata and personal information to users who should not have access to the administrative function.

The evidence does not establish that customers can modify users, reset passwords, retrieve actual password hashes from this endpoint, or take other administrative actions. Those impacts are not claimed.

## Recommended remediation

- Enforce administrator authorisation on the server for the registered-user details function.
- Deny customer-role requests with an appropriate `403 Forbidden` response (or a non-disclosing `404 Not Found` where appropriate).
- Do not rely on hiding the Administration page or its menu item in the frontend.
- Return only the minimum fields needed by the administrative interface.
- Avoid including password hashes, TOTP secrets, recovery answers, tokens or other authentication secrets in user-list responses, even for administrators.
- Add automated role-based access-control tests that verify customers cannot invoke administrator-only endpoints.

## Limitations

- This is an intentionally vulnerable local training application, not a production client engagement.
- The observed customer request returned HTTP `200 OK` and registered-user data.
- The customer's role was verified as `customer` using the same Repeater session.
- Password values were masked in the captured user-list response; no password hash disclosure for other users is claimed.
- No user records were modified or deleted.

## Evidence hygiene

Do not commit raw Burp exports or screenshots containing bearer tokens, cookies, email addresses or other users' personal data. Sanitised evidence should retain only the request path, status code, role verification and redacted response structure.
