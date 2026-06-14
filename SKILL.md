---
name: fsd-tdd-writer
description: Use when you need to write a Functional Specification Document (FSD) and/or a Technical Design Document (TDD) for a feature or system — e.g. "spec this feature", "write a functional spec", "write a design doc", "create an FSD/TDD", or when making build-vs-buy / self-host-vs-managed-service decisions (auth, database, hosting, storage) for a planned feature. Here TDD means Technical Design Document, not test-driven development.
---

# fsd-tdd-writer

Produce two linked documents for a feature: a **Functional Specification Document (FSD)**
— *what* it does — then a **Technical Design Document (TDD)** — *how* it is built.
One run, two phases, a hard approval gate between them.

**TDD means Technical Design Document, NOT test-driven development. This skill writes
documents; it never writes code or tests.**

## Governing principle: relevance over completeness
The templates list many sections. Include the ones the feature actually needs; omit or
mark "N/A — <reason>" for the rest. Detailed where detail matters; never padded.

## Entry modes
Determine the mode from the request (ask if unclear), then enter at the right point:
- **new** (default) — FSD then TDD.
- **fsd-only** — produce the FSD and stop at the gate.
- **tdd-from-fsd** — an approved FSD exists; skip Phase 1, link it, run Phase 2.
- **revise-fsd** — load an existing FSD, edit, re-run the gate.
- **revise-tdd** — load an existing TDD (and its FSD), edit, then ask the user to review.
Always locate and link the paired document; preserve the shared date + slug.

## Phase 0 — Bounded context discovery
Runs in every entry mode, including TDD-only entries (`tdd-from-fsd`, `revise-tdd`).
Ground the spec without over-scanning. Read when present: `README*`, `docs/` and existing
`docs/specs/`, architecture docs, and manifests (`package.json`, `Cargo.toml`,
`pyproject.toml`, etc.). Read specific source modules only when the user names a feature
area pointing to them. Do not crawl the whole repo. End with a short
**"Context found / assumptions"** note for the user to correct.

## Phase 1 — FSD (interview, then write)
1. Interview the user **one question at a time** (never batch questions). Cover purpose,
   roles, detailed user stories, behaviors, edge cases, acceptance criteria, business
   rules, constraints, out-of-scope. Push for completeness over a happy-path.
2. Write the FSD using `references/fsd-template.md` to
   `docs/specs/<YYYY-MM-DD>-<topic>-fsd.md`.
3. **GATE:** ask for explicit approval. Soft signals ("ok maybe") do not pass. If the user
   requests edits, update the FSD and **ask again** — do not proceed to Phase 2 until
   approved. In `fsd-only` mode, stop here.

## Phase 2 — TDD (decide, then derive)
1. **Build-vs-buy pass.** Read the approved FSD and map it to needed capability areas with
   the relevance matrix — ask about an area **only** when the FSD implies its trigger:

   | Capability | Ask when the FSD implies… |
   |---|---|
   | Auth & identity | accounts, login, roles, permissions |
   | Backend & database | persisted data, records, state |
   | File & object storage | uploads, media, documents |
   | Hosting / deploy | a deployable service or app |
   | Background jobs / queues | async work, scheduling, notifications |
   | Realtime | live updates, presence, collaboration |
   | Search | querying/filtering large data |
   | Payments | billing, subscriptions, purchases |
   | Email / notifications | transactional messages, alerts |
   | Analytics | usage tracking, metrics |
   | Compliance / residency | regulated data, regional constraints |

   For each relevant area give a recommendation with trade-offs, then let the user choose
   (e.g. self-host Postgres vs. Supabase; roll-your-own auth vs. Clerk/Auth0; self-host vs.
   Vercel/Fly). Start with the **overall stance** (self-host/build-from-scratch vs. managed
   services). Always ask the catch-all: "Any platform constraints or preferred/forbidden
   vendors I should honor?" Record every choice with its rationale.
2. Draft the TDD using `references/tdd-template.md` to
   `docs/specs/<YYYY-MM-DD>-<topic>-tdd.md`, linking back to the FSD and putting the
   build-vs-buy outcomes in the **Decision Log** (the *Key Technical Decisions &
   Trade-offs* section).
3. Ask the user to review/edit.

## Outputs
- FSD: `docs/specs/<YYYY-MM-DD>-<topic>-fsd.md`
- TDD: `docs/specs/<YYYY-MM-DD>-<topic>-tdd.md`
- Use the **actual current date**. `<topic>` is lowercase kebab-case from the feature name.
- **Never silently overwrite.** If a target file exists, ask to confirm overwrite or write
  a `-2` suffixed variant.

## Out of scope
Writing code or tests; implementing the feature; project management/ticketing.
