# Status

Updated: 2026-12-29

## Now

`CONVENTIONS.md`, `template/` and `skills/wrap-session/` are on `main`
(PRs #1–#6). The account-level `wrap-session` skill must match
`skills/wrap-session/SKILL.md`; after changing one, propose the same edit
for the other. Out of sync since 2026-12-18: new step 4 (owner doc map) awaits the Owner item below. Template applied to two existing repos 2026-12-13.

## Next session

1. Hooks for the never-ever rules (below): the first item that enforces
   instead of describes.

## Next

- [ ] Hooks for the never-ever rules, in the template (working example to adapt: monarch-config `.claude/hooks/monarch_guard.py` + `tests/test_monarch_guard.py`, a tested `PreToolUse` hook that fails closed): deny rules (`permissions.deny`) first where a command pattern can express the rule (force push); a hook only where it can't: `git push` to the default branch by any refspec, other destructive git; refuse a merge unless `ci-ok` is green on the head, once the repo has CI. Each with an allowed and a refused test case. Every refusal message names the allowed alternative (e.g. "open a PR instead"), so the agent corrects course instead of retrying.
- [ ] Add a `CLAUDE.md` for this repo once the conventions settle.
- [ ] Try the template on the next new repo; fix what doesn't fit.
- [ ] Repos whose `CLAUDE.md` merges locally (merge, then push the default branch) bypass branch auto-delete: switch them to merging through the PR when each is next active. Three done 2026-12-13 (monarch-config: PR #1 there).
- [ ] First propagation run, 2027-01-09 (`docs/PROPAGATE.md`; task created 2026-12-18): repos without a `@ <sha>` on their `Conventions:` line get a full alignment PR (200-line budget, no architecture tours, reference material into `.claude/rules/`). Check the PRs fit, then tune the prompt. Replaces aligning each repo when next active.

## Later / maybe

- Package `skills/` as a Claude Code plugin marketplace. Only worth it if
  account-level skills stop being enough. The repo is public now, so cloud
  sessions can clone it without credentials.
- A `repo-bootstrap` skill that applies `template/` to an existing repo.

## Owner

- [ ] Sync the account-level `wrap-session` skill with `skills/wrap-session/SKILL.md` (new step 4, owner doc map; steps renumbered). Paste an edit prompt into a claude.ai chat.
- [ ] The "Monthly conventions propagation" task stores its own prompt copy: say yes to adding the "Not met yet" check from `docs/PROPAGATE.md` (steps 2d, 2e, 3) before the 2027-01-09 run; Claude does it from a session. (Step 2d's README change is already in it, checked 2026-12-29.)
- [ ] Turn on "Automatically delete head branches" in the two repos that have it off (Settings → General → Pull Requests). Session-start checks in those repos will flag which.
- [ ] Turn off "Allow squash merging" and "Allow rebase merging" in each repo, this one included (Settings → General → Pull Requests). Session start in the template checks it. Done 2026-12-21 in this repo, edgetx-lint and one private repo (checked via the API). Other repos: not checked yet; each one's session-start check reports it.

## Dead ends

- Force-pushing a PR branch to clean commit messages: blocked by the session's safety check. Leave the messages; the merge commit's summary carries the intent. (Squash-merging was the old workaround; it breaks the merge-commit rule and makes branches look stranded.)
- `gh pr create` / other GraphQL `gh` commands: refused in cloud sessions. Use `gh api repos/<owner>/<repo>/pulls` (REST).
- Changing repo settings with `gh api -X PATCH repos/...`: refused by the session proxy. Settings are Owner items.
- Editing the account-level skill from a cloud session: the synced copy on the VM is read back on the next start. Owner pastes an edit prompt into a claude.ai chat instead.

## Done (recent)

- 2026-12-29 §13 names Pyright (strict in new repos, basic in existing ones); propagation flags rules a repo doesn't meet yet.
- 2026-12-20 Rule for repos whose reference is another program: changed goldens need an explanation from the reference's source (§6, template).
- 2026-12-20 agentic-sdlc archived (Chris: current models don't need that harness). Dropped from SOURCES, §11 rewritten, Chris attributions replaced with Anthropic best practices; hooks plan no longer adapts its `git-denylist.sh`; added "delete hooks that guard preferences" to §5.
- 2026-12-18 Private repos: README "For the owner" section links docs to read or review; pending reviews stay in STATUS (owner, 2026-12-18). Template README, `wrap-session` step 4, propagation scope.
- 2026-12-18 Simon Willison review (owner approved all): rules as context plus judgment, checks at session start, use-it evidence, phone-first PR bodies with folded notes, HTML explainers for complex PRs, different-model reviewer, his blog added to SOURCES.
- 2026-12-18 Monthly propagation task designed (`docs/PROPAGATE.md`); template's `Conventions:` line carries a baseline sha.
- 2026-12-13 Account `wrap-session` skill synced with `main` (PR #6 changes).
- 2026-12-13 Found applying the template to two existing repos: default branch hardcoded as `main`; squash-merged branches flagged as stranded; no slot for protected baseline branches or related repos; STATUS files growing a section per session; squash merging still allowed; `.claude/rules/` described as on-demand, but unscoped files load at every start. Fixed in template, `CONVENTIONS.md` and `wrap-session`.
- 2026-12-09 Owner review: A, C, D approved; B amended (CI gate only once a repo has `ci-ok`). Repo made public. Private repo names removed.
- 2026-12-09 Account `wrap-session` skill synced (step 1 prefers `docs/STATUS.md`).
- 2026-12-09 Branch hygiene rules (PR #2).
- 2026-12-09 `wrap-session` audit switched to `gh api` REST (PR #3); tested on a second wrap-up, account skill synced.
- 2026-12-09 `wrap-session` skips the notes update when nothing material changed (found on the second test run).
- 2026-12-09 Draft PR after the first pushed commit; ready = needs owner (owner decision). Tested: this change's own PR was opened as a draft, marked ready via the REST endpoint, then merged.
