# Assessment Scope and Rules of Engagement

## Objective
Assess the locally deployed OWASP Juice Shop to practise a structured web application and API security assessment.

## Authorised target
- Application: OWASP Juice Shop
- URL: `http://127.0.0.1:3000`
- Deployment: Docker inside the tester's Kali Linux virtual machine
- Tools: Firefox, Burp Suite Community Edition and local testing utilities

## In scope
- Manual application reconnaissance.
- Capturing and reviewing browser HTTP traffic.
- Identifying API endpoints, methods, parameters, request bodies and response formats.
- Testing authentication and authorisation using tester-controlled accounts.
- Controlled, non-destructive verification of suspected access-control and data-exposure issues.
- Recording sanitised evidence and recommending remediation.

## Out of scope
- Public websites, external hosts, third-party services or systems outside the local Juice Shop deployment.
- Playday or any real application without explicit written authorisation and an agreed scope.
- Denial-of-service, destructive testing, bulk data extraction or high-volume automated attacks.
- Modifying or deleting another user's data where read-only verification is sufficient.
- Publishing credentials, tokens, cookies, passwords, email addresses or other personal data.

## Rules
1. Use test accounts and test data only.
2. Sanitise Burp evidence before sharing or publishing.
3. Use the minimum request changes needed to verify an issue.
4. Stop testing once sufficient evidence has been collected.
5. Distinguish observed facts from assumptions.
6. Do not extrapolate Juice Shop results to real applications.

## Current status
The local target responds successfully. Initial reconnaissance identified REST and API-style routes. A basket ownership-control issue has been observed and recorded as F-001; the broader assessment remains in progress.
