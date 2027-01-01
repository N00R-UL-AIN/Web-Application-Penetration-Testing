
# OWASP Juice Shop - Application Reconnaissance

## 1. Project Overview

**Application:** OWASP Juice Shop

**Application Type:** E-commerce Web Application

**Testing Tool:** Burp Suite Community Edition

**Browser:** Firefox

**Testing Environment:** OWASP Public Demo

**Assessment Focus:** Web Application Security

## 2. Application Functionalities Explored

The following application components were explored:

- User Registration
- User Authentication
- Login
- Password Recovery
- Product Listing
- Product Search
- Product Reviews
- Shopping Basket
- Order Placement
- Address Management
- Checkout
- Administration Section

## 3. Security Testing Activities

The following OWASP Juice Shop challenges were successfully completed:

| Challenge | Objective |
|---|---|
| Login Support Team | Access using original support team credentials |
| Payback Time | Place an order that makes the user rich |
| Allowlist Bypass | Bypass redirect destination restrictions |
| Admin Section | Access the administration section |

## 4. Tools Used

- Burp Suite Community Edition
- Mozilla Firefox
- OWASP Juice Shop

## 5. Initial Observations

- The application provides authentication and account management functionality.
- Product reviews and shopping basket functionality are available.
- The application includes administrative functionality.
- Redirect functionality is present.
- Order placement and address management are supported.

## 6. Testing Limitations

- Testing was performed using the public OWASP Juice Shop demo.
- The public demo may experience temporary availability issues.
- Findings should be validated in a controlled local environment.
- No real customer data or external systems were targeted.

## 7. Next Steps

- Perform structured vulnerability assessment.
- Inspect HTTP requests and responses using Burp Suite.
- Investigate authentication and access control.
- Assess input validation and injection risks.
- Document verified findings and remediation recommendations.
