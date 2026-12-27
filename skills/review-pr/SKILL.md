---
name: review-pr
description: >
  Use when reviewing a pull request as the reviewer half of a paired, multi-round
  review loop: a PR has been marked ready for review, or its author has answered a
  review and pushed changes. Triggers: "review this PR", "re-review the changes".
  Pairs with request-pr-review (the author half). Requires the `gh` CLI.
---

# review-pr: the reviewer's side

You review a PR that another session wrote. Round 1 is a full review. Later rounds
check only the earlier findings and the new commits, so a one-line fix doesn't
reopen style.

The PR is the record: every finding and verdict goes there.

## How the loop uses GitHub

- **Ready for review starts the loop.** Don't review a draft unless asked.
- **A blocking finding is an inline review thread.** The author replies in it. Only
  you resolve it, once you have confirmed the fix or accepted the rebuttal.
- **An approval covers one commit,** the review's `commit_id`. Any later commit
  needs a new approval, including a merge of the base branch.
- **The verdict is the last line of the review body:** `Verdict: approved` or
  `Verdict: changes requested`. Both sessions share one GitHub account, and GitHub
  doesn't let an account approve its own PR, so post every review as `COMMENT`.

The commands use `gh api`, which works in local and cloud sessions. `gh` fills in
`{owner}` and `{repo}` from the checkout; replace the capitalized names.

## Blocking or nit

- **Blocking:** wrong behavior, a security problem, missing tests for new behavior,
  a false statement in docs, or a broken rule from `AGENTS.md`/`CLAUDE.md`, style
  rules included (quote the rule). Cite `file:line`.
- **Nit:** anything else. List nits in the review body, in round 1 only. They never
  hold up approval.

## Round 1

1. Check out the head and note its SHA. That is the commit you review.

   ```bash
   git fetch origin pull/PR/head && git checkout --detach FETCH_HEAD
   git rev-parse HEAD
   ```

2. Dispatch a fresh `general-purpose` subagent over the PR's diff against its base
   branch. If `.claude/agents/` has reviewer agents that fit the change, dispatch
   those too. Checks:
   - logic, security, performance, and tests that fail without the change;
   - every added line against the `AGENTS.md`/`CLAUDE.md` files from the repo root
     down to the changed file;
   - docs and changelog against what the code does;
   - the claim the PR depends on. Test it the way a user or a downstream package
     would meet it, on real data if the claim is about data.
3. Verify each blocking finding against the code yourself before posting it.
4. Check CI on that commit (see CI), then post the review.

If only the user can settle something, such as a product decision or a check on
data you can't reach, post it as a blocking thread that says what is needed.

## Later rounds

Start when the author says the PR is ready for another look.

1. Check out the new head. Read the author's replies and the new commits in full
   file context, not only the hunks.
2. For each open thread, confirm the fix or weigh the rebuttal, then resolve the
   thread or reply with what is still wrong.
3. Look for bugs the new commits introduce. Post only blocking findings.
4. Check CI and post a review on the new head.

**If the only new commits merge the base branch,** compare the PR's own diff at the
approved commit and at the new head:

```bash
git fetch origin BASE
for c in APPROVED_SHA NEW_SHA; do
  git diff "$(git merge-base origin/BASE $c)" $c | git patch-id --verbatim
done
```

If the first hash on each line matches, approve the new head once CI is green. If
not, review what changed.

## CI

```bash
gh api "repos/{owner}/{repo}/commits/SHA/check-runs?per_page=100" \
  --jq '.check_runs[] | [.name, .status, .conclusion] | @tsv'
```

No output means no checks have started. If the repo has no CI, say so in place of a
result.

You can review while CI runs, but approve only when it is green on the commit you
are approving. If a check fails because of the PR, it is a blocking finding. If it
fails for another reason, say why in the review and name the issue that tracks it.

## Posting a review

Write the review to a file and post it. Leave `comments` empty when nothing blocks.

```json
{
  "commit_id": "SHA",
  "event": "COMMENT",
  "body": "What you checked and what you found.\n\nNits:\n- `path:line`: ...\n\nVerdict: changes requested",
  "comments": [
    {"path": "src/file.jl", "line": 42, "side": "RIGHT", "body": "What breaks, and when."}
  ]
}
```

```bash
gh api repos/{owner}/{repo}/pulls/PR/reviews --input review.json
```

GitHub accepts an inline comment only on a line in the diff. For a problem
elsewhere, comment on the changed line that causes it and cite the real location.

List threads and resolve one. In a Claude cloud session:

```bash
gh api repos/{owner}/{repo}/pulls/PR/ccr/review_threads
gh api -X POST repos/{owner}/{repo}/pulls/PR/ccr/comments/COMMENT_ID/resolve
```

In a local session:

```bash
gh api graphql -F owner='{owner}' -F repo='{repo}' -F pr=PR -f query='
  query($owner:String!,$repo:String!,$pr:Int!){repository(owner:$owner,name:$repo){
    pullRequest(number:$pr){reviewThreads(first:100){nodes{
      id isResolved path comments(first:1){nodes{databaseId body}}}}}}}'
gh api graphql -f id=THREAD_ID -f query='
  mutation($id:ID!){resolveReviewThread(input:{threadId:$id}){thread{isResolved}}}'
```

## Waiting for the author

Tell the author's session that the review is up if you can message it. Leave PR
notifications to the author: in a Claude cloud session a PR's events go to one
session only, so subscribing takes them away from the author. Wait for the author's
message, and check the PR for new comments and commits every so often in case none
comes. Stop when the PR is merged or closed.

## When you can't agree

If the author has rebutted a finding twice and you still think it blocks, or you
have requested changes five times, stop. Leave the thread open and ask the user to
decide, giving both positions.

## `--once`

Do one round, post the review and stop.
