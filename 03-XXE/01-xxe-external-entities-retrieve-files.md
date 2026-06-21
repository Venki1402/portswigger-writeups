# Title: XML External Entity (XXE) Injection Allowing Arbitrary File Retrieval

## Description
The application is vulnerable to XML External Entity (XXE) injection in the "Check stock" functionality, which accepts XML input. The XML parser processes external entity declarations (`DOCTYPE`/`ENTITY SYSTEM`), allowing an attacker to define an entity that references a local file. When the parser resolves the entity, the file contents are embedded in the response.

This enables reading arbitrary files from the server's filesystem, such as `/etc/passwd`.

## Steps to Exploit
1. Navigate to a product page and click "Check stock".
2. Intercept the `POST /product/stock` request in Burp Suite — note the body is XML.
3. Inject a `DOCTYPE` element defining an external entity that points to a local file.
4. Reference the entity (`&xxe;`) within the `productId` element.
5. Forward the request.
6. Observe the contents of `/etc/passwd` returned in the application's error/stock response.

## Proof of Concept

**Original Request Body:**
```xml
<?xml version="1.0" encoding="UTF-8"?>
<stockCheck><productId>1</productId><storeId>1</storeId></stockCheck>
```

**Malicious Payload:**
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE foo [ <!ENTITY xxe SYSTEM "file:///etc/passwd"> ]>
<stockCheck><productId>&xxe;</productId><storeId>1</storeId></stockCheck>
```

The parser resolves `&xxe;` to the contents of `file:///etc/passwd`, which is then reflected in the response (e.g., within an "Invalid product ID" message), confirming arbitrary file read.

![3101](images/3101.png)
![3102](images/3102.png)

## Impact
- Disclosure of arbitrary files on the server (configuration files, source code, credentials, private keys).
- Can be escalated to Server-Side Request Forgery (SSRF) and internal network access.
- Potential denial of service (e.g., billion-laughs / recursive entities).
- Severe loss of confidentiality and a foothold for further compromise.

## Mitigation / Remediation
1. Disable resolution of external entities and DTDs in the XML parser (the single most effective fix).
2. Configure the parser with secure defaults (e.g., `FEATURE_SECURE_PROCESSING`, disallow DOCTYPE).
3. Prefer less complex data formats such as JSON where possible.
4. Patch or upgrade XML processing libraries.
5. Validate and sanitize XML input.

## CVSS Score
**CVSS v3.1 Score: 7.5 (High)**
**Vector:** `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N`

### CVSS Justification
- **Attack Vector: Network** — Exploitable remotely via an HTTP request.
- **Attack Complexity: Low** — A single crafted XML payload suffices.
- **Privileges Required: None** — No authentication required.
- **User Interaction: None** — No user action required.
- **Scope: Unchanged** — File read within the application host's context.
- **Confidentiality Impact: High** — Arbitrary local files can be read.
- **Integrity Impact: None** — No data modification in this attack.
- **Availability Impact: None** — No service disruption in this attack.
