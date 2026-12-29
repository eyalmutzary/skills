---
name: how-to-babysit-pr
description: Use when asked to babysit, land, or merge one or more open pull requests.
user-invocable: true
---

# How to Babysit a PR

The job is done when the PR is merged and the user did not have to watch it. Confirm it on GitHub, because a queued merge can still fail.

A bad merge costs more than a late one. Get to green by making the code right. Weakening a test, skipping a check, or merging with admin rights only hides the problem.

## Red CI

First find out whose failure it is, because each kind needs a different answer:

- **This PR broke it.** Fix the cause.
- **The base branch is red too.** Leave it out of this PR, and tell the user, because it probably blocks everyone.
- **It is flaky, or the infrastructure failed.** Rerun it once. If it fails again, treat it as real.

Push a fix as soon as you believe in it, then verify it locally while CI runs, because CI is the slow part. Merge only when both pass.

If the same check still fails after three different fixes, stop and tell the user what you tried and what you now think is wrong.

## Reviews

Handle comments with `/how-to-fix-pr-comments`. If you are babysitting several PRs, give each PR's comments to a subagent, so one long discussion does not crowd out the rest. Pass its questions on to the user.

Review bots can find something new after every push. After two rounds, push only for real problems, and answer the small ones without a code change.

An approval covers the code that person saw. If you change behavior after it, ask them to look again before you merge.

## Conflicts

Keep the intent of both sides; if they contradict each other, ask the user. Update the branch only for a conflict or when the repo requires it, because every update restarts CI.

## Waiting

Read the PR's full current state first: the watcher does not report comments that were there before it started. Then run `<skill dir>/scripts/pr-watch <pr>` as a background command instead of polling. It exits when something needs you; handle it and start it again. If your environment has its own PR watcher, such as `watch_pull_request` in T3 Code, use that instead.

When only a person can move the PR forward, tell the user once who and what it is waiting for, and keep watching.

## Several PRs

Merge in the order you agreed with the user, because later PRs may depend on earlier ones. While one waits for CI, get the next one ready. If one is stuck, ask before you change the order.

## Merge

Use the repo's normal merge method.

- Stacked PRs: `gh stack merge <top pr> --yes --squash` merges the stack up to that PR in one step.
- A stacked PR can show a false conflict. An empty commit or a new base does not clear it; rebase and push.

## Report

Tell the user what merged, what you changed to get there, and anything still open.
