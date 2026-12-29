---
name: how-to-babysit-pr
description: Use when asked to babysit, land, or merge one or more open pull requests.
user-invocable: true
---

# How to Babysit a PR

Your job is to get the PR merged without the user having to watch it. You are done when GitHub shows it as merged, because a green or queued PR can still fail to merge.

Get to green by making the code right. Do not weaken a test, skip a check, or merge with admin rights: that ships the problem the check was there to stop.

The rest of this skill suggests how to do it. Adapt the steps when the PR needs something else, but respect the reasons behind them.

## For each PR

Read its current state: conflicts, unresolved comments, and CI. Then clear what blocks the merge in this order, because every code change makes earlier CI results out of date.

1. **Resolve conflicts.** GitHub may not run CI until they are gone. Keep the intent of both sides, and ask the user if the two contradict each other.
2. **Delegate the review comments.** Give all of them to one subagent that runs `/how-to-fix-pr-comments`, and do not handle them yourself. Judging comments fills a context with code and discussion, and you need yours to follow the PR until it merges. Use a strong reasoning model, such as a current Opus or GPT Sol, because a badly judged comment becomes a bug or a frustrated reviewer. Let it finish before you change the branch, so you do not overwrite each other. Pass any question it cannot decide to the user.
3. **Make CI pass.** Check whether the base branch fails in the same way. If it does, this PR is not the cause, so tell the user instead of fixing it here. Rerun a failure that looks random once; if it fails again, it is real. Fix the cause of every real failure.
4. **Merge** with the repo's normal method, and confirm that it merged.

Push each fix as soon as it looks complete, then verify it locally. Remote CI is slow, so let it run while you check. Merge only when both pass.

If the same problem is still there after three different fixes, stop and tell the user what you tried and what you think is wrong. By then the cause is probably not where you are looking.

## While you wait

Run `<skill dir>/scripts/pr-watch <pr>` as a background command, so that you react quickly and spend nothing while nothing happens. It exits when something needs you. Handle it, then start it again. It does not report comments that were there before its first run, so read those yourself. If your environment has its own PR watcher, such as `watch_pull_request` in T3 Code, use that instead.

If only a person can unblock the PR, tell the user who and why, then keep watching.

## Several PRs

While one PR waits for CI, move the next one forward, so their CI runs overlap instead of adding up.

Merge in the order you first agreed with the user, even if a later PR is ready first, because it may depend on an earlier one. If a PR is stuck, ask before you change the order.

## Stacked PRs

- `gh stack merge <top pr> --yes --squash` merges the stack up to that PR in one step.
- GitHub can show a conflict that is not real. An empty commit or a new base branch does not clear it, so rebase and push.
