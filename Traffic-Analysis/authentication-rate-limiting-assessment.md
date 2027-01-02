# OWASP Juice Shop – Authentication Rate-Limiting Assessment

## 1. Objective

To observe how OWASP Juice Shop responds to repeated unsuccessful login attempts and identify whether visible rate-limiting or account-lockout behaviour is triggered.

## 2. Testing Environment

- Application: OWASP Juice Shop
- Target: https://demo.owasp-juice.shop
- Browser: Mozilla Firefox
- Interception Tool: Burp Suite Community Edition
- Testing Type: Controlled manual observation

## 3. Testing Methodology

A small number of manual unsuccessful login attempts were performed using an intentionally incorrect password.

Requests were observed through Burp Suite HTTP History.

No automated brute-force tools or password lists were used.

## 4. Observed HTTP Response

**Request Endpoint:** `/rest/user/login`

**Request Method:** POST

**Observed Response:** HTTP/2 401 Unauthorized

**Response Body:**

`Invalid email or password.`

## 5. Rate-Limiting Indicators

| Indicator | Observation |
|---|---|
| HTTP 401 Unauthorized | Observed |
| HTTP 429 Too Many Requests | Not observed in the supplied capture |
| Account lockout message | Not observed |
| CAPTCHA challenge | Not observed |
| Generic authentication error | Observed |

## 6. Preliminary Assessment

The captured request continued to receive an HTTP 401 Unauthorized response with a generic authentication error.

No explicit rate-limiting or account-lockout behaviour was observed in this particular capture.

This observation does not establish that rate limiting is absent. Further controlled testing and server-side configuration review would be necessary.

## 7. Testing Limitations

- Testing was performed against the public OWASP Juice Shop demo.
- Only the supplied response was analysed in this assessment.
- No automated brute-force testing was conducted.
- The assessment does not establish the presence or absence of server-side rate-limiting controls.

## 8. Evidence Screenshot

![Rate Limiting Response](screenshots/rate-limit-response.png)
