# Status

Updated: 2026-12-13

## Now

`CONVENTIONS.md`, `template/` and `skills/wrap-session/` are on `main`
(PRs #1–#4). The account-level `wrap-session` skill must match
`skills/wrap-session/SKILL.md`; after changing one, propose the same edit
for the other. Tested twice on this repo's wrap-ups (2026-12-09).

## Next session

1. Hooks for the never-ever rules (below): the first item that enforces
   instead of describes.

## Next

- [ ] Hooks for the never-ever rules, in the template (working example to adapt: monarch-config `.claude/hooks/monarch_guard.py` + `tests/test_monarch_guard.py`, a tested `PreToolUse` hook that fails closed): refuse `git push` to `main` and destructive git (adapt agentic-sdlc's `git-denylist.sh`, MIT); refuse a merge unless `ci-ok` is green on the head, once the repo has CI. Each with an allowed and a refused test case.
- [ ] Add a `CLAUDE.md` for this repo once the conventions settle.
- [ ] Try the template on the next new repo; fix what doesn't fit.
- [ ] Repos whose `CLAUDE.md` merges locally (merge, then push the default branch) bypass branch auto-delete: switch them to merging through the PR when each is next active. Three done 2026-12-13 (monarch-config: PR #1 there).
- [ ] Bring older repos' `CLAUDE.md` files in line when each is next active: 200-line budget, no architecture tours, reference material into `.claude/rules/`. Two done 2026-12-13.

## Later / maybe

- Package `skills/` as a Claude Code plugin marketplace. Only worth it if
  account-level skills stop being enough. The repo is public now, so cloud
  sessions can clone it without credentials.
- A `repo-bootstrap` skill that applies `template/` to an existing repo.

## Owner

- [ ] Turn on "Automatically delete head branches" in the two repos that have it off (Settings → General → Pull Requests). Session-start checks in those repos will flag which.
- [ ] Sync the account-level `wrap-session` skill with `skills/wrap-session/SKILL.md` after this PR merges (squash-merge check in step 6, no dated sections in step 3): on claude.ai, replace the skill where you uploaded it before with the file from `main`.

## Dead ends

- Force-pushing a PR branch to clean commit messages: blocked by the session's safety check. Leave the messages; the merge commit's summary carries the intent. (Squash-merging was the old workaround; it breaks the merge-commit rule and makes branches look stranded.)
- `gh pr create` / other GraphQL `gh` commands: refused in cloud sessions. Use `gh api repos/<owner>/<repo>/pulls` (REST).

## Done (recent)

- 2026-12-13 Found applying the template to two existing repos: default branch hardcoded as `main`; squash-merged branches flagged as stranded; no slot for protected baseline branches or related repos; STATUS files growing a section per session; squash merging still allowed; `.claude/rules/` described as on-demand, but unscoped files load at every start. Fixed in template, `CONVENTIONS.md` and `wrap-session`.

- 2026-12-09 Owner review: A, C, D approved; B amended (CI gate only once a repo has `ci-ok`). Repo made public. Private repo names removed.
- 2026-12-09 Account `wrap-session` skill synced (step 1 prefers `docs/STATUS.md`).
- 2026-12-09 Branch hygiene rules (PR #2).
- 2026-12-09 `wrap-session` audit switched to `gh api` REST (PR #3); tested on a second wrap-up, account skill synced.
- 2026-12-09 `wrap-session` skips the notes update when nothing material changed (found on the second test run).
- 2026-12-09 Draft PR after the first pushed commit; ready = needs owner (owner decision). Tested: this change's own PR was opened as a draft, marked ready via the REST endpoint, then merged.
