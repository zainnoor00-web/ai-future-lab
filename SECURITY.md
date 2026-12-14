# Security policy

Report security issues privately to the authorized project maintainer via the existing private project communication channel. Do not disclose credentials, customer data or exploit details in public issues. If the repository is public, contact the operator using the existing website contact route rather than posting sensitive information.

- Preserve access controls; least privilege for developer and service accounts.
- Never commit passwords, tokens, private signing keys, session cookies, live databases or personal customer data.
- Use approved secret stores and rotate exposed credentials. Do not rely on .gitignore to remove secrets already tracked.
- Test changes in isolation before authorized production release; retain rollback references and release verification.
- Release requires platform-appropriate security, privacy and dependency/license review.

This policy does not certify a completed penetration test, security audit or incident response SLA.
