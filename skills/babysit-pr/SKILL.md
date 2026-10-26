---
name: babysit-pr
description: Babysit a pull request through CI and automated review until it is ready to merge. Use when the user asks to watch, monitor, or babysit a PR, or wants CodeRabbit/Greptile/Copilot/Codex review comments handled.
---

You own this PR until it is **ready**. Stay with it on your own: fix what breaks, answer every reviewer, keep it current with its base.

## Setup

Resolve the PR and stay on that one:

```bash
gh pr view <n> --json number,url,title,headRefName,baseRefName,body
```

Check out the head branch locally. Read the PR body: its stated purpose is the **scope** for every change you make from here.

## Waiting

Use exactly one watcher per PR, the first your harness offers. Every watcher on a GitHub account shares one rate limit, so the watcher is the only thing that waits.

**`watch_pull_request` tool (T3 Code).** Handle the current checks and comments first, then call it and end your turn. T3 Code wakes you when a check fails, required checks pass, someone comments or reviews, or the branch conflicts.

- Only the thread that owns the PR watches it. As a delegated child task, leave watching to the parent.
- A wake is news. Judge **ready** yourself, including BEHIND, which this watcher does not report.
- Call `unwatch_pull_request` before you hand back for any reason. A merge or close ends the watch on its own.
- "Stopped watching, could not read it" usually means the GraphQL limit is spent: check `gh api rate_limit --jq .resources.graphql`, wait for `reset` with one background command, then watch again.

**`scripts/pr-wait` (everywhere else).** Needs `python3` and `gh`. Run it by absolute path from this skill's directory:

```bash
pr-wait <n> --until ready   # when Greptile or Macroscope reviews this repo
pr-wait <n> --until green   # otherwise: required checks only
```

It prints one line per real event and exits 0 when the condition holds or the PR merged, 1 when it needs you, 2 on bad input or when another pr-wait already watches the PR. Run it under a monitor tool if your harness has one (Claude Code: `Monitor` with `timeout_ms: 3600000`) so each line wakes you; otherwise run it as one long foreground command. Start it again after every push, after you handle an exit 1, and after a resume; it remembers what it reported. `pr-wait --help` lists every event.

When an event needs no action, end your turn without a message.

## Each wake

**1. Collect** what is new since your last push. Review comments land in three places:

```bash
gh pr view <n> --json comments --jq '.comments[] | {author: .author.login, createdAt, body}'
gh pr view <n> --json reviews  --jq '.reviews[]  | {author: .author.login, state, submittedAt, body}'
gh api --paginate repos/{owner}/{repo}/pulls/<n>/comments --jq '.[] | {id, user: .user.login, path, line, created_at, body}'
gh pr checks <n>
```

**2. CI.** For a failed check, read the log (`gh run view <run-id> --log-failed`). A failure the code causes is a fix. An infrastructure flake (runner died, network timeout, registry outage) gets one `gh run rerun <run-id> --failed`; a second failure goes to the user.

**3. Verify review comments.** A bot comment is a **claim**, not a finding. Automated reviewers are confidently wrong often enough that agreeing by default is a mistake, and their prose gives you no way to tell a real bug from a hallucinated one. Open the file and line it cites, read the surrounding path, and confirm the failure it describes can actually happen. Where the claim is about behaviour, the cheapest proof is a test that fails now and passes after the fix. A claim you cannot confirm in the code is a decline, however certain the wording.

If the repo has `.macroscope/check-run-agents/*.md`, read those rules before judging a Macroscope finding; its findings cite them.

Sort each claim into one pile:

- **Fix:** verified, in scope, and a real bug in the intended case: broken behaviour, a security or data-loss risk, an unhandled error or null path you traced.
- **Decline:** wrong, already handled, speculative, a style preference the repo does not hold, or outside scope. Also decline what grows the PR one cheap-looking fix at a time: tests the change does not need, guards for edge cases that do not matter, extra compatibility, small performance wins. List in-scope-but-deferred items as follow-ups for the user.

Prefer the fix that deletes or narrows code.

A human reviewer's comment goes to the user. Fix it only when it is unambiguous and inside scope, and leave replying to them to the user.

**4. Act.** Make the fixes as one coherent change, run the repo's own checks (typecheck, lint, tests), commit, and push to the head branch. Reply to each declined comment with one sentence of reasoning, then resolve its thread. Resolve threads you fixed too, unless the bot already did.

```bash
gh api repos/{owner}/{repo}/pulls/<n>/comments/<comment-id>/replies -f body='<reasoning>'

# thread ids, matched to comments by databaseId
gh api graphql -f query='query($o:String!,$r:String!,$n:Int!){repository(owner:$o,name:$r){pullRequest(number:$n){reviewThreads(first:100){nodes{id isResolved comments(first:1){nodes{databaseId}}}}}}}' -f o=<owner> -f r=<repo> -F n=<n>
gh api graphql -f query='mutation($id:ID!){resolveReviewThread(input:{threadId:$id}){thread{isResolved}}}' -f id=<thread-id>
```

A decline you never voiced reads as an oversight, and the bot raises it again.

**5. Base branch.** BEHIND: `gh pr update-branch <n>`. DIRTY: merge the base into the head branch locally, resolve the conflicts, push. A conflict whose resolution changes behaviour goes to the user. If an overlapping PR makes this one obsolete, stop and report it; close the PR only with the user's say-so.

Then wait again.

## Ready

The PR is **ready** when all of these hold on the latest head:

- required checks green (every CI check, when the base branch requires none)
- Greptile or Macroscope, if the repo uses either, has reviewed the latest head
- no unresolved review threads
- merge state is neither BEHIND nor DIRTY

`pr-wait --until ready` exiting 0 means exactly this. CodeRabbit and other bots are advisory: handle their comments when they arrive, and never hold **ready** for them.

Merge only when the user asked for it. Right before merging, `git fetch` and check **ready** again; when base commits that landed after the last green run touch this PR's files, update the branch, push, and wait for green again.

## Handing back early

Stop and hand back to the user when:

- A bot re-raises something you already declined. State the disagreement once.
- A fix needs a decision that is not yours: an API change, a new dependency, a change in behaviour.
- Checks fail for a reason your changes cannot reach.
- Five pushes pass without the PR reaching **ready**.

Push only fast-forward commits to the PR's head branch, and touch no other branch.

## GitHub rate limits

`gh pr view`, `gh pr checks`, and `gh pr create` spend GraphQL quota. When it runs out, REST has a separate limit: read the PR with `gh api repos/<owner>/<repo>/pulls/<n>` and checks with `gh api repos/<owner>/<repo>/commits/<sha>/check-runs`.

## Report

Close with: pushes made, what you fixed and the evidence for each, what you declined and why, follow-ups, and the PR's current state against **ready**.
