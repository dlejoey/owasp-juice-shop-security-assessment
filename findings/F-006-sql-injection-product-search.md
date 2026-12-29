# F-006 — SQL Injection in Product Search

## Summary

The product-search endpoint incorporates the user-controlled search parameter into a SQL query without safely handling SQL syntax characters. A controlled test using a quote followed by a semicolon caused a SQLite syntax error. The error response disclosed the SQL statement being executed and showed the supplied characters breaking out of the intended search-string context.

This is strong error-based evidence of SQL injection in the local OWASP Juice Shop training application. The same response also exposes internal database query details.

## Assessment details

- **Target:** Local OWASP Juice Shop training instance
- **Endpoint:** `GET /rest/products/search`
- **Parameter:** `q`
- **Method:** `GET`
- **Test input:** `%27%3B` (URL-encoded quote followed by semicolon)
- **Response:** `500 Internal Server Error`
- **Database indicator:** `SQLITE_ERROR`
- **Status:** Confirmed in the authorised local lab by SQL syntax disruption and query disclosure
- **Severity:** High (provisional; full impact was not tested and should not be inferred from this proof alone)

## Evidence

### Baseline

A normal search request using `q=apple` returned HTTP `200 OK` with matching product records in JSON.

### Single-quote observation

A request using `q=%27` returned HTTP `200 OK` with an empty result array. No SQL error was returned in that test.

### Syntax-disruption test

The tester then sent:

```http
GET /rest/products/search?q=%27%3B HTTP/1.1
Host: localhost:3000
```

The server returned:

```http
HTTP/1.1 500 Internal Server Error
Content-Type: application/json
```

The JSON error included:
- A SQLite syntax error reported near the injected quote.
- Error code `SQLITE_ERROR`.
- The SQL statement constructed by the application.

The returned SQL showed the user-supplied characters placed directly inside the query's `LIKE` expression, disrupting the intended string literal. The exact SQL text is not reproduced here because the report's key evidence is the database syntax error and disclosure of the constructed statement.

## Security impact

Unsafe construction of SQL from user-controlled search input can allow an attacker to alter the meaning of a database query. Depending on the database driver, query construction and application privileges, SQL injection can expose or affect data beyond the intended search results.

This assessment demonstrated SQL syntax disruption and disclosure of the constructed query. It did **not** attempt to extract database contents, access other tables, bypass authentication, or modify/delete records. Those impacts are therefore not claimed.

The error response also reveals internal database implementation details that should not be returned to clients.

## Recommended remediation

- Use parameterised SQL queries or the ORM's parameter-binding facilities for all user-supplied search values.
- Do not concatenate the `q` parameter into SQL text.
- Return a generic client-facing error rather than raw database errors or SQL statements.
- Log detailed database exceptions server-side only, with appropriate access controls.
- Add automated tests using quotes, semicolons and other SQL syntax characters to confirm input is treated strictly as data.
- Review other endpoints that construct SQL from user-controlled parameters.

## Limitations

- This is an intentionally vulnerable local training application, not a production client engagement.
- The finding is supported by SQL syntax disruption and query disclosure.
- No database extraction, record modification, deletion or broader exploitation was attempted.
- The severity is provisional until impact is assessed within an explicitly authorised scope.

## Evidence hygiene

Do not commit raw Burp requests or screenshots containing Bearer tokens, cookies, emails or other personal information. Sanitised evidence should retain the request path and test parameter while redacting authentication material.
