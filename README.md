# FUTURE_CS_01
Cyber Security Internship under Fellowship Program at Future Interns.

# Reflected Cross-Site Scripting (XSS) · FUTURE_CS_01

## 📌 Overview
This document details a confirmed **Reflected Cross-Site Scripting (XSS)** vulnerability found during security testing of **OWASP Juice Shop**, performed as part of the Cyber Security Internship (Track: CS).  
The vulnerability allows an attacker to inject malicious JavaScript that executes in the victim’s browser.

---

## 🧩 Vulnerability Details

### **🔹 Type:** Reflected Cross-Site Scripting (XSS)  
### **🔹 Location:** Search results page  
### **🔹 Endpoint:** #/search?q=<payload>

### **🔹 Payload Used**
```html
<img src=x onerror=alert(1)>

When URL-encoded:
http://127.0.0.1:3000/#/search?q=%3Cimg%20src%3Dx%20onerror%3Dalert(1)%3E

🎯 Proof of Concept (PoC)

When the crafted payload is injected into the query parameter (q), the application reflects the input back into the DOM without sanitization.
This leads to arbitrary JavaScript execution.

Observed Result:

A JavaScript alert(1) popup is triggered, demonstrating that the page executes untrusted input.
Screenshot:
screenshots/xss_search_url.png

📥 Root Cause

The application directly embeds user-controlled input inside AngularJS templates without:

Output encoding

Input sanitization

Sanitization bypass protection

This makes the client-side rendering layer vulnerable to script injection.

⚠ Impact

A successful XSS attack could allow an attacker to:

Steal session tokens

Impersonate users

Execute unauthorized actions

Inject phishing content

Modify UI elements

Pivot to more severe attacks (e.g., account takeover)

This increases risk especially on publicly facing applications.

🛡 Recommended Mitigations
✔ Output Encoding

Encode untrusted output before rendering it in the DOM.
Use trusted encoding libraries such as:

OWASP Java Encoder

DOMPurify (client-side)

✔ Input Validation

Reject suspicious input patterns known to cause injection.

✔ Enforce Content Security Policy (CSP)

A strong CSP can block inline script execution:
Content-Security-Policy: script-src 'self';

✔ Avoid Direct DOM Injection

Never insert user input into templates without sanitization or encoding.

📘 Conclusion

The application is vulnerable to reflected XSS due to improper handling of user-supplied data in the search parameter.
Proper encoding, sanitization, and browser-level restrictions (CSP) can effectively mitigate this issue.

# SQL Injection – Authentication Bypass

## 📌 Overview
During the security assessment of OWASP Juice Shop, a critical **SQL Injection vulnerability** was identified in the login functionality. By manipulating the email field with crafted SQL payloads, it was possible to bypass authentication entirely and gain unauthorized access.

This vulnerability is part of the OWASP Top 10 (A03:2021 – Injection).

---

## 🧩 Vulnerability Details

### **🔹 Type:** SQL Injection – Authentication Bypass  
### **🔹 Location:** Login Endpoint  
### **🔹 Endpoint:** POST /rest/user/login

---

## 💉 Payload Used
The following payload was supplied in the **Email** field:

```sql
' OR 1=1--
Password field contained an arbitrary value (not validated in this exploit).

🎯 Proof of Concept (PoC)
✔ Steps Performed

Navigated to the /login page

Submitted the SQLi payload in the email field

Provided any value in the password field

The application validated the injected condition (1=1 → always true)

Login succeeded without any legitimate credentials

📸 Screenshots
sqli_login_success.png — Successful login without valid credentials

sqli_burp_request.png — Captured POST request showing payload injection

🔍 Root Cause

The backend SQL query directly concatenates user input into a database query without:

Parameterized queries

Prepared statements

Server-side validation

This allows attackers to manipulate the SQL logic executed by the server.

⚠ Impact

A successful SQL Injection attack may lead to:

Complete authentication bypass

Unauthorized access to sensitive accounts

Ability to impersonate admin or other users

Exposure or modification of backend data

Potential full database compromise depending on query context

This is considered a high-risk vulnerability.

🛡 Recommended Mitigations
✔ Use Parameterized Queries / Prepared Statements

Prevents input from being interpreted as SQL logic.

✔ Apply Strict Server-Side Validation

Reject suspicious input patterns and enforce safe character sets.

✔ Implement Multi-Factor Authentication (MFA)

Reduces risk even if login is bypassed at the SQL layer.

✔ Use ORM Frameworks

ORMs like Sequelize, Hibernate, Django ORM help avoid unsafe raw queries.

📘 Conclusion

The login functionality contains a critical SQL Injection flaw that enables attackers to gain unauthorized access without credentials. Immediate remediation through prepared statements and proper input handling is essential to prevent account compromise and potential data breaches.

# Broken Access Control – Unauthorized Access to User Information

## 📌 Overview
During analysis of OWASP Juice Shop, a significant **Broken Access Control** vulnerability was identified in the `/rest/user/whoami` endpoint.  
The endpoint exposes user account information without proper authentication or authorization checks.

This issue falls under **OWASP Top 10 A01:2021 – Broken Access Control**.

---

## 🧩 Vulnerability Details

### **🔹 Type:** Broken Access Control / Information Disclosure  
### **🔹 Endpoint:** GET /rest/user/whoami

---

## 🎯 Observed Behavior

### ✔ **1. Unauthenticated Access (Logged Out)**  
While logged out, sending a GET request returns:

```json
{"user": {}}
This confirms no authentication token or session cookie is required to access the endpoint.

✔ 2. Unauthorized Exposure of Admin Data (Logged In as Non-Admin)
After authenticating as a normal user, a request to the same endpoint returned:
{
  "user": {
    "id": 1,
    "email": "admin@juice-sh.op",
    "lastLoginIp": "10.88.0.1",
    "profileImage": "assets/public/images/uploads/defaultAdmin.png"
  }
}
This reveals sensitive details about the admin account, including:

Internal user ID
Admin email
Last login IP
Admin profile image path

This confirms both horizontal privilege escalation and sensitive information disclosure.

📸 Screenshots
auth_bypass_whoami_unauth.png — Response while logged out
auth_bypass_whoami_auth.png — Admin information visible when logged in

🔍 Root Cause

The backend API:

Does not enforce authentication for GET /rest/user/whoami
Does not validate authorization level before returning user data
Allows direct object access (IDOR) to sensitive user information
The expected server behavior should deny access unless a valid, authenticated session is present.

⚠ Impact

A malicious actor could:

Enumerate internal user IDs
Extract admin email and internal IP information
Profile users for phishing / targeted attacks
Obtain intelligence for further exploitation
Potentially extend this to account takeover in a real-world scenario
This is considered a high-risk vulnerability.

🛡 Recommended Mitigations
✔ Enforce Authentication
The /rest/user/whoami endpoint must require a valid session or JWT.

✔ Implement Role-Based Access Control (RBAC)
Ensure only authorized users can retrieve sensitive data.

✔ Avoid Returning Excessive Data
Only return the currently authenticated user’s minimal profile.

✔ Validate Server-Side Authorization
Never trust client-side checks; enforce privileges on the server.

📘 Conclusion
The /rest/user/whoami endpoint allows unauthorized users to access sensitive account information.
Proper authentication enforcement, least-privilege principles, and secure API design practices are necessary to mitigate this vulnerability.



