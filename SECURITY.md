# Security Policy

## Reporting a Vulnerability

We take the security and privacy of PanoptID Argus and all official SDKs seriously.

**Please do not report security vulnerabilities through public GitHub issues.**

Instead, please report them privately using one of the following channels:

1. **GitHub Security Advisories (preferred):** Open a private vulnerability report directly in the affected repository under **Security → Advisories → Report a vulnerability**.
2. **Email:** Send the report to [security@panoptid.online](mailto:security@panoptid.online). This address is reserved for vulnerability reports.

Please do not submit security reports through the pilot request form on panoptid.online.

### What to Include

- Affected repository and version/tag (or commit SHA)
- Steps to reproduce or minimal proof of concept
- Potential security or privacy impact (e.g., PII exposure, secret leakage, bypass, DoS)

### Response Expectations

- Acknowledgement within **48 hours**
- Coordinated disclosure once a fix and release are available

## Security & Privacy Design Guarantees

- Official SDKs must never transmit or log raw PII (`phone`, `account_id`, `device_id`) or credentials (`api_key`, `hmac_secret`).
- Authenticated API calls must enforce TLS and disable HTTP redirect following to prevent `Authorization: Bearer` leakage.
