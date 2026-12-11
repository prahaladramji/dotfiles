# Personal AI Agent Guidelines

## Engineering & Configuration Style
- Keep solutions simple, standard, and declarative. Avoid fragile workarounds, monkey-patches, or bespoke hacks.
- When styling dashboards, editors, or UI themes, default to the **Everforest** (Dark Medium) palette unless asked otherwise.

## Git & Security Discipline
- Always keep commit signing enabled (`commit.gpgsign = true`); never pass `--no-gpg-sign` or bypass Git hooks.
- Never commit raw secrets, tokens, private keys, or `.env` files to version control.
- Cross-machine dotfiles (`laptop` and `synology-nas`) are managed via `chezmoi` (`~/.local/share/chezmoi`, `git@github.com:prahaladramji/dotfiles.git`).
{{- if eq .profile.type "laptop" }}
- On this Mac (`laptop`), commits sign via local GPG (`93AD8FA0D1747C25`) and SSH pushes authenticate via 1Password (`~/.1password/agent.sock`). Run `git` locally on macOS (e.g., `git -C /Volumes/docker ...`), never inside `ssh draco`.
{{- else if eq .profile.type "synology-nas" }}
- On `draco` (`synology-nas`), commits sign headlessly via `gpg.format = ssh` (`~/.ssh/id_ed25519_draco_sign`) and GitHub pushes authenticate via `~/.ssh/id_ed25519_draco_auth`.
{{- end }}

## Homelab Location
- Primary homelab repository lives at `/volume1/docker` on Synology NAS `draco` (`git@github.com:prahaladramji/homelab.git`), mounted at `/Volumes/docker` on macOS when connected.
- Use `git-guard preflight` / `git-guard verify-head` before commits/pushes and `chezmoi-sync status|apply|pull|push` for cross-machine dotfiles sync (see global `dev-ops` skill).
