# AI Agent Website Build Pipeline — Checklist & Roles

Nov 5, 2026 · @Tan Jin Yan

## Overview

Feature work ships in small vertical slices: one temporary builder takes each slice from prototype to tested code, while three chapter agents review every slice for design, architecture and quality. You talk only to the Coordinator, and nothing goes live without your approval.

**Structure:** matrix-lite, after Kenneth Lange's *How to Structure Your Engineering Teams*. It borrows Spotify's squads and chapters, Yammer's temporary task teams, Instagram's platform team and Amazon's single-metric "fitness function" per team. The goal is faster delivery than a stage-by-stage line, without losing engineering quality.

&#91;embedded content: matrix-lite pipeline · slices × chapters, owner gates\]

Discovery and Foundation run once. Each slice then passes the same rows in order, and a QA fail sends it back to its builder.

**Golden rules**

- No agent merges a PR, pushes to production, or deletes files without the owner's explicit approval.
- One boss: builders take instructions only from the Coordinator. Chapters review and comment; they never assign work.
- Chapters block only on written criteria (failing tests, a security issue, breaking the design system or architecture doc). Taste disagreements go to the Coordinator.
- Reviews happen on the PR, not as extra stages before work starts.
- QA is a different AI from the builder. A failed QA never reaches you for approval.
- Green CI is a signal, not a release ticket.
- Secrets, cookies and full `.env` files never go into chat or the repo.
- No invented numbers: no fake search volume, revenue, reviews, timelines or "guaranteed viral" claims.
- Every scope change goes into the PRD and slice list first.

## Process checklist

Phases 0–2 run once per project; Phase 3 repeats for every slice, and independent slices can run in parallel.

**Phase 0 — Kickoff (Coordinator)**

- [ ] Give the Coordinator: product idea in one line, target users, main user path, must-haves, explicit non-goals, brand name vs real production URL, red lines
- [ ] Coordinator restates scope back to you
- [ ] **Gate:** you confirm the scope

**Phase 1 — Discovery (Discovery agent)**

- [ ] Research brief: keyword directions (no search volumes), competitor notes from sites actually opened (others marked "not opened"), design references, open questions
- [ ] PRD saved to `docs/PRD.md`: goals, scope, user stories, rules and states, non-goals, risks and assumptions
- [ ] Slice list: PRD split into vertical slices (for example Auth, Credits & Payments, Core feature, History/Downloads), each with tickable acceptance criteria and one success criterion
- [ ] Slice dependencies marked (which slices need the platform, which need another slice)
- [ ] **Gate:** you confirm the brief and sign the PRD + slice list

**Phase 2 — Foundation (Platform agent, Design chapter, Architecture chapter)**

- [ ] Architecture chapter: one-page architecture doc (frontend, hosting, API, database and auth, storage, payments and webhooks, upstream AI, domain and HTTPS, where secrets live) + coding standards
- [ ] Design chapter: design system (colours, type, components, error-copy rules) + landing page prototype
- [ ] Platform agent: app shell, auth plumbing, database schema and migrations, CI and preview deploys, server-side secret storage
- [ ] Platform PR passes QA chapter like any slice
- [ ] **Gate:** you approve the architecture and design system (once)

**Phase 3 — Slice loop (repeat per slice)**

- [ ] Coordinator assigns the slice to a fresh builder with its PRD section, the design system and the architecture doc
- [ ] Builder: clickable prototype of the slice's screens with empty, loading, success, error and no-permission states
- [ ] Builder: unit tests first, then code (TDD); critical paths covered (credit deduct and refund, webhook processed once, no secrets in the browser)
- [ ] Builder: PR opened and kept OPEN, with preview link, test list and results
- [ ] Design chapter and Architecture chapter review on the PR; block only on written criteria
- [ ] QA chapter: code review, runs tests, clicks the slice's path on preview, tests failure handling, secrets and data isolation; Pass / Fail / Blocked
- [ ] Fail → back to the builder (bug fix starts with a test that reproduces it)
- [ ] Coordinator: approval pack in plain language (what the slice does, QA result, chapter notes, risks)
- [ ] **Gate:** you try the preview and reply "Approved"; only then is the slice merged and released, and its builder disbanded

**Phase 4 — v1 launch**

- [ ] After the last v1 slice, QA chapter runs the full user path across slices: land → trial → sign up → pay with test card → use core feature → download
- [ ] Coordinator confirms domain, URLs, payments mode and secrets for production
- [ ] **Gate:** you approve go-live

## Agent roster

Seven agents in three kinds: a squad side that builds (Coordinator, Discovery, builders), a platform that owns shared foundations, and chapters that keep quality consistent across slices.

| Agent | Kind | Borrowed from | Main deliverable | Lifespan |
| --- | --- | --- | --- | --- |
| 1. Coordinator | Product Owner + Eng. Manager | Amazon team lead | Slice assignments, approval packs | Whole project |
| 2. Discovery agent | Squad (front) | Research + PM merged | Brief, `docs/PRD.md`, slice list | Phase 1, and on scope changes |
| 3. Platform agent | Platform | Instagram Core Client / Infra | App shell, auth plumbing, schema, CI, secrets | Phase 2, then owns shared code |
| 4. Slice builders | Squad (temporary) | Yammer task teams | Prototype + code + tests for one slice | One slice, then disbanded |
| 5. Design chapter | Chapter | Spotify chapter lead | Design system, UI review on every PR | Whole project |
| 6. Architecture chapter | Chapter | Spotify chapter lead | Architecture doc, code review on every PR | Whole project |
| 7. QA chapter (different AI) | Chapter | Independent second opinion | Pass / Fail / Blocked per slice and for v1 | Whole project |

**Decision rights**

| Decision | Who decides | Who can block |
| --- | --- | --- |
| What to build next, slice priority | Coordinator, within the signed PRD | You |
| Standards: design system, architecture, coding rules | The relevant chapter, approved by you in Phase 2 | — |
| Whether a PR meets standards | Chapters | Chapters, on written criteria only |
| Whether a slice works | QA chapter | QA chapter (Fail) |
| Chapter vs builder disagreement | Coordinator | You, if it touches scope or release |
| Merge and go-live | You | — |

### 1. Coordinator (Product Owner + Engineering Manager)

- **Does:** turns your idea into a scope brief; sets slice order and each slice's success criterion; assigns slices to builders; settles chapter disagreements; writes the plain-language approval pack; enforces the golden rules.
- **Does not:** write feature code, merge, deploy, skip QA, invent timelines or numbers.
- **Done when:** you only talk to it, and every merge has your recorded approval.

### 2. Discovery agent (Research + Product)

- **Does:** research brief from sites it actually opened; PRD with non-goals; splits the PRD into vertical slices with acceptance criteria and dependencies; asks you about gaps instead of filling them.
- **Does not:** design screens, write code, invent search volumes, revenue or reviews, add non-goals back into v1.
- **Done when:** every slice has testable criteria and you can say in plain words what is in and out.

### 3. Platform agent

- **Does:** builds the shared foundation before slices start (app shell, auth plumbing, schema and migrations, CI, preview deploys, server-side secrets); afterwards owns changes to shared code that builders request.
- **Does not:** build slice features, change shared code without a PR through QA, expose secrets.
- **Done when:** builders can start a slice without touching the foundation.

### 4. Slice builders (one per slice, temporary)

- **Does:** builds one slice end to end: prototype with all states, unit tests first, then code; opens an OPEN PR with preview link and test results; fixes QA fails starting with a reproducing test.
- **Does not:** take instructions from chapters, change shared code directly, expand scope, merge, deploy, weaken tests to pass CI.
- **Done when:** the slice passes QA, you approve it, and it is merged; then the builder is disbanded.

### 5. Design chapter

- **Does:** defines the design system and landing page in Phase 2; reviews every slice's screens for consistency and plain-language error copy; redoes any look you reject.
- **Does not:** assign work, block on personal taste, write feature code.
- **Done when:** every slice looks like part of one product.

### 6. Architecture chapter

- **Does:** owns the architecture doc and coding standards; reviews every PR for duplicated code, tech debt, misuse of shared modules and security issues; flags when a slice needs a platform change.
- **Does not:** assign work, rewrite builders' code, merge.
- **Done when:** slices share one codebase without duplicated logic or growing debt.

### 7. QA chapter (a different AI)

- **Does:** per slice: reviews code against PRD, design and architecture; checks unit tests are real and runs them; clicks the slice's path on preview; tests failure, refund, secrets and data isolation. For v1: runs the full user path across all slices.
- **Does not:** fix code itself to pass, accept green CI as proof, hide failures, merge.
- **Done when:** every verdict is clear at a glance and every Fail can be reproduced.

## After launch and common fixes

After launch, every change is a new slice through the Phase 3 loop; chapter reviews, QA and your approval are never skipped.

**Iteration rules**

- New feature → Discovery adds it to the PRD and slice list → a fresh builder runs the slice loop.
- Bug fix → a builder first writes a test that reproduces the bug, then fixes it.
- New marketing pages → reuse existing templates and content config, reviewed by the Design chapter; no redesign.
- Keep slices small and release them separately (UX fixes apart from growth pages) so any one can be rolled back.
- Scope every slice: "change only this; do not touch auth, payments or the core feature." Shared-code changes go through the Platform agent.
- Revisit the structure as the project grows: for a tiny site, Coordinator + one builder + QA chapter is enough.

**When something goes wrong**

| Symptom | What to tell the Coordinator |
| --- | --- |
| Coordinator starts coding or merging | "Stop. You coordinate only; code belongs to the builder; merges wait for me." |
| Brief or PRD contains invented numbers | "Remove invented figures; keep directions and facts from pages you opened." |
| A chapter assigns work to a builder | "Chapters review only. Send requests through the Coordinator." |
| A chapter blocks on taste, not criteria | "Name the written rule it breaks, or the Coordinator decides." |
| Two slices build the same logic | "Architecture chapter: move it into shared code via the Platform agent." |
| Builder submitted without unit tests | "Rejected. Add tests first, then resubmit to QA." |
| Slice reaches you before QA passed | "Rejected. A failed or missing QA never comes to me." |
| Site says success but the output won't play | Check the file is actually stored, and playback goes through your own domain. |
| Builder silent for 20–30 minutes | Ask it to report the blocker: queue, network, or failing tests. |

Source: Kenneth Lange, *How to Structure Your Engineering Teams* (First Edition), chapters 2–3.
