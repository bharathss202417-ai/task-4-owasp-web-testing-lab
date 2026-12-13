cat > REPORT.md <<'EOF'
# OWASP Web Testing Lab
**Track:** Ethical Hacking  
**Target:** EdVyro Vidyanta Notice Board (local lab only)  
**Date:** 13 December 2026

## Scope and Safety
Testing was performed only against the authorized local application at
127.0.0.1:4871. Isolation check passed. No external systems were tested.

## Confirmed Findings

### AUTH-01 – Account Enumeration
Severity: Medium
Different login errors reveal whether an email account exists.
Impact: Enables targeted phishing and account discovery.
Root cause: Different authentication error messages.
Fix: Use a generic invalid-credentials response.

### AUTH-04 – Missing Session Cookie Flags
Severity: Medium
Session cookie lacked HttpOnly, SameSite and explicit expiry attributes.
Impact: Increases session theft and cross-site request risks.
Root cause: Incomplete cookie security configuration.
Fix: Configure HttpOnly, SameSite, Secure (HTTPS) and appropriate expiry.

### AUTH-05 – Predictable Session Token
Severity: Critical
A Base64-encoded email was accepted as an authenticated session.
Impact: Account impersonation without the account password.
Root cause: Identity is derived directly from a predictable client-side token.
Fix: Use cryptographically random opaque session IDs and server-side session validation.

### ACC-01 – IDOR
Severity: High
A student session accessed another student's user record.
Impact: Unauthorized access to personal information.
Root cause: Missing object-level authorization.
Fix: Verify ownership or authorized role for every requested record.

### ACC-02 – Broken Admin Access Control
Severity: High
A student session accessed the admin export endpoint and received CSV data.
Impact: Unauthorized exposure of user records.
Root cause: Missing admin-role authorization check.
Fix: Enforce server-side admin authorization.

### ACC-03 – Mass Assignment / Privilege Escalation
Severity: Critical
A student changed their role to admin through the profile update endpoint.
Impact: Unauthorized privilege escalation.
Root cause: Sensitive role field accepted from user-controlled input.
Fix: Allowlist editable profile fields; assign roles only through privileged server-side functions.

### INPUT-01 – HTML Injection
Severity: Medium
Search input was rendered as HTML in the response.
Impact: Can enable content injection and may create XSS risk.
Root cause: Unescaped user-controlled search content.
Fix: Contextually encode output and sanitize permitted HTML.
Note: XSS was not confirmed.

## Configuration Observations

### SEC-01 – Missing Security Headers
Observed response did not include CSP, X-Content-Type-Options,
Referrer-Policy or Strict-Transport-Security.
Fix: Configure suitable security headers; enable HSTS only over HTTPS.

### SEC-02 – CORS Configuration
Observed Access-Control-Allow-Origin: * together with
Access-Control-Allow-Credentials: true.
Impact: Misconfiguration; browser credentialed CORS behavior needs further validation.
Fix: Use an explicit trusted-origin allowlist and appropriate credential policy.

## Additional Authentication Observations
- Nine failed login attempts returned HTTP 401; the correct tenth login succeeded.
  No lockout was observed in this limited test.
- Documented faculty lab credentials were accepted (HTTP 302).

## Evidence
Supporting minimal evidence is stored in the evidence/ directory.
Sensitive cookie values and unnecessary personal data are excluded.

## Conclusion
Multiple authentication, access-control and input-handling weaknesses
were confirmed in the authorized local training application.
EOF
