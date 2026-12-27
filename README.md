# review-skills

A paired, multi-round **pull-request review loop** for Claude Code, packaged as
two skills:

- **`review-pr`**: the *reviewer*. Reviews the PR in full once, then checks only
  the fixes and new commits.
- **`request-pr-review`**: the *author*. Opens the PR, verifies each finding,
  fixes it or pushes back, and merges if the project allows it.

The skills run in **separate Claude Code sessions**, and the pull request is the
record of the review:

- Marking the PR ready for review starts the loop.
- Each blocking finding is an inline review thread that only the reviewer resolves.
- An approval covers one commit. A later commit needs a new approval.
- The author shows evidence that the change works, such as output, plots or
  screenshots, and the reviewer reruns it.
- Both sides check CI.

## Recommended GitHub settings

In a ruleset for the default branch, turn on **Require status checks to pass** and
**Require conversation resolution before merging**. GitHub then refuses to merge
while CI is red or a blocking finding is open.

## Install

**Prerequisite:** both skills drive an authenticated [GitHub CLI](https://cli.github.com/). Install it and run `gh auth login` before using them.

### With `npx skills`

```bash
# Install both skills
npx skills add jowch/review-skills

# Or pick one
npx skills add jowch/review-skills --skill review-pr
```

### As a Claude Code plugin marketplace

```text
/plugin marketplace add jowch/review-skills
/plugin install review-skills@review-skills
```

## Usage

In the session that owns the branch:

> "Open a PR and get it reviewed" — triggers `request-pr-review`.

In a second session you start:

> "Review PR #123" — triggers `review-pr`.

Each skill also supports a `--once` mode for a single round. See [`review-pr`](./skills/review-pr/SKILL.md) and
[`request-pr-review`](./skills/request-pr-review/SKILL.md) for the full protocol.

## License

MIT — see [`LICENSE`](./LICENSE).

### Third-party content

`skills/request-pr-review/reference/feedback-triage.md` is a verbatim copy of
the `receiving-code-review` skill from the
[superpowers](https://github.com/obra/superpowers) project, used under the MIT
License, Copyright (c) 2025 Jesse Vincent. It is bundled so that
`request-pr-review` is self-contained.
