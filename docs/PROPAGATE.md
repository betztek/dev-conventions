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

## Setup (owner, once)

1. claude.ai/code/routines → **New**.
2. **Prompt**: the block under [Prompt](#prompt), verbatim.
3. **Repositories**: `betztek/dev-conventions` plus every repo to keep in
   line. A task clones only the repos picked here, so add new repos to it
   when you create them. Inactive ones cost nothing: the run skips them.
4. **Trigger**: schedule, custom cron `41 20 9 * *` (UTC: the 9th, midday US time).
5. **Connectors**: remove all. The task uses only GitHub.
6. **Environment**: any whose network reaches GitHub (the default does).
7. **Run now** once to check it. Later runs do nothing if no repo has
   fallen behind `main`.

## Prompt

```
Monthly propagation of betztek/dev-conventions to my other repos. Unattended:
open PRs, never merge, never push to a default branch, never change
dev-conventions itself.

1. In dev-conventions, record HEAD = the sha of origin/main. Read
   CONVENTIONS.md, template/ and docs/PROPAGATE.md.
2. For each other repo in this session, in order:
   a. Skip if archived, or if `gh api repos/betztek/<repo> --jq .pushed_at`
      is more than 60 days ago. Note "inactive".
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
      and the sections (never the items) of docs/STATUS.md. Never code, tests,
      CI or task contents.
      - The repo's CLAUDE.md wins where it differs on purpose (a hard rule, a
        quirk, a deleted optional section). If you can't tell whether a
        difference is on purpose, don't edit: ask in the PR body.
      - Fill placeholders from the repo itself (default branch from
        `gh api repos/betztek/<repo> --jq .default_branch`). Never guess.
      - Keep CLAUDE.md under 200 lines.
      - Set the Conventions line to `@ <HEAD short sha>` in the same commit.
   e. Push and open a PR (not a draft) into the default branch:
      `gh api repos/betztek/<repo>/pulls -f title="Conventions: catch up to
      dev-conventions@<short sha>" -f head=<branch> -f base=<default> -f body=...`
      Body, for a phone: one sentence on what changes; "Needs you": "Approve,
      or name letters to drop. The baseline moves to <short sha> either way,
      so dropped items aren't proposed again", plus any questions; then
      lettered proposals (A, B, C), one line each: what changes and the
      CONVENTIONS.md section or template line it comes from. Anything longer
      goes in <details><summary>Claude's notes</summary> … </details>.
3. Finish with one line per repo: PR link, "up to date", "inactive", or
   "skipped" with the reason. Write nothing about these repos into
   dev-conventions.
```

## When a PR comes in

Review it on GitHub. In a session in that repo, say "approve" or "drop B".
The session removes dropped items, keeps the baseline move, and merges the
usual way.
