# Title: Server-Side Parameter Pollution (SSPP) in a Query String Leading to Account Takeover

## Description
The application's "forgot password" feature takes user input from the front-end and uses it to construct a request to an **internal API** via a query string. The user-supplied `username` value is concatenated into that internal query string without sanitization. By injecting URL syntax characters (`#`, `&`, `=`), an attacker can pollute the internal request — truncating it, adding parameters, or overriding existing ones — to manipulate the internal API's behaviour. This ultimately allows the attacker to retrieve the password-reset token and take over the `administrator` account.

## Steps to Exploit
1. Submit the forgot-password form and intercept the `POST /forgot-password` request containing `username=administrator`.
2. Inject a URL-encoded `#` (`%23`) to truncate the internal query string and observe behaviour changes (errors reveal internal parameters such as `field` and `email`).
3. Use `&` (`%26`) to append parameters and `field=` to enumerate valid internal fields based on differing error messages.
4. Override the returned `field` to `reset_token` so the internal API returns the reset token in the response.
5. Use the leaked token to reset the administrator's password and log in.

## Proof of Concept

**Truncating the internal query (probe):**
```
username=administrator%23
```
Internal call becomes (conceptually): `GET /api/internal/v1/users?username=administrator#...` — the `#` comments out the rest, surfacing errors about missing fields.

**Enumerating internal fields:**
```
username=administrator%26field=x%23      -> "Invalid field" reveals valid field names
username=administrator%26field=email%23  -> valid
```

**Leaking the reset token:**
```
username=administrator%26field=reset_token%23
```
Conceptual internal request:
```
GET /api/internal/v1/users?username=administrator&field=reset_token
```

The internal API returns the administrator's `reset_token` in the response. The attacker then visits:
```
GET /forgot-password?reset_token=<LEAKED-TOKEN>
```
and sets a new password for `administrator`.

![10201](images/10201.png)
![10202](images/10202.png)
![10203](images/10203.png)
![10204](images/10204.png)
![10205](images/10205.png)
![10206](images/10206.png)

## Impact
- Manipulation of internal API requests not directly exposed to users.
- Disclosure of a sensitive password-reset token, enabling full account takeover of the administrator.
- Bypass of intended business logic and authorization boundaries.
- Loss of confidentiality and integrity.

## Mitigation / Remediation
1. Strictly validate and encode user input before incorporating it into server-to-server requests (URL-encode and allow-list).
2. Build internal requests using safe APIs that treat parameters as data, not string concatenation.
3. Do not expose internal field names or sensitive tokens in API responses; apply output filtering.
4. Treat all data crossing trust boundaries (front-end → internal API) as untrusted.
5. Add monitoring/anomaly detection on internal API usage patterns.

## CVSS Score
**CVSS v3.1 Score: 9.1 (Critical)**
**Vector:** `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N`

### CVSS Justification
- **Attack Vector: Network** — Exploitable remotely via HTTP requests.
- **Attack Complexity: Low** — Standard parameter-pollution characters achieve the result.
- **Privileges Required: None** — No authentication required to start the password-reset flow.
- **User Interaction: None** — Fully attacker-driven.
- **Scope: Unchanged** — Impact within the application.
- **Confidentiality Impact: High** — Disclosure of the admin reset token.
- **Integrity Impact: High** — Full account takeover and data modification.
- **Availability Impact: None** — Not primarily a service-disruption attack.
