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
