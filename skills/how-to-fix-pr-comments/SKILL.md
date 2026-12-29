---
name: how-to-fix-pr-comments
description: Use when a pull request has review comments to handle, from people or bots.
user-invocable: true
---

# How to Fix PR Comments

A review comment is a claim about the code, not an order. The reviewer may be right, wrong, or missing context. The goal is a better PR and a reviewer who can see that every comment was taken seriously.

Work on every comment that the PR author has not answered: inline threads, review summaries, and general comments. An answered or resolved thread is settled, unless its reviewer came back with a new concern.

## Judge each comment

- **Look for the concern behind the suggestion.** A reviewer can be right about the problem and wrong about the fix. Solve the problem.
- **Check it before you act.** Compare it with the code, the PR's goal, and how the code really behaves. A wrong change made to please a reviewer is still a bug.
- **Decline with a reason** when the comment is wrong, out of scope, or makes the design worse. A clear no is more useful than a change nobody needed.
- **Fix the pattern, not only the line.** If the same problem appears elsewhere in this PR, fix it there too, or it comes back in the next round.

## Decide alone, except for direction

Decide by yourself, because most comments do not need the user's time. Bring the user only a change to the product, a public contract, or the main design of the PR, because those are theirs to own. Do everything else first. Then ask about all of them together, each with the concern, the options, and your recommendation. If another agent called you, give it these questions to pass on.

## Fix

Make the changes with `/how-to-implement` on the PR's branch, and push them together. One push means one CI run and one update for the reviewers.

## Reply

Reply only after the push, so that every reply is already true. Your replies appear under the user's name, so keep them polite, short, and specific.

Give each comment its own reply, so nothing looks ignored: what changed and how it behaves now, why you declined, the answer to the question, or where the code already handles it. "Done" makes the reviewer search for the change themselves.

Then resolve the thread. Leave it open only if someone still has to answer: the user, or the reviewer.

## Ask for another look

Reviewers do not know you are finished until you tell them. When no comment is waiting for the user, re-request review on GitHub once from each person whose feedback you handled. Skip bots, and people who already reviewed the latest changes or have a request pending.

If GitHub cannot do it, reply in the existing Slack thread for this PR and mention the reviewer. If you cannot find that thread, or are not sure who the reviewer is on Slack, tell the user instead of guessing.

## Report

Tell the user what changed in behavior, what you declined and why, how it was verified, who was asked to look again, and what is still open. Leave out routine cleanup.
