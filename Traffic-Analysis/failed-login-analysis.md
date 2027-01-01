# OWASP Juice Shop – Failed Login HTTP Traffic Analysis

## 1. Objective

To examine how OWASP Juice Shop handles unsuccessful authentication attempts by analysing HTTP traffic using Burp Suite Community Edition.

## 2. Testing Environment

- Application: OWASP Juice Shop
- Target: https://demo.owasp-juice.shop
- Browser: Mozilla Firefox
- Interception Tool: Burp Suite Community Edition
- Testing Type: Passive HTTP traffic analysis

## 3. HTTP Request Analysis

**Request Method:** POST

**Request Endpoint:** `/rest/user/login`

**Protocol:** HTTP/2

**Content-Type:** application/json

The request contained an email address and an intentionally incorrect password.

## 4. HTTP Response Analysis

**Response Status:** HTTP/2 401 Unauthorized

Important response headers:

| Header | Observed Value |
|---|---|
| Content-Type | text/html; charset=utf-8 |
| Content-Length | 26 |
| Access-Control-Allow-Origin | * |
| Server | Heroku |
| X-Content-Type-Options | nosniff |
| X-Frame-Options | SAMEORIGIN |

**Response Body:**

`Invalid email or password.`

## 5. Security Observations

- The application rejected the unsuccessful authentication attempt.
- HTTP 401 Unauthorized was returned.
- The error message does not explicitly identify whether the email or password was incorrect.
- No authentication token was observed in the failed-login response.
- The response contains security-related headers, including X-Content-Type-Options and X-Frame-Options.

## 6. Preliminary Assessment

The application demonstrates expected behaviour for an unsuccessful login attempt.

The generic authentication error message reduces information disclosure that could otherwise assist account enumeration.

However, additional testing is necessary to assess rate limiting, brute-force protection, account lockout, and other authentication controls.

## 7. Testing Limitations

- Testing was performed against the public OWASP Juice Shop demo.
- Only one unsuccessful login response was examined.
- No automated password guessing or brute-force testing was performed.
- No confirmed authentication vulnerability was established.

## 8. Evidence Screenshots

### Failed Login Request
![Failed Login Request](screenshots/failed-login-request.png)

### Failed Login Response
![Failed Login Response](screenshots/failed-login-response.png)
