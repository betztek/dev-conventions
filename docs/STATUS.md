# Status

Updated: 2026-12-09

## Now

First draft: `CONVENTIONS.md`, `template/`, `skills/wrap-session/`, from the
`CLAUDE.md` files of my existing repos.

## Next

- [x] Owner review of the draft PR: A, C, D approved; B amended so the CI gate applies only to repos with CI (owner, 2026-12-09).
- [x] Repo made public (owner, 2026-12-09).
- [ ] Sync the `wrap-session` change (step 1 now prefers `docs/STATUS.md`) to the account-level skill (proposed 2026-12-09; owner saves it).
- [ ] Add a `CLAUDE.md` for this repo once the conventions settle.
- [ ] Try the template on the next new repo; fix what doesn't fit.

- [ ] Repos whose `CLAUDE.md` merges locally (merge, then push the default branch) bypass branch auto-delete: switch them to merging through the PR when each is next active.
- [ ] Hooks for the never-ever rules, in the template: refuse `git push` to `main` and destructive git (adapt agentic-sdlc's `git-denylist.sh`, MIT); refuse `gh pr merge` unless `ci-ok` is green on the head. Each with an allowed and a refused test case.
- [ ] Bring older repos' `CLAUDE.md` files in line when each is next active: 200-line budget, no architecture tours, reference material into `.claude/rules/`.

## Later / maybe

- Package `skills/` as a Claude Code plugin marketplace. Only worth it if
  account-level skills stop being enough. The repo is public now, so cloud
  sessions can clone it without credentials.
- A `repo-bootstrap` skill that applies `template/` to an existing repo.

## Owner

- [ ] Save the updated `wrap-session` skill from the card in chat.
