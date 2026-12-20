# ADR-029: Visual Form & View Builder

Status: ACCEPTED
Date: 2026-12-20

## Context

ADR-023 establishes hybrid governed UI integration, declarative rendering, shared UI standards and controlled extension points. ADR-026–028 establish no-code module authoring, the logical entity model and governed field/validation contracts. Declarative Modules need usable, configurable interfaces independent of physical storage and without a separate runtime or arbitrary user code.

## Decision

Adopt Hybrid Governed Visual UI Architecture (Option C), accepted in Discovery 04, question 4. The following constitute a conceptual 1.0 baseline; exact technical contracts, visual design and measurable acceptance criteria remain open.

### Shared declarative UI model and authoring

Support both automatic generation of forms and views from the logical model and visual editing/custom composition from governed compatible components. An author may start from generated UI and customize it. Both paths produce a common versioned declarative UI definition rendered by the existing platform Declarative UI Runtime and integrated into the Application Shell under ADR-023. Do not introduce a second application runtime.

Provide a Visual Form Builder, Visual View Builder and basic Page Designer, including drag-and-drop authoring with an alternative keyboard-accessible mechanism, structured responsive layouts and responsive preview. Provide a shared versioned UI Component Registry as a logical part of the existing UI architecture, distinct from the Module UI Registry and Field Type Registry. It describes compatible components and their supported presentation, layout, data-binding and action contracts; a semantic type may have multiple compatible UI representations. Provide appropriate editing and presentation support for all 23 accepted semantic field types in ADR-028, subject to each type's value and operation semantics. Computed or otherwise non-editable values must not become writable through component selection.

Provide basic data, layout, presentation and action components, such as text and choice inputs, date and reference pickers, attachments, sections, columns, tabs, accordions, headings/dividers, information boxes, status/read-only/computed values, related records and buttons. These are illustrative component families, not a closed implementation catalogue. Exact component parameters, availability, style, compatibility and external extension mechanisms remain open. No arbitrary user-supplied code, unrestricted styling/execution or takeover of trusted shell controls is introduced.

### Forms and views

Forms are independent presentation definitions bound to the shared logical entity model, not storage schemas or independent data sets. Support multiple purpose-specific forms for the same entity, including create/edit and read-only presentation as applicable. Forms can select, order and lay out compatible fields, configure display labels/help and expose declared eligible actions. Model constraints remain authoritative; a form cannot relax validation or confer write access.

Support the following seven conceptual 1.0 view types:
- Table View: record tables, columns, filtering, sorting, pagination and governed actions.
- Kanban View: records grouped into columns using a compatible field; movement that changes data is an authorized and validated write.
- Calendar View: records presented using compatible temporal fields.
- List View: compact record lists.
- Card / Gallery View: records displayed as cards.
- Detail View: individual records and permitted related data.
- Dashboard View: basic indicators, counts, charts and summaries from authorized data; not a full business-intelligence platform.

Multiple forms and views refer to shared records rather than duplicating business data. Views declare applicable entity/field bindings, displayed data, filters, sorting, grouping, linked forms/detail views and eligible actions; exact per-view contract and supported operations depend on compatibility and remain open. Bind to stable definition identities and verified instance context, not mutable labels. Validate incompatible or missing bindings (e.g. a calendar without a compatible date field). Govern source queries, aggregates, filters, lists, search, pagination and exports on the server; a hidden filter or column is not an access boundary.

Support named published views as part of the versioned module definition, and personal view preferences (e.g. column order, sort or filters) separate from the published definition. Preferences cannot broaden authorization or change the shared definition. Detailed persistence, synchronization and sharing remain open.

Basic Page Designer composes multiple compatible components/views and declared actions into responsive module pages, integrated through the existing shell, navigation and contribution contracts. Do not grant authors control of platform-owned session, global navigation or trusted system surfaces. Advanced BI and unrestricted pixel-level positioning are outside the proposed 1.0 minimum; their future scope remains open.

### Conditional presentation and actions

Support conditional visibility and editability and presentation of conditional requirements derived from governed validation rules. Conditional UI is not a new independent validation or authorization engine. Hiding a field does not automatically erase its value, remove required model constraints or revoke access; showing a field does not grant access. Prevent inconsistent or invalid declarations and enforce all applicable constraints on the server. Exact conflict diagnostics, expression language and evaluation rules remain open under ADR-028 and subsequent discovery.

Support declarative actions for ordinary record create/edit/delete, opening a detail or form, module navigation, view refresh and authorized compatible action bindings. Resolve actions under declared contracts and actual instance/lifecycle/capability/authorization context. Do not introduce arbitrary scripts or direct access to other modules. External operations and workflow invocation depend on separately governed contracts and later decisions; their catalogue and 1.0 coverage are not settled here.

### Shared form architecture and product boundaries

Visual Module Builder authors complete first-class Declarative Modules, with data models, forms, views and pages. Custom Forms focuses on configurable forms and collecting/reviewing responses. Reuse shared compatible form components, rendering, binding and validation contracts, rather than a separate form engine. A published module's ability to render its forms does not inherently depend on retaining Builder authoring access; actual dependencies and lifecycle policies still apply. Detailed Custom Forms features, including external/public access, technical component ownership, integration/automation functionality and precise product scope remain open. Advanced workflow and expression semantics are not decided here.

### Lifecycle, enforcement and preview

UI definitions belong to the versioned module definition. Draft design and preview do not alter active instances; publication, compatibility checks, approval, activation and upgrade follow ADR-016–019/025/026. Validate missing/removed fields, invalid component/type combinations, incompatible view bindings, unsatisfiable forms and missing/incompatible actions. Preview uses isolated fictional fixtures and responsive layouts, not an implicit grant of production data access. Non-executing package verification and isolated execution tests remain distinct.

Apply current server-side authorization, explicit denies, scope/instance isolation, lifecycle, module capabilities, validation and referential integrity across all resource operations, independently of UI restrictions. Filter data, UI metadata and aggregates under current authorization and clear no-longer-accessible content on context/access changes under ADR-023. Protect trusted shell UI, secrets and restricted data; apply mandatory audit. No field-level authorization details, privileged exception or new runtime technology are selected.

## Rationale and consequences

Option A (schema-generated UI only) is simpler but constrains complex workflows and layouts. Option B (full unrestricted visual designer) offers flexibility at the cost of significantly greater complexity, accessibility and consistency risks and potential runtime duplication. Option C combines a quick generated starting point with governed customization and reusable, responsive UI contracts. It requires a component registry, schema validation, compatible bindings, shared rendering and conformance/security testing; no particular frontend technology is mandated.

## Open details

UI definition and component schemas, registry implementation/extension and external provider availability in 1.0, detailed component and view catalogues/limits, layout/responsive rules, design system, accessibility and localization targets, action and query bindings, filtering/aggregation semantics, refresh/caching, personalization persistence/sharing, expression language, field-level authorization, detailed Custom Forms and automation coverage, versioning/migration and measurable acceptance criteria remain OPEN. Advanced BI and arbitrary pixel positioning are not part of the accepted minimum, not a decision to defer any prior requirement. Examples, names, sample records and visual prototypes are illustrative, not specifications. No implementation is authorized.

## Proposed verification cases

- Generate and visually customize forms/views using the same declarative contracts; render supported field types without weakening type semantics or model constraints.
- Use two distinct forms and multiple views over the same instance-owned entity without duplicating data; preserve stable bindings after label changes and reject incompatible field changes or absent sources.
- Compose a responsive page with compatible views/actions, including keyboard-accessible authoring/interaction; validate missing and incompatible components.
- Verify conditional visibility/editability/required indications do not bypass validation, confer access or implicitly erase values.
- Reject unauthorized writes even with visible actions, including Kanban status changes, and protect restricted rows/fields in queries and aggregates; recheck current scope, capabilities, lifecycle and authorization. Personal preferences cannot broaden access.
- Verify draft/preview editing and isolated fixture use do not change production interfaces or data, and publication follows existing governance. Shared form rendering does not require authoring access unless actual dependencies/policies require it.
- Protect trusted shell controls, deny arbitrary code and unauthorized external operations, apply mandatory audit without secrets.

These are proposed tests, not executed results.
