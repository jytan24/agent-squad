# agent-squad

A template for building a website with a matrix-lite multi-agent pipeline run from Claude Code. You talk only to the Coordinator (the main Claude Code session); it delegates to subagents and stops at every owner gate until you approve. Nothing is merged or deployed without you.

Full process: [docs/PIPELINE.md](docs/PIPELINE.md). Coordinator rules: [CLAUDE.md](CLAUDE.md).

## What's in the template

| Path | Purpose |
| --- | --- |
| `CLAUDE.md` | Coordinator rules: golden rules, decision rights, phases, gates |
| `.claude/agents/` | Subagents: `discovery`, `platform`, `slice-builder`, `design-chapter`, `architecture-chapter`, `qa-chapter` |
| `docs/PIPELINE.md` | The pipeline specification |
| `docs/PRD.md`, `docs/slices.md`, `docs/architecture.md`, `docs/design-system.md` | Empty templates the agents fill in |
| `SETUP.md` | One-time GitHub and verification checklist |

## Start a new project from this template

1. **Copy the template.** On GitHub use "Use this template", or copy this folder to a new directory. Do not reuse the filled-in `docs/` files from another project: reset `PRD.md`, `slices.md`, `architecture.md` and `design-system.md` to their empty headings.
2. **Initialise git and create a GitHub repo** (`git init`, then create the repo and push `main`).
3. **Work through [SETUP.md](SETUP.md):** branch protection on `main`, secret scanning, and checking which model each subagent runs on.
4. **Open Claude Code in the project folder.** It reads `CLAUDE.md` and acts as the Coordinator.
5. **Kick off (Phase 0).** Give the Coordinator, in plain language: the product idea in one line, target users, main user path, must-haves, explicit non-goals, brand name vs real production URL, and red lines. It restates the scope back to you.
6. **Approve at each gate.** Reply with an explicit "Approved" at Gate 0 (scope), Gate 1 (PRD + slices), Gate 2 (architecture + design system), each slice (after you've tried the preview), and Gate 4 (go-live). You merge PRs yourself on GitHub; the agents never do.

Never paste secrets, cookies or full `.env` files into chat. Put real values in your host's secret store and keep only `.env.example` (names, no values) in the repo.
