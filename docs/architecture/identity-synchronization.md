# Identity synchronization

ADR-012: configure authoritative source per attribute and provider; map external attributes/groups, support controlled overrides, conflict detection, dry runs, mass-change protection, history, retries and partial failure recovery. Example: HR controls employment status, directory controls name/email, AltCloud controls project roles, user controls preferences. These are illustrative mappings, not defaults.

External deactivation must not be bypassed by local override. Group mappings must respect project security and delegation boundaries. SCIM push and scheduled directory pulls are distinct mechanisms. Exact conflict precedence, provisioning contracts and reconciliation semantics remain OPEN.
