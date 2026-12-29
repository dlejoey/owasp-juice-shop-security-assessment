# F-003 — Sensitive Password Property Exposed by User-Profile API

## Summary

An authenticated request to the current-user endpoint explicitly selecting the `password` property returned a password-related value in the JSON response. The value appeared to be a hexadecimal digest/hash rather than plaintext, but the hashing algorithm and configuration were not established from this observation.

Password hashes are credential material and should not be returned by profile APIs. This is a sensitive object-property disclosure consistent with OWASP API3:2023 Broken Object Property Level Authorization (BOPLA), also described as excessive exposure of a sensitive property.

## Assessment details

- **Target:** Local OWASP Juice Shop training instance
- **Endpoint:** `GET /rest/user/whoami?fields=password`
- **Method:** `GET`
- **Authentication:** Authenticated test account session
- **Observed response:** HTTP `200 OK`
- **Observed property:** `user.password`
- **Scope of evidence:** The response was for the authenticated tester's own account (user ID `26`).
- **Status:** Sensitive property disclosure observed in the authorised lab
- **Severity:** Provisional; do not assign a final severity without considering the application's threat model, hash algorithm, rate controls, and whether other users' records can be queried.

## Evidence

The tester sent:

```http
GET /rest/user/whoami?fields=password HTTP/1.1
Host: 127.0.0.1:3000
Authorization: Bearer [REDACTED]
```

The server returned:

```http
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8
```

The relevant response structure was:

```json
{
  "user": {
    "password": "[REDACTED]"
  }
}
```

The password-related value is deliberately omitted from this report and all public evidence. It must not be copied into notes, screenshots or commits.

## Interpretation

- The API returned a sensitive credential-related property in response to a user-field selection.
- The observed value looked like a hexadecimal hash/digest, not a plaintext password.
- The algorithm, work factor, salt handling and password-storage design were not established from this response alone.
- The test demonstrated retrieval of the authenticated user's own password-related value. It did not demonstrate retrieval of another user's password hash.
- This finding is separate from F-001 and F-002, which concern access to other users' baskets and basket items.

## Potential impact

If this endpoint's response were exposed through a compromised session, client-side script, logs, browser extensions or another information-disclosure path, a password hash could provide material for offline password-cracking attempts. The impact depends substantially on the underlying password-hashing scheme and configuration.

This test does **not** establish that the original plaintext password was disclosed, that another user's credential material is accessible, or that an account was compromised.

## Recommended remediation

- Never include password hashes or password-verifier fields in API responses, including responses to the account owner.
- Use explicit response/data-transfer objects with allowlisted fields rather than allowing client-controlled field selection to expose arbitrary model properties.
- Reject or ignore sensitive properties such as `password`, `passwordHash`, `salt`, reset tokens and authentication secrets in field-selection parameters.
- Add regression tests confirming that password-related properties are absent from all user-profile and user-detail responses.
- Review application logs, caches and client-side state to ensure credential material is not retained or exposed.

## Limitations and follow-up

- Testing was performed only against the local, intentionally vulnerable Juice Shop instance.
- Only the authenticated test account's own response was observed.
- No attempt was made to retrieve another user's password property.
- The exact hash algorithm and resistance to offline guessing were not tested.
- Further verification should focus on safe, non-destructive checks of which user properties the endpoint permits and whether response schemas consistently exclude credential material.

## Evidence hygiene

The original screenshot contained a bearer token, email address and password-related value. The public evidence copy masks all three. Do not commit the original screenshot, raw response value, token, cookie or email address.
