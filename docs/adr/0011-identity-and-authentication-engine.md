# ADR-011: Identity and Authentication Engine

Status: ACCEPTED — conceptual decision

## Decision

Support multiple identity providers simultaneously, native accounts, LDAP/AD, OIDC, SAML 2.0, TOTP MFA, WebAuthn/passkeys, step-up authentication, session policies, directory synchronization, SCIM 2.0 and controlled identity linking in 1.0. Maintain a common internal identity. Provide a secured local emergency administrator account.

## Consequences and unresolved details

Exact protocol profiles, libraries, MFA defaults, recovery and session architecture remain open. Never link accounts solely by matching email.

## Validation

Implementation must demonstrate the accepted behavior with automated positive and negative tests. Unresolved details require a documented decision before implementation.
