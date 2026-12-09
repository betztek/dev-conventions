# Status

Updated: 2026-12-09

## Now

First draft: `CONVENTIONS.md`, `template/`, `skills/wrap-session/`, from the
CLAUDE.md files of rc-config, edgetx-lint, cnc-macro-test,
mill-squaring-macros, monarch-config and machinistcalc.

## Next

- [ ] Owner review of the draft PR.
- [ ] Decide repo visibility (public lets any session read it without attaching it; nothing here is private).
- [ ] Sync the `wrap-session` change (step 1 now prefers `docs/STATUS.md`) to the account-level skill.
- [ ] Add a `CLAUDE.md` for this repo once the conventions settle.
- [ ] Try the template on the next new repo; fix what doesn't fit.
- [ ] machinistcalc's `CLAUDE.md` predates these conventions (fixed commit footer, plans/ dir, custom agents). Bring it in line when that repo is next active.

- [ ] Hooks for the never-ever rules, in the template: refuse `git push` to `main` and destructive git (adapt agentic-sdlc's `git-denylist.sh`, MIT); refuse `gh pr merge` unless `ci-ok` is green on the head. Each with an allowed and a refused test case.
- [ ] Trim the long `CLAUDE.md` files against the 200-line, no-architecture-tour rule: machinistcalc (217), mill-squaring-macros (139, mostly reference that fits `.claude/rules/`).

## Later / maybe

- Package `skills/` as a Claude Code plugin marketplace. Only worth it if
  account-level skills stop being enough; private-repo marketplaces need git
  credentials in the session, which cloud sessions may not have.
- A `repo-bootstrap` skill that applies `template/` to an existing repo.

## Owner

- [ ] Answer the questions in the PR description.
