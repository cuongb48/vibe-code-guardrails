# Vibe Code Guardrails (50 Rules)

Global Antigravity plugin packaging:
- **`rules/AGENTS.md`**: concise always-on guardrails distilled from the 50 common vibe coding mistakes (Security, Database, Backend, UI/UX, AI Workflow).
- **`skills/vibe-code-audit/`**: on-demand audit skill (`SKILL.md` + full `references/50-mistakes-reference.md` covering all 50/50 items).

## Sync to Another Machine
1. **GitHub (Recommended):** Push this folder to a private/public Git repo, then on the new machine run:
   - Windows: `git clone <repo-url> "$env:USERPROFILE\.gemini\config\plugins\vibe-code-guardrails"`
   - macOS/Linux: `git clone <repo-url> ~/.gemini/config/plugins/vibe-code-guardrails`
2. **Manual Copy:** Copy this entire `vibe-code-guardrails` directory into `%USERPROFILE%\.gemini\config\plugins\` (Windows) or `~/.gemini/config/plugins/` (macOS/Linux). Never copy `config.json`.
3. **Per-Project Team Share:** Copy into `<project-root>/.agents/plugins/vibe-code-guardrails/` and commit it to the project repository.
