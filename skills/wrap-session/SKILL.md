---
name: "wrap-session"
description: "End-of-session wrap-up for Claude Code. Use when the user says wrap up, end session, or asks about outstanding tasks and what to document for the next session."
---

# Wrap session

Goal: the next session (possibly a fresh cloud VM with no conversation history) can pick up from the repo alone, and **no work from this session is left stranded on an unmerged branch**.

1. **Find the repo's existing notes file.** Use the one `CLAUDE.md` names. Otherwise look for `docs/STATUS.md`, `docs/HANDOFF.md`, `TODO.md`, `NOTES.md`, or a status section in the README. Use what's there. Create `docs/STATUS.md` only if nothing exists.
2. **Outstanding work.** List anything unfinished from this session: open TODOs added in code, failing or skipped tests, half-done changes, decisions still waiting on the user.
3. **Update the notes file.** Mark finished items done or remove them. Add new open items. Add a short "Next session" block: current state, next 1–3 steps, dead ends tried and why they failed. Keep it terse and written for Claude.
4. **CLAUDE.md.** Propose edits only for durable rules learned this session (commands, gotchas, conventions). Never put status or task lists in CLAUDE.md.
5. **Git.** Check `git status` and unpushed commits. Commit the notes file and any other uncommitted work on the current branch and push it — in cloud sessions anything not pushed is lost when the VM is reclaimed. Do not merge to the default branch; open or update a PR and wait for the user's approval.
6. **Unmerged-work audit.** Run this last, after step 5's pushes, in every repo this session touched.

   **Scope: this session's branches only** — branches this session created or committed to. Identify them from the session's own history. If that is unclear (e.g. after context compaction), a branch is this session's if its unmerged commits carry this session's `Claude-Session:` trailer: `git log --oneline origin/<default>..origin/<branch> --grep '<session id>'`. Every other branch belongs to another session or to the user: never commit to it, push it, rebase it, or open, close or edit a PR for it — another session may still be working on it.

   - `git fetch origin` and find the default branch.
   - For each of this session's branches: `git log --oneline origin/<default>..origin/<branch>`. Any output = unmerged work.
   - Its PR: `gh pr list -R <owner>/<repo> --head <branch> --state open --json number,title`.
   - For each such PR, check its **current head**, not an earlier run:
     - Required checks: `gh pr checks <n> -R <owner>/<repo> --required`. Pending is not green; report it as pending.
     - Mergeability: `gh pr view <n> -R <owner>/<repo> --json mergeable,mergeStateStatus`. GitHub computes this lazily: if it returns UNKNOWN, wait a few seconds and query once more; if still UNKNOWN, report it as unknown rather than guessing.
   - One of this session's branches with unmerged commits and **no open PR** is the dangerous case: open a PR for it (or ask the user whether to drop it). Never leave it silent.
   - Local commits never pushed: `git log --branches --not --remotes --oneline`. On a shared machine or worktrees this can include other sessions' branches: push only this session's.
   - Other sessions' open PRs, read-only: `gh pr list -R <owner>/<repo> --state open --json number,title,headRefName`, minus this session's. No check or merge queries, no action.
7. **Reply.** Start with an **Unmerged** section, before anything else, covering this session's branches only:
   - one line per PR/branch: repo, PR number (or "no PR"), title, check state, conflicts, what merging it delivers;
   - or the literal line **"Nothing unmerged."** when the audit found nothing. Never omit this section.
   - then, only if there are any, one line: **Other open PRs (not this session):** repo #n title, …
   Then a short summary: what's outstanding, what was documented, and the branch/PR.