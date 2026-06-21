# Title: Username Enumeration via Different Login Responses Leading to Account Compromise

## Description
The application's login function returns observably different responses depending on whether the supplied username exists. When an invalid username is submitted, the application responds with "Invalid username", whereas a valid username with an incorrect password returns "Incorrect password". This difference allows an attacker to enumerate valid usernames. Combined with the absence of rate limiting, the attacker can then brute-force the password of a discovered account.

## Steps to Exploit
1. Navigate to the login page and submit an arbitrary username/password while intercepting the request in Burp Suite.
2. Send the `POST /login` request to **Intruder**; mark the `username` value as the payload position.
3. Run the attack with a candidate-username wordlist and compare responses/lengths.
4. Identify the username whose error message differs ("Incorrect password" instead of "Invalid username").
5. Fix the valid username, set the `password` field as the payload position, and brute-force with a password wordlist.
6. Identify the successful login (HTTP 302 / different length) and log in.

## Proof of Concept

**Username enumeration (distinguishing responses):**
```
Invalid username      -> username does NOT exist
Incorrect password    -> username EXISTS  <-- enumeration oracle
```

**Login request used for both attacks:**
```
POST /login HTTP/1.1
Host: LAB-ID.web-security-academy.net
Content-Type: application/x-www-form-urlencoded

username=§candidate§&password=§candidate§
```

The differing error message reveals valid usernames; the brute-force of the confirmed username yields the correct password, granting authenticated access (e.g., to the `my-account` page).

![7101](images/7101.png)
![7102](images/7102.png)
![7103](images/7103.png)
![7104](images/7104.png)
![7105](images/7105.png)


## Impact
- Disclosure of valid usernames, drastically reducing the effort needed for credential attacks.
- Combined with weak rate limiting, leads to full account compromise via brute force.
- Facilitates targeted phishing and credential stuffing.
- Loss of account confidentiality and integrity.

## Mitigation / Remediation
1. Return identical, generic error messages for all failed login attempts (e.g., "Invalid username or password").
2. Ensure response times, status codes, and content length are uniform regardless of which field is wrong.
3. Implement rate limiting, account lockout, and CAPTCHA after repeated failures.
4. Enforce strong password policies and multi-factor authentication.
5. Monitor and alert on enumeration/brute-force patterns.

## CVSS Score
**CVSS v3.1 Score: 7.3 (High)**
**Vector:** `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:L/A:L`

### CVSS Justification
- **Attack Vector: Network** — Exploitable remotely via HTTP requests.
- **Attack Complexity: Low** — Standard automated enumeration/brute force.
- **Privileges Required: None** — No authentication required.
- **User Interaction: None** — Fully attacker-driven.
- **Scope: Unchanged** — Impact contained within the application.
- **Confidentiality Impact: Low** — Username disclosure; escalates to account access.
- **Integrity Impact: Low** — Account takeover enables limited data modification.
- **Availability Impact: Low** — Potential lockouts/abuse of accounts.
