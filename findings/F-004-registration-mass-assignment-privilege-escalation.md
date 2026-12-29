# F-004 — Mass Assignment During Registration Allows Administrator Role Assignment

## Summary

The registration endpoint accepted an additional `role` property supplied by the client. The tester added `"role": "admin"` to an otherwise valid registration request. The server created the account and returned a successful response identifying the new account's role as `admin`.

This is a mass-assignment vulnerability resulting in broken object property-level authorisation (BOPLA) and privilege escalation.

## Assessment details

- **Target:** Local OWASP Juice Shop training instance
- **Endpoint:** `POST /api/Users`
- **Method:** `POST`
- **Response:** `201 Created`
- **Created account ID:** `27`
- **Unexpected property:** `role`
- **Returned role:** `admin`
- **Status:** Confirmed in the authorised lab
- **Severity:** High (provisional for this lab); production severity depends on the application's privileges and exposed administrative functions.

## Evidence

The standard registration request contained account-registration fields such as email, password, password confirmation, security question and security answer. The tester added an additional property to the JSON request body:

```json
{
  "role": "admin"
}
```

Sensitive registration values are intentionally omitted from this report.

The server returned:

```http
HTTP/1.1 201 Created
Location: /api/Users/27
Content-Type: application/json
```

The response JSON identified the newly created account with:
- `id`: `27`
- `role`: `admin`
- `isActive`: `true`
- An administrator-specific default profile image path.

The response itself confirms that the server assigned the administrator role to the newly created account. No additional privileged actions were performed.

## Security impact

An unauthenticated registrant can supply a protected account property and have the application create an administrator account. In a real application, this could allow an attacker to gain administrative access, bypass intended role assignment and compromise application data or functionality.

The test demonstrates administrator-role assignment at account creation. It does not document access to any further administrative functions or impact outside the local training application.

## Root cause

The registration endpoint appears to accept client-supplied properties that should be controlled exclusively by the server. The server should not trust a client-provided role during public account registration.

## Recommended remediation

- Use an explicit allowlist of fields accepted during public registration.
- Ignore or reject protected properties such as `role`, `isAdmin`, `isActive` and other privilege-bearing attributes when supplied by the client.
- Assign the default role (for example, `customer`) server-side after successful registration.
- Use dedicated request DTOs/schemas so database model properties are not automatically mass-assigned from request JSON.
- Add automated tests proving that registration cannot create administrator or other privileged accounts, even when extra properties are supplied.
- Review other create/update endpoints for the same unsafe mass-assignment pattern.

## Limitations

- This is an intentionally vulnerable local training application, not a production client engagement.
- The evidence is a successful `201 Created` response with the new account's role returned as `admin`.
- The test used a disposable lab account.
- No additional administrative actions or destructive tests were performed.

## Evidence hygiene

Email addresses, passwords, password confirmation values, security-question answers, session cookies and authentication tokens are omitted. Do not commit the raw Burp request or unredacted screenshots.


## Post-registration verification

After receiving the `201 Created` response, the tester authenticated with the newly created disposable account and opened its profile page. The profile displayed `Role: admin`. The Juice Shop interface also displayed its successful **Admin Registration** challenge notification. This confirms that the administrator role persisted and was effective after login, rather than appearing only in the registration response.

No further administrative actions were performed.


## Administrative access verification

After authenticating with the newly created account, the tester opened the local application's administration route:

```text
http://localhost:3000/#/administration
```

The application displayed the Administration page and a successful "Admin Section" challenge notification. The visible interface contained **Registered Users** and **Customer Feedback** panels. The page indicated 26 registered-user records and 8 feedback records.

This confirms that the mass-assigned administrator role provided access to an administrative section, not merely that the profile displayed the word `admin`. The tester did not open individual user records, delete feedback, or modify administrative data. The raw screenshots are not included because they display account identifiers and email addresses.



## Administration API impact evidence

Burp HTTP history showed that the Administration page generated two further API requests while the tester was authenticated with the mass-assigned administrator account:

- `GET /rest/user/authentication-details/` returned `200 OK` with a JSON list of registered-user records and account-related properties. The captured response visibly included fields such as user ID, username, email, a masked password field, role, deluxe token, last-login IP, profile-image path, TOTP-secret field, active status and timestamps. Sensitive values are not reproduced in this report.
- `GET /api/Feedbacks/` returned `200 OK` with JSON used by the Customer Feedback panel.

This extends the impact evidence: the privilege-escalated account could access the Administration page and the API data used to populate its Registered Users and Customer Feedback panels. Because the requests were made as an administrator, their successful responses are recorded as impact evidence for F-004, not as separate authorisation failures. No individual user records or feedback entries were modified or opened for further inspection.

The raw screenshot is excluded because it contains an active session token and account information.


## Customer feedback response inspection

The tester selected `GET /api/Feedbacks/` in Burp HTTP history. The endpoint returned HTTP `200 OK` and JSON feedback records associated with multiple users. Observed record properties included `UserId`, `id`, `comment`, `rating`, `createdAt`, and `updatedAt`. This supports the impact observation that the newly elevated administrator can view the customer-feedback data used by the administration dashboard. Access to this panel while authenticated as an administrator is recorded as expected role functionality, not as a separate vulnerability. No records were changed or deleted, and user-identifying information is omitted from this report.


### Registered-user response field inspection

The tester inspected the JSON response to `GET /rest/user/authentication-details/` returned while authenticated as the administrator. The visible object schema included user ID, username, email, password, role, deluxe token, last-login IP, profile-image path, TOTP secret, active status and account timestamps. In the screenshot, password values were masked with asterisks; the visible deluxe-token, last-login-IP and TOTP-secret values were empty. No other users' identifying values or credential values are reproduced here.

This confirms that the administrator view receives a broad registered-user data structure. It does **not** establish that the endpoint leaked other users' actual password hashes or TOTP secrets. Since this was an administrator-authorised request, it is impact context for F-004 rather than a separate vulnerability finding.
