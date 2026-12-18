# ADR-025: Module Developer Experience, SDK & Testing Contracts

Status: ACCEPTED
Date: 2026-12-18

## Context

AltCloud must enable first-party and third-party developers to create, validate, test, debug and package modules without depending on Core internals or live organization data. ADR-009/013/015–024 remain binding, including shared module contracts, scope-aware instances, lifecycle, runtime capabilities and isolation, governed versioning and package trust, data/communication/configuration/secret/UI contracts and observability.

## Decision

Adopt Hybrid Governed Developer Experience & SDK Architecture (Option C), accepted by the maintainer in Discovery 03, question 12.

### Public SDK and developer contracts

Provide an official versioned SDK and documented public platform contracts for Native, Declarative and Developer modules, adapted to their respective development models. Official modules use the same foundational contracts for ordinary business functionality; this does not imply identical runtime trust, capability grants, or isolation requirements. Expose governed integration with applicable authorization and capabilities, data, communication, configuration, secret references and authorized use, UI, observability, audit, lifecycle/migration and testing contracts. Logical SDK areas do not prescribe package layout, API shape or implementation technology.

Keep public contracts independent of private Core implementation details. Follow SemVer 2.0.0 (ADR-018); document compatibility, breaking changes and deprecations, and allow authors to declare and test supported versions of Core, SDK and dependencies/contracts. Do not silently accept incompatible contracts. SDK compatibility, package trust and test success do not grant runtime access. Every operation remains subject to current server-side authorization, scope, capabilities, lifecycle and mandatory policies. No privileged access exception is introduced.

### Developer workflow and isolated environments

Provide a usable official local development workflow with basic CLI tooling, documentation, examples, validation, testing, diagnostics, building and packaging. Support external compatible editors, test frameworks and CI/CD systems; do not require a proprietary IDE or hosted development platform.

Support isolated non-production development and test environments with resettable, representative fictional fixtures, test identities/roles, multiple projects and module instances, version combinations, and simulated integrations. Do not require live organization data, production secrets or a production installation for local development. Document which tests use mocks or simulated behavior and which exercise actual platform/runtime contracts. Simulated tests alone do not demonstrate enforcement of real isolation, authorization or other security controls. Development mode must not bypass production protections, grant unrestricted capabilities or imply access to live data. Protect diagnostics and exclude raw secrets. The baseline local workflow must work offline without a mandatory central AltCloud account or service (once required local tooling and dependencies are available).

### Testing and compatibility

Provide a shared test harness and developer-facing validation mechanisms to exercise applicable contracts for all three module types. Support unit, contract, compatibility, integration, lifecycle/migration, security/isolation, UI and end-to-end testing as applicable. Declarative modules use schema validation, preview and scenario testing without arbitrary user code; Native and Developer modules can use compatible external tools and relevant runtime testing. Include negative as well as positive tests, including explicit denies, missing capabilities, unauthorized instance/project access, lifecycle restrictions, version incompatibility, and failures of dependencies. Use actual governed runtime/platform checks for security and integration claims; mocks and test fixtures assist development but are not proof of actual enforcement.

Support compatibility reports for declared Core, SDK, module and public-contract versions and test independently versioned instances, including isolated migrations and relevant recovery scenarios. Cover communication, UI, configuration, credentials, telemetry and mandatory audit according to accepted ADRs. Report validation/test failures and uncertainties without exposing sensitive data. Developer diagnostics remain subject to ADR-024; mandatory audit remains independent under ADR-009.

### Package validation and release readiness

Provide developer-side manifest, schema, contract and dependency validation and build/package tooling; test results and release-readiness reports may inform governed review. Distinguish structural validation, observed test results, package integrity/provenance/trust, organization approval and runtime authorization. Passing tests is not proof of safety or authorization. Import and package verification must not execute module code or migrations (ADR-019); execution-based tests occur separately in appropriate isolated environments. Preserve organization-controlled approval, independent dependency verification, capability review and governed activation/rollout under ADR-016–019. Exact required release gates, evidence formats and certification mechanisms remain open.

### Conceptual 1.0 tooling scope

Target official versioned SDK/public contracts; developer documentation and sample modules; basic CLI; isolated local development; repeatable fictional fixtures and simulated integrations; manifest/schema/declaration validators; contract and compatibility harness; permission, scope and capability tests; lifecycle/migration tests; basic developer diagnostics; build and packaging tools; compatibility with external CI/CD; and a baseline offline workflow.

Defer a complete custom IDE, broad editor-extension coverage, hosted development environments and CI/CD, advanced remote production debugging, broad multi-language official SDK coverage at launch and complex automated certification. A public marketplace is not approved by this ADR. Planned Visual Module Builder scope remains unchanged and is subject to its own discovery.

## Rationale and consequences

Option A minimizes tooling but raises the barrier to entry and fragments validation/debugging. Option B provides a tightly managed workflow at the cost of substantial implementation/maintenance and developer lock-in. Option C provides a consistent, governed baseline with flexibility to use existing development tools. It requires maintained versioned contracts, representative test environments, reliable validation and clear distinctions between simulated and actual runtime verification.

## Open details

SDK language(s), exact API and package layout, CLI technology and commands, runtime and isolation mechanisms, local environment topology, test frameworks, fixture formats, compatibility and support/deprecation policies, CI integration mechanics, report schemas, exact mandatory release gates and evidence, package/manifest formats, and detailed documentation portal remain open. No stack, new privileged exception, specific language or concrete toolchain is selected. Illustrative pseudocode, commands, diagrams, reports, versions and prototypes are not implementation specifications.

## Proposed verification cases

- Create and test representative Native, Declarative and Developer modules with applicable shared contracts, using an isolated local environment and fictional data; verify the baseline workflow without a central service.
- Validate declarations without execution; reject invalid contracts, invalid manifests and incompatible versions. Distinguish test simulation results from actual platform/runtime results.
- Allow authorized operations and reject explicit denies, missing capabilities, unauthorized cross-project/instance access, identity/context spoofing, revoked authority, suspended instances and incompatible bindings in actual governed tests.
- Verify independently pinned instances and lifecycle/migration behavior, including unaffected peer instances and safe handling of failure and recovery under ADR-018/020/022.
- Test UI isolation, unavailable optional contributions, communication retries/duplicates and scope checks, and credential/telemetry confidentiality without raw secret exposure; ensure mandatory audit cannot be bypassed.
- Verify that development fixtures cannot access live data or production credentials, and developer mode cannot weaken production policy.
- Confirm successful local tests do not bypass package review, provenance/trust checks, independent dependency verification, capability approval, activation or rollout controls; no code/migration execution during verification.

These are proposed tests, not executed results.
