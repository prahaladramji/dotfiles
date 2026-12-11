---
name: dev-ops
description: >-
  Cross-machine Git signing guardrails, chezmoi dotfiles synchronization, and
  AI workspace upkeep across laptop (macOS), draco (Synology NAS), and ai-workspace.
  Activate when committing/pushing changes, editing dotfiles (~/.local/share/chezmoi),
  or maintaining the remote agy/claude workspace environment.
---

# Cross-Machine Dev & Dotfiles Workflow

## 1. Signed Git Guardrails (`git-guard`)
Always run `git-guard` before committing or pushing in any repository:
- Pre-flight check (verifies `commit.gpgsign=true`, signing key availability, `.githooks` activation, and runs `.githooks/pre-commit` if present):
  ```bash
  git-guard preflight [repo-dir]
  ```
- Verify cryptographic signature on `HEAD`:
  ```bash
  git-guard verify-head [repo-dir]
  ```
- Never pass `--no-gpg-sign` or `--no-verify`. On macOS (`laptop`), run `git` locally (e.g. `git -C /Volumes/docker ...`), never inside `ssh draco`.

## 2. Cross-Machine Dotfiles (`chezmoi-sync`)
`chezmoi-sync` runs locally on `laptop` and `draco` host, and automatically dispatches over `ssh draco` when invoked inside `ai-workspace`:
- Inspect drift & repo status: `chezmoi-sync status`
- Apply template changes locally: `chezmoi-sync apply`
- Pull latest `dotfiles.git` and apply: `chezmoi-sync pull`
- Run `git-guard`, sign commit of staged changes, and push `dotfiles.git`:
  ```bash
  chezmoi-sync push "feat: concise commit message"
  ```

## 3. Agent Workspace Upkeep (`ai-workspace`)
- Global rules live in `~/.local/share/chezmoi/.chezmoitemplates/ai-global-rules.md` (rendered to `GEMINI.md` and `CLAUDE.md`).
- Global skills live in `~/.local/share/chezmoi/.chezmoitemplates/skills/<name>/SKILL.md` (rendered to `~/.gemini/antigravity/skills/` and `~/.claude/skills/`, and mounted `:ro` into `ai-workspace`).
- To update `agy`/`claude` or pick up new mounts in `ai-workspace`, run `hl stack update agents` (or `hl stack restart agents`).
