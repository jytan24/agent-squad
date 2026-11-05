# Owner setup checklist

One-time steps for each new project. Do these before Phase 3, ideally before Phase 0.

## 1. Repository

- [ ] `git init` and push to a GitHub repo; default branch is `main`.
- [ ] Commit this template (`CLAUDE.md`, `.claude/agents/`, `docs/`, `.gitignore`).

## 2. Branch protection on `main`

GitHub → repo → Settings → Branches → Add branch ruleset (or classic rule) for `main`:

- [ ] Require a pull request before merging.
- [ ] Require approvals: **1** (that approval must be yours).
- [ ] Require review from Code Owners, with a `CODEOWNERS` file containing `* @your-github-username`.
- [ ] Dismiss stale approvals when new commits are pushed.
- [ ] Require status checks to pass before merging (select your CI job once the Platform agent has created it), and require branches to be up to date.
- [ ] Block force pushes and deletions.
- [ ] Do not add bypass actors, and enable "Do not allow bypassing the above settings" so even admins follow the rules.
- [ ] Keep the GitHub account or token the agents use **without** merge or admin rights, so agents cannot merge even if they try.

Note: a solo owner cannot approve their own PR if the PR author is the same GitHub account. Give the agents a separate account or token (a machine user or a fine-grained token), so your approval counts as the required review.

## 3. Secret scanning

GitHub → repo → Settings → Code security:

- [ ] Enable **Secret scanning**.
- [ ] Enable **Push protection**, so pushes containing secrets are blocked.
- [ ] Enable Dependabot alerts.
- [ ] Confirm `.gitignore` excludes `.env` and key files (already in the template). Real secrets live only in the host's secret store; the repo has `.env.example` with names only.
- [ ] If a secret is ever committed or pasted into chat, treat it as leaked: rotate it first, then clean up.

## 4. Verify which model each subagent ran on

Models are set in each agent's frontmatter. Planning agents use `opus`: `discovery`, `design-chapter`, `architecture-chapter`. Executing agents use `sonnet`: `platform`, `slice-builder`. `qa-chapter` uses `opus` so it stays a different model from `slice-builder`. The Coordinator is the main session, so its model is whatever you pick with `/model` (opus recommended, as it plans). Frontmatter is a request, not proof, so check what actually ran:

- [ ] **Check the override first.** The environment variable `CLAUDE_CODE_SUBAGENT_MODEL`, if set, overrides every subagent's `model` line. Run `echo $env:CLAUDE_CODE_SUBAGENT_MODEL` (PowerShell) and make sure it is empty. Also check `/config` and any `.claude/settings*.json` for a model override.
- [ ] **Check the configuration.** In Claude Code run `/agents` and open each agent and confirm the listed model matches the table above (`slice-builder` and `qa-chapter` must differ).
- [ ] **Check what ran.** After a real run, open the subagent transcripts under `~/.claude/projects/<project-folder>/` (the exact subfolder layout varies by Claude Code version; look for per-subagent `.jsonl` files or sidechain entries in the session file). Each assistant message records a `model` field. For example, in PowerShell:

  ```powershell
  Select-String -Path "$HOME\.claude\projects\*\*.jsonl" -Pattern '"model":"[^"]+"' -AllMatches |
    ForEach-Object { $_.Matches.Value } | Sort-Object -Unique
  ```

  Expect to see both model IDs. To tie each model to an agent, open the specific subagent's transcript rather than the whole folder.
- [ ] **Smoke test.** Before a real project, ask the Coordinator to invoke `slice-builder` and `qa-chapter` once each with the prompt "Reply with only the model ID you are running on", and compare the answers with the transcript. Model self-reports can be wrong, so trust the transcript's `model` field over the answer.

Different Claude models are a weaker "different AI" than a different vendor. If you want stronger independence for QA, run QA through a different provider's tool and feed its verdict to the Coordinator.

## 5. Limits of the agent tool lists

Tool lists in the agent files restrict which tools an agent can call, but not what a tool does:

- `discovery` has Write and Edit, and cannot be limited to `docs/` by tool list alone. Its "docs/ only" rule is an instruction. For a hard limit, add a permissions rule or a hook in `.claude/settings.json`.
- `qa-chapter` has Bash, which can modify files. Its "never edits" rule is an instruction. Review its transcript the first time it runs.
- `design-chapter` and `architecture-chapter` have no Bash, so they cannot post PR comments; the Coordinator relays their findings.
- The real backstop for "nothing is merged or deployed without you" is the GitHub branch protection in section 2.
