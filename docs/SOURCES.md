# Sources to watch

Guidance these conventions are built on. A scheduled task reads this file
on the 2nd of each month, checks each source against `CONVENTIONS.md`,
`template/` and `skills/`, and opens a PR with lettered proposals if
something relevant changed. To watch a new source, add a row.

The question each month is "does current guidance conflict with or
improve on what we do?", not "what changed on the page". Pages without
versions are read whole and compared with the conventions. Sources with
versions are read from the baseline onward.

Never copy text from these sources into this repo (public). Cite by URL and
section.

## Anthropic: Claude Code docs

Index of every page: `https://code.claude.com/docs/llms.txt`. Add `.md` to a
page URL to get plain text. Check the index for new pages that bear on
the workflow (cloud sessions, phone, CLAUDE.md, skills, hooks, PRs).

| Page | Bears on |
|---|---|
| [Best practices](https://code.claude.com/docs/en/best-practices) | Whole document |
| [Memory (CLAUDE.md, rules)](https://code.claude.com/docs/en/memory) | §2 layout, 200-line budget, `paths:` |
| [Extend Claude Code](https://code.claude.com/docs/en/features-overview) | §5 where rules live |
| [.claude directory](https://code.claude.com/docs/en/claude-directory) | §2 layout |
| [Skills](https://code.claude.com/docs/en/skills) | §11, `skills/` |
| [Hooks guide](https://code.claude.com/docs/en/hooks-guide), [reference](https://code.claude.com/docs/en/hooks) | §5 enforcement, planned hooks |
| [Permissions](https://code.claude.com/docs/en/permissions), [settings](https://code.claude.com/docs/en/settings) | §5 deny rules |
| [Claude Code in the cloud](https://code.claude.com/docs/en/claude-code-on-the-web) | §1, §4 cloud limits, §9 environment |
| [Mobile](https://code.claude.com/docs/en/mobile) | §1 mobile first |
| [Scheduled tasks](https://code.claude.com/docs/en/routines) | This review |

## Anthropic: prompting guidance

| Source | Bears on |
|---|---|
| [Prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices) (index: `https://platform.claude.com/docs/llms.txt`) | §2 plain wording, how `CLAUDE.md` and skills are written |

## Simon Willison

Blog at simonwillison.net. Read the guide whole; read posts since the
baseline. Most posts are about his own projects (Datasette, LLM): keep only
ones about working with coding agents.

| Source | Baseline (reviewed) | Bears on |
|---|---|---|
| [Agentic Engineering Patterns](https://simonwillison.net/guides/agentic-engineering-patterns/) (guide) | 2026-12-18 | §3, §5, §6: testing, review, PRs, git |
| Tag feeds: [ai-assisted-programming](https://simonwillison.net/tags/ai-assisted-programming.atom), [coding-agents](https://simonwillison.net/tags/coding-agents.atom), [claude-code](https://simonwillison.net/tags/claude-code.atom) | Posts through 2026-12-18 | Whole document |

## Versioned sources

| Source | Baseline (reviewed) | Read |
|---|---|---|
| Claude Code changelog: [raw](https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md), [docs](https://code.claude.com/docs/en/changelog) | 2.1.352 (2026-12-18) | Entries after the baseline that touch cloud sessions, mobile, CLAUDE.md/rules, skills, hooks, permissions, git/PR flow, scheduled tasks |
| Chris Dowin, [agentic-sdlc](https://github.com/cdowin/agentic-sdlc) (MIT) | `v5.4.0` (`7885eff`, 2026-11-16) | `git log` and diff from the baseline to `main`: new or changed skills, hooks, rules. Ignore its issue-queue and parallel-builder machinery (§11) |

When a review PR merges, its baselines become the new ones.

## Not watched

- My own repos' `CLAUDE.md` files: one-time input (2026-12-09). Changes
  there flow back through wrap-session proposals, not this review. The
  other direction, conventions out to the repos, is
  [`PROPAGATE.md`](PROPAGATE.md), on the 9th.
