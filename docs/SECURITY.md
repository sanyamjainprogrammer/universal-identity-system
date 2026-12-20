# Security and Privacy Principles

Security requirements must be designed and reviewed before real users or identity data are introduced.

- Use established authentication and OAuth/OIDC libraries; do not implement cryptographic protocols from scratch.
- Use Authorization Code Flow with PKCE for supported public clients.
- Validate exact redirect URI allowlists, `state`, and OIDC `nonce`.
- Keep secrets and provider tokens out of frontend code and source control.
- Encrypt provider credentials at rest and restrict access to the minimum required services.
- Use secure, HTTP-only, appropriately scoped cookies for browser sessions.
- Apply rate limits, input validation, CSRF protections where applicable, and secure account recovery.
- Enforce roles and organization boundaries on the backend for every protected operation.
- Keep audit records for security-sensitive administrative actions.
- Provide consent, token revocation, and account disconnection controls.
- Minimize collected data and document retention and deletion practices.
- Never treat a public ID as proof of identity or permission.

This document is a planning baseline, not a security certification or a substitute for an independent security review.
