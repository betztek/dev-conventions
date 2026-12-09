# Status

Updated: 2026-12-09

## Now

`CONVENTIONS.md`, `template/` and `skills/wrap-session/` are on `main`
(PR #1 squash-merged, PR #2 branch hygiene merged). The account-level
`wrap-session` skill matches `skills/wrap-session/SKILL.md` (checked
2026-12-09). First real use of `wrap-session` was this repo's wrap-up.

## Next session

1. Hooks for the never-ever rules (below): the first item that enforces
   instead of describes.
2. Decide whether "open a draft PR when work starts" becomes a convention
   (suggested 2026-12-09, from agentic-sdlc; owner hasn't decided). It keeps
   in-progress branches visible and out of the stranded-work check.

## Next

- [ ] Hooks for the never-ever rules, in the template: refuse `git push` to `main` and destructive git (adapt agentic-sdlc's `git-denylist.sh`, MIT); refuse a merge unless `ci-ok` is green on the head, once the repo has CI. Each with an allowed and a refused test case.
- [ ] Add a `CLAUDE.md` for this repo once the conventions settle.
- [ ] Try the template on the next new repo; fix what doesn't fit.
- [ ] Repos whose `CLAUDE.md` merges locally (merge, then push the default branch) bypass branch auto-delete: switch them to merging through the PR when each is next active.
- [ ] Bring older repos' `CLAUDE.md` files in line when each is next active: 200-line budget, no architecture tours, reference material into `.claude/rules/`.

## Later / maybe

- Package `skills/` as a Claude Code plugin marketplace. Only worth it if
  account-level skills stop being enough. The repo is public now, so cloud
  sessions can clone it without credentials.
- A `repo-bootstrap` skill that applies `template/` to an existing repo.

## Owner

- [ ] Turn on "Automatically delete head branches" in the two repos that have it off (Settings → General → Pull Requests). Session-start checks in those repos will flag which.

## Dead ends

- Force-pushing a PR branch to clean commit messages: blocked by the session's safety check. Squash-merge through the PR instead.
- `gh pr create` / other GraphQL `gh` commands: refused in cloud sessions. Use `gh api repos/<owner>/<repo>/pulls` (REST).

## Done (recent)

- 2026-12-09 Owner review: A, C, D approved; B amended (CI gate only once a repo has `ci-ok`). Repo made public. Private repo names removed.
- 2026-12-09 Account `wrap-session` skill synced (step 1 prefers `docs/STATUS.md`).
- 2026-12-09 Branch hygiene rules (PR #2).
