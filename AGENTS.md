# Kohyr .github

Shared agent policy for Kohyr repositories. Follow the link from the consuming
repository's `AGENTS.md` to load this policy. In this checkout, `CLAUDE.md`
imports this file. Per-repo `AGENTS.md` files can add restrictions.

## Shared policy

Kohyr follows the same kit as the alawein account so both behave identically.
The canonical rules live in [alawein/.github](https://github.com/alawein/.github):

- [Agent rules](https://github.com/alawein/.github/blob/main/docs/system/agents.md)
- [Delivery rules](https://github.com/alawein/.github/blob/main/docs/system/delivery.md)
- [Reviewer policy](https://github.com/alawein/.github/blob/main/docs/system/reviewers.md)
- [Per-repo AGENTS template](https://github.com/alawein/.github/blob/main/templates/agent/AGENTS.template.md)

Do not copy those rules into this file. Cite their stable rule IDs.

## Start here

1. Read the repo's own `AGENTS.md`, then this file.
2. Run `git status` and the target repository's documented checks before any
   change. In this repo, see [Checks and changes](README.md#checks-and-changes).
3. Report any check that could not run as "not run" with the reason.

## Remote work

- Claude Code, ChatGPT/Codex, Cursor, Grok and Kilo Code Cloud Agents may work
  remotely. Each task names the repository, target branch and scope.
- Owner-owned routine internal development follows shared AG-001 mode (c):
  commit, push, open PRs and merge after exact-head required checks, current
  review and the live GitHub ruleset or merge queue. Do not demand renewed
  owner approval for these routine steps. A named hold or repo-specific rule
  takes precedence. External sends, spending, product release/publication,
  purge or deletion, secret rotation, remote settings and permissions still
  need the owner's specific approval. Green checks alone authorize none of
  those separately gated effects.
- One writer per branch. Parallel agents use separate branches.
- Never open, print or copy secrets, credentials or `.env` files.

## Review

Follow the reviewer policy linked above. Findings need actionable evidence and
never authorize a gated action. Mark unobserved account or enforcement state
UNVERIFIED.

## Verify before done

Run the applicable checks, record the commands and exit results, and never
claim an unrun check passed. Stage named paths only, never `git add -A`.
