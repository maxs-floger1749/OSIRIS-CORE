# OSIRIS / OSIRIS-CORE architecture boundary

Status: proposed architecture decision (2026-12-20)

## Decision

OSIRIS-CORE is the reusable platform and execution kernel. OSIRIS is the product/application layer built on top of that kernel. The repositories should be integrated through versioned, typed interfaces and a pinned CORE dependency, not collapsed into one unstructured source tree.

The same capability must have one canonical implementation. Product code may adapt or configure a CORE capability, but must not fork its core policy or execution logic.

## Responsibility split

### OSIRIS-CORE owns reusable mechanisms

- Runtime lifecycle, configuration, dependency injection and service composition.
- Identity, authentication primitives, authorization scopes, approvals and audit events.
- Task planning/execution contracts, durable task state, scheduling, retries, cancellation and concurrency claims.
- Memory, knowledge graph, evidence/provenance and retrieval interfaces.
- Tool/plugin and integration registry, health checks, typed adapters and event bus.
- Device/robotics abstractions, telemetry, safety supervisor contracts, interlocks and operator-approval protocol.
- Common observability, diagnostics, error taxonomy, storage interfaces and migrations.
- Shared policy primitives for privacy, retention, data classification and safe operation.

CORE provides mechanisms and enforceable contracts; it does not decide product-specific UX or silently grant permissions.

### OSIRIS owns product experiences and domain workflows

- JARVIS, EVA and ARES personalities, user experiences, conversation flows and product-specific orchestration.
- Dashboard, mobile/web UI, API presentation routes and user-facing notifications.
- Domain modules and workflows: situational awareness, market/revenue analysis, financial analyst, research workspaces, build/workshop experiences and product-specific reports.
- Product configuration, branding, deployment composition and customer-specific integrations.
- Domain-specific decision support built on CORE services.

Where a domain module becomes reusable across products, extract its stable engine and contracts to CORE while keeping its product UI and workflow in OSIRIS.

## Dependency direction

OSIRIS -> OSIRIS-CORE is the only allowed dependency direction.

CORE must not import OSIRIS application modules, UI code, product configuration, or product database schemas. Shared contracts belong in CORE. OSIRIS may provide implementations through explicit adapter interfaces where CORE intentionally defines a port.

## Migration rules

1. Inventory source files, package boundaries, imports, tests, runtime entry points and data ownership before moving implementation.
2. Classify each capability as CORE, OSIRIS product, or adapter; identify duplicates and incompatible contracts.
3. Move one bounded capability at a time. Preserve behavior with characterization and contract tests before deleting the old implementation.
4. Publish CORE as a versioned package/artifact (or a pinned Git dependency during transition). Pin OSIRIS to an exact tested revision; avoid floating main-branch dependencies.
5. Keep compatibility adapters in OSIRIS temporarily, then remove them after callers migrate and tests prove parity.
6. Keep database ownership explicit. CORE owns only its platform tables/migrations; product schemas remain in OSIRIS unless a deliberate schema migration is reviewed.
7. Require CI, security review, migration/rollback notes and integration tests before each merge. Do not merge while checks are failing or unavailable.
8. Measure startup time, request latency, memory, bundle size and task throughput before/after. A repository merge alone does not improve runtime performance; shared code, reduced duplication and fewer process/network boundaries can.

## Safety and data boundaries

- Hardware and robotics actions remain mediated by deterministic safety checks, least-privilege scopes, fresh approval, telemetry and manual emergency stop. An LLM may propose plans but must not directly issue raw actuator commands.
- CORE must not weaken OSIRIS safety, privacy or authorization policy during extraction.
- Never inspect, copy, extract, stage, commit, download or upload any `.osiris_data` content as part of this migration. A compressed archive that may contain `.osiris_data` is not safe to download merely because a later filter would omit those entries. Do not run an archive-inventory workflow against the current unredacted archive parts. Use a user-provided redacted export that excludes `.osiris_data` before transfer, or obtain separate explicit authorization for a different handling method.
- Do not infer production readiness from passing unit tests; physical-device and deployment validation remain separate.

## Initial migration candidates

Subject to source inventory and duplicate analysis, evaluate these first:

1. Authorization, approval and audit primitives.
2. Task planner/executor contracts, durable task store and single-flight/distributed claims.
3. Integration registry, health gating and typed plugin contracts.
4. Knowledge evidence/provenance primitives.
5. Device capability and safety contracts.

Do not move whole JARVIS/EVA/ARES experiences into CORE. Extract only reusable engines and contracts.

## Acceptance criteria

- No dependency from CORE to OSIRIS.
- One canonical implementation per shared capability.
- Stable versioned public interfaces and pinned dependency versions.
- Contract tests run in both repositories.
- No regression in product behavior or safety gates.
- Migration and rollback instructions are documented.
- `.osiris_data` remains untouched.
