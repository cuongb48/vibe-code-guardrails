---
name: vibe-code-audit
description: >-
  Audits code changes, pull requests, repositories, or pre-deployment builds
  against the 50 common vibe coding mistakes (Security, Database, Backend,
  UI/UX, and AI Workflow) with a 10-point release checklist. Use when the user
  asks to review/audit code before committing or deploying, check for security,
  RBAC/IDOR, DB N+1, UI bugs, or vibe-coding pitfalls.
---

# Vibe Code Audit (50 Common Mistakes)

Perform a structured, evidence-based audit against the full 50-mistake catalog without guessing or trusting prior "done" claims.

## Steps

1. **Read the scope first**
   - Inspect `git status -s`, `git diff --stat`, and only the relevant changed files (skip `node_modules/`, `vendor/`, build outputs, and lockfiles unless dependency changes are in scope).
   - When doing a deep/full audit or citing exact mistake IDs (`01/50`–`50/50`), load the complete reference table: [50-mistakes-reference.md](./references/50-mistakes-reference.md).

2. **Audit across all 5 categories**
   - **Security (`01`–`10`):** FE secrets, backend auth/RBAC (*Default Deny*), RLS/scoping, IDOR on `/{id}`, `.env` staged/committed, rate limits, input/upload validation (MIME, size, traversal), secret logging, leaked stack traces/provider errors, webhook HMAC signatures.
   - **Database (`11`–`20`):** migration parity, manual prod schema edits, dev vs prod DB separation, indexes, N+1 queries, silent row-limit truncation, `UNIQUE`/`FK` constraints, multi-write transactions, backup/restore plan, timezone consistency.
   - **Backend & Architecture (`21`–`30`):** base64 files in DB, architecture fit, duplicated helpers, oversized files, swallowed `try/catch`, missing double-submit idempotency, missing external timeouts/retries, heavy sync requests, hardcoded AI model names, hallucinated/deprecated packages.
   - **UI/UX (`31`–`40`):** horizontal table scroll ergonomics, loading flicker, disabled submit/spinner states, empty/error states, mobile viewport (`390–430px`), clipped modals/dropdowns, missing post-save refetch, lost form drafts on refresh, inconsistent design/native `prompt`/`confirm`, Vietnamese font/overflow issues.
   - **AI Workflow (`41`–`50`):** leftover worktrees, stray draft `.md`/temp files, retry loop limits (max 3), missing spec/plan, mock data in prod, unapproved destructive/prod commands, out-of-scope edits, unverified "done" claims, weakened tests, direct-to-prod deploys without rollback.

3. **Run real verification (when authorized and applicable)**
   - Verify syntax/lint, build, automated tests, and (for UI changes) real browser checks. Never modify assertions just to make tests pass.

4. **Produce the Audit Report**
   - Open with **`VERDICT: PASS`** or **`VERDICT: FAIL`**.
   - List findings in a concise table: `Rule ID | Severity (P0/P1/P2) | file:line | Issue | Required Fix`.
   - Finish with the **10-Point Quick Checklist** status (`PASS` / `FAIL` / `N/A` / `NOT VERIFIED`) and state clearly what was actually tested versus not tested.
