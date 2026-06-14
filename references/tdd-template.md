# Technical Design Document: <Feature Name>

> TDD — *how* the system is built. **This is a Technical Design Document, not
> test-driven development. Do not write code or tests here.**
> Fill the sections this feature needs; mark others "N/A — <reason>". Do not pad.

## Source FSD
- **Path:** `docs/specs/<YYYY-MM-DD>-<topic>-fsd.md`
- **Date / Approval status:** <date — approved>
- **Requirements traceability:** table mapping each component to the FR/US it serves.

## Architecture Overview
The shape of the system; a diagram or description of major parts and how they interact.

## Components & Responsibilities
Each component, its single responsibility, and its interface.

## Data Model
Entities, fields, relationships, key constraints.

## APIs / Interfaces
Endpoints / function signatures / contracts, with inputs and outputs.

## Key Technical Decisions & Trade-offs (Decision Log)
Each significant choice — especially build-vs-buy outcomes from Phase 2:
> **D-<n>: <decision>** — Options considered, choice, **why**, trade-offs accepted.

## Dependencies / Integrations
External systems and libraries, with explicit **owned-vs-third-party** responsibility boundaries.

## Security, AuthZ & Privacy
Authentication, authorization model, sensitive-data handling.

## Risks, Failure Modes & Mitigations
What can go wrong, how the system detects/recovers, mitigations.

## Verification Strategy
How the design will be validated — test approach and acceptance mapping.
**Describe the approach only; this skill does not write tests.**

## Open Questions
Unresolved technical questions.

---
> **Template guidance — do NOT copy this block into the final document.** For each optional
> item the feature actually needs, add it above as a real `## <Section>` heading; omit the
> rest. Never emit this guidance, the heading, or "N/A" placeholders.
- **Data Lifecycle** — migrations, retention, backups, deletion.
- **Deployment, Environments & CI/CD** — how it ships and runs.
- **Configuration & Secrets Management** — config surface, secret handling.
- **Observability** — logs, metrics, tracing, alerts, audit trails.
- **Background Jobs / Scheduling / Queues** — async work.
- **Performance & Scale Targets** — throughput, latency, limits.
- **Rollout, Feature Flags & Backout Plan** — safe release and rollback.
