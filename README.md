# dev-conventions

How I set up and run agent dev repos (Claude Code, mostly cloud sessions, mostly from a phone).

| Path | What |
|---|---|
| [`CONVENTIONS.md`](CONVENTIONS.md) | The conventions and why |
| [`template/`](template/) | Copy into a new repo: `CLAUDE.md`, `README.md`, `docs/STATUS.md` |
| [`skills/`](skills/) | Source of truth for my Claude skills (`wrap-session`). Deployed as account-level skills on claude.ai |
| [`docs/STATUS.md`](docs/STATUS.md) | Open items for this repo |
| [`docs/SOURCES.md`](docs/SOURCES.md) | Guidance to re-check monthly, with baselines. Add a row to watch a new source |
| [`docs/PROPAGATE.md`](docs/PROPAGATE.md) | Monthly task that carries convention changes out to each repo as a PR |

## New repo

Ask Claude: "set up this repo from dev-conventions". It copies `template/`,
fills in the placeholders from the codebase (including the
dev-conventions commit it copied from), and opens a PR.
