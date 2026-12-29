---
name: how-to-implement
description: Use when implementing any code change, from a small fix to a PR-sized part of a plan, through to a reviewed and verified pull request.
user-invocable: true
---

# How to Implement

The result is a PR the user can merge without redoing your work. It solves the real goal, it is proven to work, and it is honest about what is still open.

Build the whole PR yourself, because every handoff loses context. Delegate only parts that are truly independent.

## A great implementation

- **Serves the goal, not only the text.** Before you write, know the intent, the invariants (what must stay true), and what done means. The plan was written before anyone touched the code, so parts of it can be wrong. When the code disagrees, follow the plan's why and record what you changed.
- **Fixes the cause.** Reproduce a bug before you fix it. A fix for a bug you have not seen is a guess.
- **Fits the codebase.** Reuse what exists, and follow `/how-to-write-code`, so the PR reads like the code around it and like the user's own work.
- **Stays in scope.** Every extra line must be reviewed now and maintained later. When you find other work worth doing, list it in the PR and leave it alone.
- **Has a few tests that matter.** Test behavior that someone would notice if it broke. See each test fail first, because a test that never failed proves nothing. The plan's checks define done, so if one looks wrong, say so instead of changing it to pass.

Commit once per ticket, so a bad one can be found and reverted alone. While you build, run only the checks for what you changed; run the full suite once, after the last fix. Suites are slow, and a repeated pass tells you nothing new.

## Fresh eyes

You cannot see your own assumptions, so other agents check the finished PR. Skip these two steps only when the change cannot alter behavior, such as docs, or when the user says so.

1. **Review.** Use one fresh agent, from a different model family if you can reach one (`delegate_task` in T3 Code, or the `codex` or `claude` CLI elsewhere). Give it the goal, the plan, and the full diff, but not your reasoning, so it judges the code and not your story. Ask for bugs, broken invariants, missing or unrequested behavior, and needless complexity, each with a file and line. Skip style nits, because fixing them only starts another round.
2. **QA.** Use one fresh agent with `/how-to-QA`, after the review fixes, so it tests the code that ships. Tests can all pass while the feature is broken.

Findings are claims, so check each one, then fix it or note why not. Have the same agent recheck a fix that changes behavior. If a serious finding is still open after two rounds, treat it as a blocker, because the problem is probably the design, not the last fix.

## Decisions and blockers

Most open questions are **decisions**: choose the safest reasonable option, record it, and continue, because a stopped run helps nobody.

A **blocker** is something you cannot undo or cannot do alone: a destructive action, missing access, or a contradiction in the spec that changes what users see. Ask the user. If the caller said to skip blockers, skip that ticket and everything that depends on it, and record why.

## Ship

Open the PR, or push to the branch's existing one. Leave out debug code, scratch files, and secrets. The description is for a reader with no context: the goal, what changed per ticket, the decisions and why, how it was verified, and what is open or skipped.

If CI is red, check the same job on the base branch first, so you do not chase a failure that is not yours.

The caller can set the branch, the ship command (default `gh pr create`), the blocker policy (`ask` by default, or `skip`), and the QA inputs, such as a test account and flags.

## Easy to miss

- **New feature flag:** also create it in the feature-flag system, or nobody can turn it on.
- **Figma design:** use `/how-to-match-figma` before you build and again after. What Figma does not show is a decision to record, not a fact to pass on.
