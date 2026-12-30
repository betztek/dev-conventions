# Propagating conventions to repos

The monthly review (`docs/SOURCES.md`, on the 2nd) brings outside guidance
into this repo. This task does the reverse: it carries what changed here out
to the repos, as one PR per repo. It runs on the 9th, so the review PR
has a week to merge, but it doesn't wait for it. It sends whatever is on
`main`, including changes from ordinary sessions.

Each repo's `CLAUDE.md` names the dev-conventions commit it was last brought
in line with: `Conventions: betztek/dev-conventions CONVENTIONS.md @ <sha>`.
A run proposes only what changed between that commit and `main`, so turned-down
proposals don't come back. Every update PR moves the commit forward, including
when you drop some of its proposals.

Nothing about the target repos is written here: this repo is public, they
may not be. Baselines live in each repo; results live in the run's session
and the PRs.

## Setup

Scheduled task "Monthly conventions propagation", created 2026-12-18 from a
session (claude.ai/code/routines to edit it):

- Schedule: cron `41 20 9 * *` (UTC: the 9th, midday US time).
- Environment: Dev Conventions. No connectors. Push notification when done.
- No repos selected: step 0 of the prompt finds active repos with
  `list_repos` and attaches each with `add_repo`, so new repos are picked
  up without editing the task. Forks are left out unless listed.
- Always-include list: repos updated whatever their activity, forks
  included (owner, 2026-12-18). The task holds the real list in place of
  `ALWAYS_INCLUDE` below, because it names private repos and this repo is
  public.
- If a run reports "blocked" for `add_repo`, the attach needs approval in
  unattended runs: select the repos in the task instead and drop step 0.

The task stores its own copy of the prompt. Change both together.

## Prompt

```
Monthly propagation of betztek/dev-conventions to my other repos. Unattended:
open PRs, never merge, never push to a default branch, never change
dev-conventions itself.

0. Attach repos. If betztek/dev-conventions isn't checked out, call add_repo
   for it (read access) and clone it. Then call list_repos and keep repos
   owned by betztek that are not archived and not dev-conventions, and
   either pushed in the last 60 days and not a fork, or on the
   always-include list: ALWAYS_INCLUDE (any activity, forks too).
   Count the rest as "inactive". For each
   kept repo, call add_repo with push access and clone it. If add_repo is
   refused or waits for approval, note "blocked: <reason>" and go on.
1. In dev-conventions, record HEAD = the sha of origin/main. Read
   CONVENTIONS.md, template/ and docs/PROPAGATE.md.
2. For each repo attached in step 0, in order:
   a. Unless it's on the always-include list, skip if `gh api
      repos/betztek/<repo> --jq .pushed_at` is more than 60 days ago.
      Note "inactive".
   b. Read the `Conventions:` line in its CLAUDE.md.
      - Names HEAD: skip, note "up to date".
      - Names an older sha BASE: the changes to carry are
        `git -C <dev-conventions> diff BASE..HEAD -- CONVENTIONS.md template/`.
        If none of them bear on this repo, still open the PR, with the
        baseline move as its only change.
      - No sha, or no CLAUDE.md: first alignment. Compare the repo's
        convention files with the current CONVENTIONS.md and template/ in full.
   c. Skip if an open PR changes CLAUDE.md, docs/STATUS.md or .claude/
      (check `gh api repos/betztek/<repo>/pulls/<n>/files` for each open PR).
      Note "skipped: PR #n touches conventions".
   d. On branch claude/conventions-<HEAD short sha>, edit only convention
      files: CLAUDE.md, .claude/rules/, .claude/settings.json, .claude/hooks/,
      the sections (never the items) of docs/STATUS.md, and, in a private
      repo only, README.md's "For the owner" section (add it if missing,
      linking only docs that exist). Never code, tests, CI, task contents
      or the rest of the README.
      - The repo's CLAUDE.md wins where it differs on purpose (a hard rule, a
        quirk, a deleted optional section). If you can't tell whether a
        difference is on purpose, don't edit: ask in the PR body.
      - Fill placeholders from the repo itself (default branch from
        `gh api repos/betztek/<repo> --jq .default_branch`). Never guess.
      - Keep CLAUDE.md under 200 lines.
      - Set the Conventions line to `@ <HEAD short sha>` in the same commit.
      - Some rules need code, tests or CI to hold (such as a type checker in
        `ci-ok`). For each one in the diff that applies to this repo, check
        whether the repo already meets it. If not, don't fix it here: add an
        open item to docs/STATUS.md under "Next" (the one exception to
        "never the items") and list it in the PR body under "Not met yet".
        Moving the baseline doesn't mean the repo complies.
   e. Push and open a PR (not a draft) into the repo's own default branch
      (for a fork too: never a PR to the upstream repo):
      `gh api repos/betztek/<repo>/pulls -f title="Conventions: catch up to
      dev-conventions@<short sha>" -f head=<branch> -f base=<default> -f body=...`
      Body, for a phone: one sentence on what changes; "Needs you": "Approve,
      or name letters to drop. The baseline moves to <short sha> either way,
      so dropped items aren't proposed again", plus any questions; then
      lettered proposals (A, B, C), one line each: what changes and the
      CONVENTIONS.md section or template line it comes from; then "Not met
      yet", one line per rule from step 2d that still needs code or CI, if
      any. Anything longer goes in <details><summary>Claude's notes</summary> … </details>.
3. Finish with one line per repo: PR link, "up to date", "blocked" or
   "skipped" with the reason, plus any "not met yet" rules, then the count of
   inactive repos. Write nothing about these repos into dev-conventions.
```

## When a PR comes in

Review it on GitHub. In a session in that repo, say "approve" or "drop B".
The session removes dropped items, keeps the baseline move, and merges the
usual way.
