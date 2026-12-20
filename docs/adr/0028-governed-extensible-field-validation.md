# ADR-028 — Governed Extensible Field & Validation Architecture

Status: Accepted (Option C)  
Date: 2026-12-20  
Discovery: 04 — Visual Module Builder, question 3 — Fields, Relationships & Validation

## Context

ADR-026/027 establish governed declarative authoring and a shared, versioned logical multi-entity model. Field definitions, references and constraints must be reusable beyond a particular screen, without creating divergent data or security engines.

## Alternatives

- A: Fixed minimal field catalogue and simple screen-level constraints. Easier initially but too restrictive and inconsistent across module surfaces.
- B: Arbitrary developer-defined types, relationships and executable validation in the Builder. Flexible but undermines isolation, portability, predictable validation and no-code authoring.
- C: Shared governed extensible semantic field contracts, explicit relationship semantics and authoritative layered validation. More contract and testing work, but balances usability, consistency, security and future evolution.

## Decision

Adopt C. The following are conceptual 1.0 requirements; no physical schema, language, framework or implementation is selected.

### Field type contracts

Use a shared, logical, versioned Field Type Registry. Visual Module Builder, Custom Forms, Native Modules and Developer Modules use compatible common contracts where applicable rather than competing type/validation engines. Type contracts describe value semantics, configuration and constraints, validation, supported filtering/sorting, presentation metadata, serialization and compatibility. Not every type supports every operation. Permit future governed extension of the architecture; exact extension registration, trust, compatibility and external provider availability in 1.0 remain open. No arbitrary user code in declarative definitions.

Conceptual 1.0 semantic catalogue (23 types):

| Category | Field types |
|---|---|
| Text | Text, Long Text, Rich Text, Email, Phone, URL |
| Numeric | Integer, Decimal, Percentage, Currency |
| Temporal | Date, Time, DateTime, Duration |
| Selection | Boolean, Single Select, Multi Select |
| References and attachments | File/Attachment, User Reference, Entity Relation, External Reference |
| Special | Business Identifier, Formula/Computed |

Semantic types can share a technical representation. Preserve appropriate decimal precision and currency identity; distinguish dates from timestamps. Rich Text must be validated and rendered safely; attachments use mediated file references, not unrestricted filesystem access. External Reference carries no implicit access authority; URL does not grant network capability. Exact representations, formats, units, precision, time-zone behavior and type-specific parameters remain open.

Use stable field identity independent of mutable labels and names. Support common field metadata and applicable type-specific constraints (e.g. required, default, length/range and allowed choices); distinguish absence, null, empty, defaults and computed values. Exact semantics, schemas and limits remain open.

### Relationships and integrity

Support logical one-to-one, one-to-many and many-to-many relationships, optionality and self-relations. An association entity can model relationships with their own business attributes. Distinguish relationships within an owning instance from governed external references exposed through compatible authorized contracts (ADR-020/021/027). A reference never grants access or deletion rights. Enforce cardinality and referential integrity on the server.

Deletion behavior is explicit: Restrict is the safe default when dependent records exist; Detach/Set Null is permitted only for eligible optional relationships with integrity and authorization preserved; Controlled Cascade requires explicit policy, impact review, authorization for affected operations, bounded execution, appropriate confirmation, retention safeguards and audit. No uncontrolled cross-module/project cascade. Physical deletion strategy, retention, recovery, detailed transitions and external relationship semantics remain open.

### Validation, uniqueness and computed values

Provide layered type, field, cross-field, entity and relationship validation. The server authoritatively validates all write paths, including UI, API, imports, module communication, automation and background operations. Client feedback is useful but never authoritative. Validation cannot replace authorization, current scope/capability/lifecycle checks or mandatory auditing; errors must not reveal unauthorized records or secrets. Conditional presentation or requirements do not implicitly clear data or weaken security; exact UI visibility/editability and clearing semantics remain open.

Support single-field and composite uniqueness with explicitly declared scope, defaulting to the entity in its owning instance. Broader scopes require separately governed contracts and authorization. Enforce integrity under concurrent writes, not just pre-checks. Exact transactional mechanisms remain open.

Support basic declarative conditional validation and computed fields with bounded evaluation, controlled dependencies, cycle prevention, error handling, authorized reads and no arbitrary code or side effects. Keep validation/computation distinct from automation, workflows and integration side effects. Expression language, available functions, dependency evaluation, refresh/materialization semantics and advanced business logic remain open for further discovery.

## Consequences

- Shared type and validation semantics support consistent authoring, runtime, imports, SDK and testing.
- Versioned definitions and stable identifiers support controlled evolution; draft changes never directly modify live schemas or data. Apply existing release, migration, trust and recovery governance.
- More specification and conformance testing are required than with a fixed minimal catalogue. Suggested tests include invalid values, conditional validation, competing uniqueness writes, unauthorized reference attempts, restricted deletion, authorized optional detachment, cascade impact and computed dependency cycles. These are illustrative test scenarios, not executed tests or finalized acceptance gates.
- Exact field-level authorization, field/relationship schema, registry implementation, external extension scope, reference semantics, storage mapping, evaluation limits, validation error contract, migration and detailed UX remain OPEN. No prior ADR is superseded.

Related: ADR-007/009/015–025/026/027; [Visual Module Builder](../architecture/visual-module-builder.md), [open decisions](../open-decisions.md).
