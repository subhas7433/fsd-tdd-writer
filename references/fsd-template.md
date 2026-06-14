# Functional Specification Document: <Feature Name>

> FSD — *what* the system does. Paired TDD: `docs/specs/<YYYY-MM-DD>-<topic>-tdd.md`.
> Fill the sections this feature needs; mark others "N/A — <reason>". Do not pad.

## Context / Source Notes
Grounded facts from project exploration and the assumptions this spec relies on.

## Overview / Summary
1–3 paragraphs: the problem and what this feature does.

## Goals & Non-Goals
- **Goals:** <bullet list>
- **Non-Goals:** <explicit list of what this will not do>

## Assumptions
Things taken as true for this spec to hold.

## User Roles / Personas
Each role and what it cares about.

## User Stories
Grouped by epic/role. Each:
> **US-<n>:** As a `<role>`, I want `<goal>`, so that `<benefit>`.

## Acceptance Criteria
Per user story, independently testable, traceable to its story ID:
> **AC-<n>.<m> (US-<n>):**
> - **Given** <context>
> - **When** <action>
> - **Then** <observable outcome>

## Functional Requirements
Numbered (FR-<n>), each linked to the story/AC it supports.

## Behaviors & User Flows
Step-by-step flows including edge cases and error states.

## Business Rules
Domain rules and invariants that must always hold.

## Inputs / Outputs / Data Handled
What goes in, what comes out, what is stored, user-visible external dependencies.

## Out of Scope
Explicitly excluded.

## Open Questions
- **Blocking:** must be answered before technical design.
- **Non-blocking:** can be resolved later.

---
> **Template guidance — do NOT copy this block into the final document.** For each optional
> item the feature actually needs, add it above as a real `## <Section>` heading; omit the
> rest. Never emit this guidance, the heading, or "N/A" placeholders.
- **Permissions / Visibility Rules** — who can see/do what.
- **Privacy / Compliance / Data Retention** — regulated data, retention.
- **Accessibility & Localization** — a11y and i18n requirements.
- **Success Metrics** — how success is measured.

---
**Revision History / Approval Status:** <date — status — note>
