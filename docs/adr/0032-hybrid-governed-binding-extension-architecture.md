# ADR-032: Module Bindings, Integrations & Extension Contracts

Status: ACCEPTED
Date: 2026-12-20

## Context

Declarative Modules are first-class modules, not isolated applications. ADR-015–023, ADR-025–031 establish instance isolation, runtime capabilities, dependency and version governance, data ownership, service/event contracts, configuration and secrets, UI extensions, isolated testing, authoring, validation, expressions and granular resource authorization. Reuse these contracts rather than introducing a second communication, integration, automation, data or authorization engine.

## Decision

Adopt Option C, Hybrid Governed Binding & Extension Architecture, as the conceptual 1.0 baseline. Provide visual Binding Designer, Contract Designer, Mapping Editor and Extension Designer capabilities for consumers and providers of eligible public contracts across Native, Declarative and Developer modules. These are logical authoring responsibilities, not a required UI layout or new execution service. Persist declarations in versioned module definitions, separate from approved instance-specific resolution/configuration.

### Bindings and instance resolution

Support governed data-reference, query, command, event, integration and UI-extension bindings (illustrative category names). Discover eligible compatible contracts through permission-filtered existing registries. Distinguish declaration of required contract and compatible version from resolution to a verified, authorized provider instance or integration in the target environment. Reuse Configuration Engine and Dependency Engine, Service Gateway, Event Bus and UI Integration Layer as appropriate. Independently installed instances may resolve the same definition differently without altering its reusable declaration.

Respect scope, explicit authorization, instance cardinality and version pins; same-project membership does not grant access. Authoring, discovering, binding, invoking and administering are distinct authorities. No implicit grant through a dependency or binding, no automatic fallback to an arbitrary provider, no automatic copying of resolved bindings or authority during definition duplication. Revalidate target changes and apply existing configuration, compatibility, capability and approval controls.

Support required and optional bindings under ADR-018. Do not activate when a required dependency is unresolved or incompatible. Missing optional bindings disable only associated features, not independent functionality. If a target becomes unavailable, revoked, blocked or incompatible during operation, affected operations fail safely; preserve unaffected functionality where possible under existing lifecycle policies. Exact lifecycle transitions, availability and recovery mechanics remain open.

### Declarative Modules as contract providers

Allow authorized visual declaration of eligible public queries, commands and events and eligible UI extension contracts or contributions. Use stable technical identities, independently versioned public contracts under ADR-018/021, typed input/output or event schemas, applicable resource/operation permissions, capabilities, scope and validation, and explicit binding to supported governed operations. Do not expose all entities or fields automatically. Contract discovery or declaration does not authorize invocation, publication, subscription or delivery. Use existing event delivery governance and separately authorize consumer effects. No unrestricted code, arbitrary operation sequences or new Automation Engine execution semantics are introduced.

### Mapping and external references

Support typed field-to-parameter mappings, constants, permitted defaults, explicit compatible conversions, bounded context-appropriate transformations using ADR-030, validation of required inputs and authorized payload preview with fictional fixtures. Never silently coerce incompatible contracts or let mappings forge identity/scope metadata, disclose restricted fields or expose secrets. Validate mappings and actual inputs server-side; apply ADR-031 to output and all contributing protected inputs. Type compatibility alone does not establish identity, authority or semantic compatibility.

Prefer governed source references and permitted source reads through public contracts for cross-module data. References are not grants; re-evaluate authority and provider eligibility on use. Do not provide unrestricted cross-module storage access, global entity access or automatic whole-entity copying as an ordinary Builder feature. Detailed reference lifecycle, copying, synchronization, provenance, ownership, retention, revocation and derived-data semantics remain open; copying must never bypass authorization.

### Integration and extension boundaries

Declarative Modules consume authorized public operations exposed through approved integration contracts. Integration Hub / approved adapters and Secrets Manager retain responsibility for external connectivity, credential governance and authorized destinations (ADR-017/020/022). Builder does not manage raw credentials or issue arbitrary external HTTP/network requests. The author sees only permitted contract metadata and inputs/outputs. Exact adapter catalogue, protocols, webhooks, Automation Engine and Integration Hub product scope remain open.

Allow Declarative Modules to declare eligible host extension points and contribute compatible views/actions to other hosts using ADR-023. Resolve host and contributor to the authorized compatible instances and actual versioned contracts. Expose minimal permitted context only; discover/display and execute are separate permissions. Contributions cannot arbitrarily modify host UI, bypass authorization or assume authority over host data. Missing, revoked or incompatible optional contributions fail safely without breaking unaffected host functionality. Exact schemas and composition remain open.

### Governance, impact and testing

Enforce all runtime paths using verified actor or bounded system identity, current scope and provider state, contract compatibility, capabilities, central authorization (including explicit denies and granular resource checks), validation, protected outputs and existing mandatory audit. Declarations and binding approvals are not runtime authority. Treat diagnostics and dependency discovery as protected resources; never log secrets. Recheck current policy on retries/replays under ADR-021. No new privileged exception.

Validate declarations, mapping types, required dependencies, authorized target resolution and compatibility. Provide a basic permission-filtered dependency/binding graph with required/optional status and safe diagnostics; Dependency Engine handles installation dependency cycles while runtime calls/events obey independently bounded execution. Review added, removed and changed contracts, semantics, parameters, capabilities, extension points and bindings when releasing/upgrading; explicit version adapters only, no silent replacement or grant expansion. Use ADR-018 governed rollout, instance pins, impact and recovery processes. Distinguish structural validation, activation eligibility, isolated test observations and actual runtime authorization. Test bindings with fictional isolated fixtures; no production writes or secret access during preview or package verification.

## Conceptual 1.0 scope

Visual binding, contract, mapping and extension authoring; required/optional resolution to eligible providers; governed source references; applicable declarative query/command/event contracts, typed mappings and bounded transformations; basic UI extension declarations/contributions; consumption of approved integration contracts; basic dependency graph, compatibility/change review and isolated binding tests. This baseline does not settle exact Integration Hub or Automation Engine coverage, arbitrary code execution or new independent engines. Advanced bidirectional synchronization, ETL, AI mapping and comprehensive ecosystem impact analysis are outside the accepted minimum; future scope remains open and no existing accepted requirement is deferred.

## Rationale

Option A (predefined connectors) is simpler but couples the Builder to a fixed module list. Option B (a universal independent integration builder) increases flexibility but duplicates existing platform responsibilities and, if unrestricted, violates accepted security constraints. Option C combines visual authoring and reusable public contracts with the existing platform governance at the cost of more validation, mapping and compatibility work.

## Open details

Exact declaration/manifest schemas, contract and mapping formats, identifier and target-resolution mechanics, permitted conversions, reference/copy/synchronization and retention semantics, compatibility adapters, partial availability and failure/recovery behavior, detailed event contracts, extension composition, test harness and measurable UI criteria remain OPEN. Integration Hub and Automation Engine scope, adapter/protocol selections and implementation technology remain open. No prior ADR is superseded; no implementation authorized. Examples and mockups are illustrative.

## Proposed verification

Test eligible providers from all module types, independent instance bindings and version pins, required/optional dependency behavior, unauthorized discovery/binding/invocation, missing capabilities, explicit denies, revoked or unavailable providers and incompatible contract versions without insecure fallback. Verify typed maps and required values, forged metadata rejection, protected source/derived outputs, independent query/command/event authorization including retries, no secret or raw network access, authorized UI contributions and safe omission of unavailable optional extensions, dependency/contract change review without grant expansion, fictional isolated preview and applicable central audit. These are proposed tests, not executed results.
