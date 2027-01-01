# OWASP Juice Shop – Homepage HTTP Traffic Analysis

## 1. Objective

To inspect and analyse the HTTP request and response exchanged between the browser and OWASP Juice Shop using Burp Suite Community Edition.

## 2. Testing Environment

- Application: OWASP Juice Shop
- Target: https://demo.owasp-juice.shop
- Browser: Mozilla Firefox
- Interception Tool: Burp Suite Community Edition
- Testing Type: Passive HTTP traffic analysis

## 3. HTTP Request Analysis

**Request Method:** GET

**Request Path:** /

**Protocol:** HTTP/1.1

**Host:** demo.owasp-juice.shop

Important request headers:

| Header | Purpose |
|---|---|
| Host | Identifies the destination server |
| User-Agent | Identifies the browser and operating system |
| Accept | Specifies accepted response formats |
| Accept-Language | Specifies preferred languages |
| Referer | Identifies the referring page when provided |
| Sec-Fetch-Dest | Indicates the requested resource is a document |
| Sec-Fetch-Mode | Indicates navigation mode |

## 4. HTTP Response Analysis

**Status:** HTTP/2 200 OK

Important response headers:

| Header | Observed Value |
|---|---|
| Content-Type | text/html; charset=UTF-8 |
| Server | Heroku |
| X-Content-Type-Options | nosniff |
| X-Frame-Options | SAMEORIGIN |
| Access-Control-Allow-Origin | * |
| Cache-Control | public, max-age=0 |
| Content-Length | 9984 |

## 5. Initial Security Observations

- The server successfully returned the homepage with HTTP 200 OK.
- The response contains security-related headers, including X-Content-Type-Options and X-Frame-Options.
- The Access-Control-Allow-Origin header is set to an asterisk.
- The response body contains HTML and references JavaScript frontend resources.
- No Set-Cookie header was observed in this particular response.

## 6. Preliminary Assessment

The captured traffic provides an initial understanding of the application's HTTP communication and response configuration.

The wildcard CORS header is an observation requiring further contextual assessment. It is not sufficient on its own to establish a security vulnerability.

## 7. Testing Limitations

- Analysis was performed against the public OWASP Juice Shop demo.
- Only the captured homepage request and response were examined.
- No active exploitation or modification of HTTP requests was performed during this analysis.
- Further testing is required before identifying confirmed vulnerabilities.

## 8. Evidence Screenshots

### 8.1 Burp Suite HTTP History

![HTTP History](screenshots/HTTP-History.png)

### 8.2 Homepage HTTP Request

![Homepage Request](screenshots/Homepage-Request.png)

### 8.3 Homepage HTTP Response

![Homepage Response](screenshots/Homepage-Response.png)
