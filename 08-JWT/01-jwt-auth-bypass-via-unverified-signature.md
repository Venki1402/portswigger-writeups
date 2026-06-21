# Title: JWT Authentication Bypass via Unverified Signature

## Description
The application uses JSON Web Tokens (JWTs) to maintain session state but does **not verify the token's signature**. The server trusts the claims in the JWT payload (such as the `sub`/username claim) without validating that the signature is authentic. As a result, an attacker can tamper with the payload — for example, changing the username to `administrator` — and the application will honor the modified token, granting unauthorized privileged access.

## Steps to Exploit
1. Log in as a low-privileged user (`wiener:peter`) and capture the `session` JWT cookie.
2. Decode the JWT and inspect the payload claims (e.g., `{"sub":"wiener"}`).
3. Attempt to access the admin panel (`/admin`) and confirm access is denied for non-admins.
4. Modify the payload `sub` claim to `administrator` (leaving the signature unchanged or invalid).
5. Resend the request with the tampered token and access `/admin`.
6. Use the admin functionality to delete the user `carlos`.

## Proof of Concept

**Original token payload (Base64URL-decoded):**
```json
{"sub":"wiener","exp":1700000000}
```

**Tampered token payload:**
```json
{"sub":"administrator","exp":1700000000}
```

**Request with tampered token:**
```
GET /admin HTTP/1.1
Host: LAB-ID.web-security-academy.net
Cookie: session=<header>.<TAMPERED-PAYLOAD>.<original-or-invalid-signature>
```

Because the server never verifies the signature, the tampered `administrator` claim is accepted, granting access to the admin panel. The final action `GET /admin/delete?username=carlos` removes the target user.

![8101](images/8101.png)
![8102](images/8102.png)
![8103](images/8103.png)
![8104](images/8104.png)
![8105](images/8105.png)
![8106](images/8106.png)

## Impact
- Complete authentication and authorization bypass.
- Privilege escalation to administrator and access to all admin functionality.
- Ability to delete users, alter data, and fully compromise the application.
- Loss of confidentiality, integrity, and availability.

## Mitigation / Remediation
1. Always verify the JWT signature server-side using the correct secret/public key before trusting any claim.
2. Use a well-maintained JWT library with secure defaults and reject tokens that fail verification.
3. Explicitly enforce the expected signing algorithm (do not accept `none`).
4. Validate standard claims (`exp`, `iss`, `aud`) on every request.
5. Treat all token contents as untrusted until verified.

## CVSS Score
**CVSS v3.1 Score: 8.1 (High)**
**Vector:** `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:N`

### CVSS Justification
- **Attack Vector: Network** — Exploitable remotely via HTTP requests.
- **Attack Complexity: Low** — Trivial payload edit; no signature forging needed.
- **Privileges Required: Low** — A standard authenticated user obtains the initial token (self-registerable).
- **User Interaction: None** — Fully attacker-driven.
- **Scope: Unchanged** — Impact within the application.
- **Confidentiality Impact: High** — Full access to admin data.
- **Integrity Impact: High** — Admin actions including user deletion/modification.
- **Availability Impact: None** — Not a service-disruption attack (though data deletion is possible).
