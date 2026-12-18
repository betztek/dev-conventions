---
name: "wrap-session"
description: "End-of-session wrap-up for Claude Code. Use when the user says wrap up, end session, or asks about outstanding tasks and what to document for the next session."
---

# Wrap session

Goal: the next session (possibly a fresh cloud VM with no conversation history) can pick up from the repo alone, and **no work from this session is left stranded on an unmerged branch**.

1. **Find the repo's existing notes file.** Use the one `CLAUDE.md` names. Otherwise look for `docs/STATUS.md`, `docs/HANDOFF.md`, `TODO.md`, `NOTES.md`, or a status section in the README. Use what's there. Create `docs/STATUS.md` only if nothing exists.
2. **Outstanding work.** List anything unfinished from this session: open TODOs added in code, failing or skipped tests, half-done changes, decisions still waiting on the user.
3. **Update the notes file.** Mark finished items done or remove them. Add new open items. Add a short "Next session" block: current state, next 1–3 steps, dead ends tried and why they failed. Keep it terse and written for Claude. Replace what changed; don't append a dated section per session. Session results go in the PR body; durable findings go in the doc they belong to. Keep the file under about 100 lines.
   **Skip this step when nothing material changed** since the notes were last written. Merged PRs, PR state, and other facts git history already shows are not material. Then the wrap-up makes no notes commit and no PR, and the reply says the notes are current. Otherwise every wrap-up after a merge would open a PR just to record that merge.
4. **Owner doc map (private repos only).** `gh api repos/<owner>/<repo> --jq .private`; skip if `false`. If the README has a "For the owner" section, check that each link still resolves and that docs this session added for the owner to read or review are linked; fix either on the current branch and commit it in step 6. No such section: propose adding one (`template/README.md` in betztek/dev-conventions).
5. **CLAUDE.md.** Propose edits only for durable rules learned this session (commands, gotchas, conventions). Never put status or task lists in CLAUDE.md.
6. **Git.** Check `git status` and unpushed commits. Commit the notes file and any other uncommitted work on the current branch and push it — in cloud sessions anything not pushed is lost when the VM is reclaimed. Do not merge to the default branch. If the branch has no PR yet, open one: a draft if the work is unfinished. If the work is finished and its checks pass, mark a draft ready (`gh api -X POST repos/<owner>/<repo>/pulls/<n>/ccr/ready_for_review`) and wait for the user's approval. Unfinished work stays draft; say in the notes file what's left.
7. **Unmerged-work audit.** Run this last, after step 6's pushes, in every repo this session touched.

   **Scope: this session's branches only** — branches this session created or committed to. Identify them from the session's own history. If that is unclear (e.g. after context compaction), a branch is this session's if its unmerged commits carry this session's `Claude-Session:` trailer: `git log --oneline origin/<default>..origin/<branch> --grep '<session id>'`. Every other branch belongs to another session or to the user: never commit to it, push it, rebase it, or open, close or edit a PR for it — another session may still be working on it.

   - `git fetch origin` and find the default branch.
   - For each of this session's branches: `git log --oneline origin/<default>..origin/<branch>`. Any output = unmerged work, unless a PR from it was squash- or rebase-merged: `gh api 'repos/<owner>/<repo>/pulls?state=closed&head=<owner>:<branch>' --jq '.[]|select(.merged_at)|[.number,.head.sha]|@tsv'`. If that SHA is the branch tip, the branch is merged; commits after it are still unmerged.
   - Its PR: `gh api 'repos/<owner>/<repo>/pulls?state=open&head=<owner>:<branch>' --jq '.[]|[.number,.title,.head.sha,(if .draft then "draft" else "ready" end)]|@tsv'`. Report draft or ready.
   - Use `gh api` (REST) throughout: `gh pr …` commands go through GraphQL, which cloud sessions refuse.
   - For each such PR, check its **current head**, not an earlier run:
     - Checks: `gh api repos/<owner>/<repo>/commits/<head sha>/check-runs --jq '.check_runs[]|[.name,.status,.conclusion]|@tsv'`. Report the required one (`ci-ok` where it exists). Pending is not green; report it as pending. No check runs: say "no CI".
     - Mergeability: `gh api repos/<owner>/<repo>/pulls/<n> --jq '[.mergeable,.mergeable_state]|@tsv'`. GitHub computes this lazily: if `mergeable` is null, wait a few seconds and query once more; if still null, report it as unknown rather than guessing.
   - One of this session's branches with unmerged commits and **no open PR** is the dangerous case: open a PR for it (or ask the user whether to drop it). Never leave it silent.
   - Local commits never pushed: `git log --branches --not --remotes --oneline`. On a shared machine or worktrees this can include other sessions' branches: push only this session's.
   - Other sessions' open PRs, read-only: `gh api 'repos/<owner>/<repo>/pulls?state=open' --jq '.[]|[.number,.title,.head.ref]|@tsv'`, minus this session's. No check or merge queries, no action.
8. **Reply.** Start with an **Unmerged** section, before anything else, covering this session's branches only:
   - one line per PR/branch: repo, PR number (or "no PR"), title, check state, conflicts, what merging it delivers;
   - or the literal line **"Nothing unmerged."** when the audit found nothing. Never omit this section.
   - then, only if there are any, one line: **Other open PRs (not this session):** repo #n title, …
   Then a short summary: what's outstanding, what was documented, and the branch/PR.