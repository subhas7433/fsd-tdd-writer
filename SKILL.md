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
The templates list many sections, including an "Include only when relevant" block at the
end. That block is **author guidance, not output**: promote the items the feature needs
into real `##` sections and omit the rest. Never copy the "Include only when relevant"
heading or unused / "N/A" bullets into the finished document. Detailed where detail
matters; never padded.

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
Ground the spec without over-scanning. Read manifests (`package.json`, `Cargo.toml`,
`pyproject.toml`, etc.) and `README*`. For `docs/` and existing `docs/specs/`, **list the
directory first** and open only obviously-relevant files (architecture, design, prior
specs); in large doc trees, grep for the feature's keywords rather than opening files
wholesale. Read specific source modules only when the user names a feature area pointing to
them. Do not crawl the whole repo. End with a short **"Context found / assumptions"** note
for the user to correct.

## Phase 1 — FSD (interview, then write)
1. Interview the user **one question at a time** (never batch questions). Cover purpose,
   roles, detailed user stories, behaviors, edge cases, acceptance criteria, business
   rules, constraints, out-of-scope. Push for completeness over a happy-path.
2. Write the FSD using `references/fsd-template.md` to
   `docs/specs/<YYYY-MM-DD>-<topic>-fsd.md`.
3. **Traceability self-check** (before the gate): every user story has ≥1 acceptance
   criterion; every functional requirement traces to a story/AC; no orphan stories, ACs, or
   FRs. Fix any gap before presenting.
4. **GATE:** ask for explicit approval. Soft signals ("ok maybe") do not pass. If the user
   requests edits, update the FSD and **ask again** — do not proceed to Phase 2 until
   approved. On approval, set the FSD's **Revision History / Approval Status** footer to
   approved (date + "approved") before continuing. In `fsd-only` mode, stop after the footer.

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
   vendors I should honor?" Also surface any **included optional TDD section** that carries
   a provider/platform choice — CI/CD, secrets management, observability, feature-flags /
   rollout — as its own build-vs-buy decision before drafting (only when that section
   applies). Record every choice with its rationale.
2. Draft the TDD using `references/tdd-template.md` to
   `docs/specs/<YYYY-MM-DD>-<topic>-tdd.md`, linking back to the FSD and putting the
   build-vs-buy outcomes in the **Decision Log** (the *Key Technical Decisions &
   Trade-offs* section).
3. Ask the user to review/edit.

## Outputs
- FSD: `docs/specs/<YYYY-MM-DD>-<topic>-fsd.md`
- TDD: `docs/specs/<YYYY-MM-DD>-<topic>-tdd.md`
- **Date & slug:** `new` and `fsd-only` use the **actual current date** and a fresh
  lowercase-kebab-case `<topic>`. All resume/revision modes (`tdd-from-fsd`, `revise-fsd`,
  `revise-tdd`) **inherit the source document's date and slug** so the pair stays linked —
  do not re-stamp with today's date.
- **Never silently overwrite.** If a target file exists, ask to confirm overwrite or write
  a `-2` suffixed variant.

## Out of scope
Writing code or tests; implementing the feature; project management/ticketing.
