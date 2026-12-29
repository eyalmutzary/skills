---
name: how-to-use-eyal-skills
description: Recommend the next development step in Eyal's Claude Code workflow, based on where the user is.
disable-model-invocation: true
---

# Use Eyal's skills

The user is unsure what to do next. Locate them on the workflow map, then recommend the next step.

## Respond

1. If the user's position is unclear, ask one question: what exists so far (product spec, plan, tickets, open PRs)? Look for those files in the working folder before asking.
2. Name the phase and step they are in.
3. Give **one** recommended next step with the exact skill or prompt to run, and why it matters now.
4. List the optional steps that fit, each with one line on when it pays off. Skip the rest.

## The workflow

Three phases in a loop. Attention goes to the two ends; the middle runs unattended.

**Plan** (full attention) → **Implement** (AFK) → **Review + merge** (half attention) → plan the next batch.

### Phase 1 — Plan

The length of a plan follows its risk. Turn it up for a large feature, complex logic, many repos, or a legacy area, because the more hours run unattended, the more the plan must carry. A small, clear change can go straight to `/how-to-implement`.

1. `/how-to-idea` — only when the request is vague. It shapes the request into a product spec, so the plan does not have to guess what the feature is.
2. `/how-to-plan` — gathers the facts, compares approaches, gets a second opinion from another model family, and asks for approval. Then it writes the tickets that Phase 2 needs. Output: a PR with `plan.md` and `tickets/`.
3. `/how-to-explain-plan` — **never skip it for a large plan.** Run it before you approve. The user learns the plan step by step until they really understand it, because this is the last cheap moment to catch a misunderstanding.

### Phase 2 — Implement

`/how-to-implement-stack` with the tickets. It builds each PR with `/how-to-implement`.

- First it aligns: which PRs are in this batch, and how each one is tested. Nothing starts until the user approves.
- Then it runs for hours in the background. For each PR, one agent builds it, a fresh agent reviews it, and the repo's `verify` skill shows that it works for real. If the repo has no `verify` skill, suggest adding one before a long run, because without it the agent has to guess how to check its work.
- Result: a gh stack of small PRs, each reviewed and verified.

Compact right before leaving the desk; the prompt cache lives 5 minutes.

### Phase 3 — Review and merge

1. Review the stack. Approve or comment. `/how-to-help-me-review-pr` or `/explain-diff-html` help understand a PR before judging it.
2. `/how-to-babysit-pr` — gets the PRs merged in the agreed order. It hands review comments to a subagent that runs `/how-to-fix-pr-comments`, which treats each comment as a claim to check, not an order.
3. Back to Phase 1 for the remaining tickets, so the next batch can run.

## Anytime

- Hard to follow an explanation → `/how-to-explain`.
- A single change, one PR → `/how-to-implement`.
- Many sessions at once → run `/how-to-orchestrate` in its own session.
- Checking how the master and workers use the skills → run `/how-to-inspect` in its own session.
- Context growing large → compact; a big window is the dumb zone, slower answers and a bigger bill.
