# Product scope

Planned 1.0 modules (depth and acceptance criteria remain OPEN):

| Module | Intended purpose |
|---|---|
| Knowledge Base | Articles, categories and project knowledge |
| Announcements | Organizational and project communications |
| Employee Directory | Employee discovery and profiles |
| Routing Matrix | Operational routing and responsibility lookup |
| Document Management | Controlled document storage and access |
| Templates | Reusable responses and text templates |
| Schedule | Work scheduling |
| Custom Forms | Configurable data collection |
| Ticketing | Requests and issue handling |
| Asset Management | Asset tracking |
| Visual Module Builder | Governed no-code authoring of first-class Declarative Modules, logical models, fields, forms, views, basic page composition, declarative expressions, resource/permission authoring and governed contract/binding/extension authoring and visual schema evolution/migration authoring (ADR-026–033); detailed scope open |

Integration Hub with adapters and custom integrations is a product requirement. ADR-025 establishes the conceptual 1.0 developer SDK and tooling baseline; concrete tooling specifications remain open. Advanced automation remains an intended direction with precise 1.0 scope open. Do not interpret the module list as detailed functional specifications.

Visual Module Builder's conceptual 1.0 foundations are accepted in ADR-026–033, including the 23 semantic field types, generated/customized forms and seven view types, basic page composition and shared governed form contracts with Custom Forms. Detailed feature and acceptance criteria, Custom Forms scope, automation and integration coverage remain under discovery.

ADR-030 establishes a shared versioned Expression Engine, visual and textual authoring over a common expression model, governed function registry, typed bounded side-effect-free evaluation, authorized contexts and dependencies, cycle detection, safe failure behavior and isolated expression testing. Automation actions remain separately governed; exact language, function signatures, limits and persistence remain open.

ADR-031 establishes a shared logical Resource & Permission Registry and central authorization across module types, stable resource/operation identities, entity/record/field-level controls, custom business permissions, restrictive contextual policies, separated authoring and grant authority, non-granting role templates, protected derived outputs, permission inspection and isolated preview. Exact policy, query enforcement, revocation and migration mechanics remain open.

ADR-032 establishes visual binding, contract, mapping and extension authoring over existing platform contracts, required/optional provider-instance resolution, governed references, typed mappings and bounded transformations, eligible declarative query/command/event and UI extension contracts, approved integration consumption, basic dependency graph, compatibility review and isolated binding tests. Exact schemas, target resolution, reference/synchronization, failure, adapter and product coverage details remain open.

ADR-033 establishes visual version history/comparison, governed schema and dependency impact analysis, SemVer recommendations, automatic proposals for unambiguous changes and visual typed migration plans, controlled retirement, isolated dry run and authorized instance preflight, independent rollout paths, reversibility/recovery assessment and migration monitoring/history. Exact storage, execution, retention, recovery and technical contracts remain open.
