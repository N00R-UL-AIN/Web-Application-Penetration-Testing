# OWASP Juice Shop – Login HTTP Traffic Analysis

## 1. Objective

To analyse the HTTP request and response associated with user authentication in OWASP Juice Shop using Burp Suite Community Edition.

## 2. Testing Environment

- Application: OWASP Juice Shop
- Target: https://demo.owasp-juice.shop
- Browser: Mozilla Firefox
- Interception Tool: Burp Suite Community Edition
- Testing Type: Passive HTTP traffic analysis

## 3. Login Request Analysis

**Request Method:** POST

**Request Endpoint:** `/rest/user/login`

**Protocol:** HTTP/2

**Content-Type:** application/json

The request body contains two fields:

| Field | Purpose |
|---|---|
| email | Identifies the user account |
| password | Provides the authentication credential |

The credentials are submitted in JSON format through the request body.

## 4. Login Response Analysis

**Response Status:** HTTP/2 200 OK

**Content-Type:** application/json; charset=utf-8

Important response headers:

| Header | Observed Value |
|---|---|
| Access-Control-Allow-Origin | * |
| Content-Length | 796 |
| Server | Heroku |
| X-Content-Type-Options | nosniff |
| X-Frame-Options | SAMEORIGIN |
| Vary | Accept-Encoding |

## 5. Authentication Response

The response contains an authentication object with the following fields:

| Field | Purpose |
|---|---|
| token | JWT authentication token |
| bid | User-related identifier |
| umail | User email address |

The application returns a JWT following successful authentication.

The token is sensitive authentication material and must not be exposed in public reports or screenshots.

## 6. Initial Security Observations

- The application uses a POST request for authentication.
- Login credentials are submitted using JSON.
- The server returns HTTP 200 OK for the successful login.
- Authentication information is returned in a JWT.
- The JWT payload appears to contain additional account information, requiring further security assessment.
- The response contains security-related headers, including X-Content-Type-Options and X-Frame-Options.
- A wildcard CORS header was observed and requires contextual assessment.

## 7. Preliminary Assessment

The captured traffic demonstrates the application's login communication and token-based authentication mechanism.

Further investigation is required to assess JWT information exposure, token handling, authentication controls, and session security.

No confirmed vulnerability is established by this traffic capture alone.

## 8. Testing Limitations

- Testing was performed against the public OWASP Juice Shop demo.
- Only the captured login request and response were analysed.
- No active exploitation was performed.
- Sensitive authentication information has been excluded from this report.
- Further testing is required to establish security findings.

## 9. Evidence Screenshots

### Login Request
![Login Request](screenshots/login-request.png)

### Login Response
![Login Response](screenshots/login-response.png)
