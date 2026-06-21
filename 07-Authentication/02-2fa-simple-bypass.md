# Title: Two-Factor Authentication (2FA) Simple Bypass via Direct Navigation

## Description
The application enforces a second authentication factor (a verification code) after the username/password step. However, the 2FA verification page is not properly bound to the completion of the second step — once the first factor succeeds, the user's session is partially authenticated and post-login pages can be reached directly by browsing to their URL, without ever submitting the 2FA code. This allows an attacker who knows a victim's password to bypass 2FA entirely.

## Steps to Exploit
1. Log in with the first-factor credentials (e.g., `wiener:peter`) to reach the 2FA code prompt at `/login2`.
2. Instead of entering the verification code, manually navigate the browser directly to a post-authentication page: `/my-account`.
3. Observe that the application grants access without the 2FA code being submitted.
4. Repeat the technique with the victim's credentials (`carlos`): log in with the first factor, then browse directly to `/my-account?id=carlos`.

## Proof of Concept

**Normal flow:**
```
POST /login        (username + password)  -> redirected to /login2 (2FA code prompt)
POST /login2       (mfa-code)             -> redirected to /my-account
```

**Bypass:**
```
POST /login        (carlos's credentials) -> /login2 prompt shown
GET  /my-account?id=carlos                -> access granted WITHOUT submitting /login2
```

By skipping the `/login2` step and requesting the account page directly, the application serves the authenticated account page, confirming the 2FA control is not enforced.

![7201](images/7201.png)
![7202](images/7202.png)
![7203](images/7203.png)

## Impact
- Complete bypass of the second authentication factor.
- An attacker possessing only the password (e.g., via phishing or reuse) achieves full account takeover despite 2FA being "enabled".
- Undermines the core security guarantee of MFA.
- Loss of account confidentiality and integrity.

## Mitigation / Remediation
1. Treat the session as **unauthenticated** until the second factor is successfully verified; deny access to all protected resources until then.
2. Enforce step ordering server-side using a short-lived, single-purpose "2FA-pending" token that cannot access account functionality.
3. Bind the 2FA verification to the specific session/user and invalidate it on completion or timeout.
4. Log and alert on attempts to access protected pages before 2FA completion.

## CVSS Score
**CVSS v3.1 Score: 8.1 (High)**
**Vector:** `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N`

### CVSS Justification
- **Attack Vector: Network** — Exploitable remotely via HTTP requests.
- **Attack Complexity: Low** — Simply navigating to a URL bypasses the control.
- **Privileges Required: None** — Knowledge of the password (not a privilege on the app) is enough; no granted privileges needed.
- **User Interaction: None** — No victim interaction required at exploit time.
- **Scope: Unchanged** — Impact within the application.
- **Confidentiality Impact: High** — Full access to the victim's account data.
- **Integrity Impact: High** — Attacker can modify the account/perform actions.
- **Availability Impact: None** — No service disruption.
