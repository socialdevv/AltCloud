# Identity management

ADR-011: native accounts, LDAP/AD, OIDC, SAML 2.0, TOTP, WebAuthn, step-up authentication, session management, multiple simultaneous providers, directory sync and SCIM 2.0 are in scope for 1.0. Internal identity remains stable across provider changes. Link external identities through verified provider-specific identifiers and controlled procedures, never email equality alone.

Authentication proves identity; authorization determines access; SCIM provisions and updates identities. A secured local emergency administrator account is required. Use established libraries and protocols; do not implement cryptography from scratch. Exact recovery, MFA and session defaults remain OPEN.
