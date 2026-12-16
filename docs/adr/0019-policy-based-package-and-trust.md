# ADR-019: Module Package, Provenance & Trust Model

Status: ACCEPTED
Date: 2026-12-15

## Decision

Adopt a Policy-Based Package & Trust System (Option C). Use common package and manifest contracts across Native, Declarative and Developer modules. Validate package structure and integrity before execution; never execute module code or migrations during package verification. Reject invalid signatures and block new imports signed with known revoked keys. Unsigned packages may be admitted only under organization policy and required review and approval.

Organizations govern trusted publishers and keys, allowed distribution sources, signature requirements, internal packages, review requirements and blocked packages, versions and publishers. Support official distribution, organization registries, optional external registries and manual import, including offline verification using local trust material. No mandatory central AltCloud service is required. Separate integrity, authenticity, provenance, trust, approval and runtime authorization. Trusted official distribution may bypass manual review only within policy (ADR-016). Verify every new version and each dependency independently; trust is not inherited. Audit imports, approvals and policy changes centrally.

## Consequences and open details

Signing algorithms, archive format and extension, manifest schema, key management, SBOM requirements, provenance evidence, default policy profiles and response to revocation of already running modules remain open. A public marketplace is not approved by this decision. Capability grants and compatibility checks remain mandatory under ADR-017–018.

## Proposed verification cases

Reject tampered packages, invalid signatures and new imports with known revoked keys. Reject unsigned packages when policy requires signatures; allow review when policy permits. Verify dependencies independently, require renewed approval for capability expansion, prevent execution during import verification, and support offline verification. These are proposed tests, not executed results.
