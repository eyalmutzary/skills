---
name: how-to-plan
description: Use when asked to plan a feature, bug fix, or other coding task, or when a wrong guess in one would be expensive.
user-invocable: true
---

# How to Plan

A mistake in a plan costs a sentence to fix. The same mistake in merged code costs a rewrite. Spend your effort on the decisions that are hard to undo, and let the length of the plan follow the risk.

## A great plan

- **Solves the right problem.** A request is often a first guess at a solution, so find the goal behind it. If something smaller reaches that goal, propose it. Settle open product decisions with the user first (`/mattpocock-skills:grilling`), because every later choice depends on them.
- **Stands on facts.** One wrong assumption can sink a good design. Check what the plan relies on in the code, the git history, and production data, and put the evidence next to the claim. If only an experiment can answer, run a small throwaway one now.
- **Compares real approaches.** You cannot see the cost of an idea without an alternative. Consider approaches that differ in design, not in details, including the simplest one that could work. Judge them by the complexity that stays in the codebase, how hard they are to undo, and what else they touch. Build time matters little, because agents build fast. Pick one, and record why the others lost, so nobody has to reopen the question.
- **Expects failure.** Planning pulls you toward the happy path. Imagine the change shipped and went wrong: what caused it? Consider existing data, permissions, concurrency, other users of the same code, and a half-finished rollout. Say how the plan prevents each likely cause, or how we would notice and roll back.
- **Defines done.** Decide it before the code exists, or the code will define it. List the behaviors that prove the goal is met, how to check each one, what could look fine and still be wrong, and what is out of scope.
- **Gives decisions, not instructions.** The implementer is a smart agent that has not seen this conversation. Give the why behind each decision, so it can adapt when the code surprises it. Be exact only where separate pieces must fit together, such as APIs and schemas.

## Second opinion

Unless the plan is small and easy to undo, ask one agent from a different model family: GPT Astra if you are Claude, Claude Opus if you are GPT. Models from one family tend to share blind spots. Use `delegate_task` in T3 Code, or the `codex` or `claude` CLI elsewhere. If you cannot reach one, use a fresh agent of your own family and tell the user.

Have it sketch its own approach from the goal and the facts before it reads the plan, because seeing your answer first would anchor it. Then it reviews the plan for wrong assumptions, a simpler approach, and missed cases. Check each finding before you accept it. One round is enough; more rounds mostly add nits.

## Approval

Tell the user briefly: the goal, the approach and why it won, the decisions that change the product or are hard to undo, the main risks, and where the second opinion disagreed. Wait for a clear yes, because this is the last cheap moment to change direction. For a deeper walk, use `/how-to-explain-plan`.

## Output

A PR with `docs/<slug>/`, under the most related service. If `/how-to-idea` ran, continue on its branch and folder; its `product-spec.md` already settles the product decisions.

- `plan.md`: the whole plan in one file, so there is one source of truth.
- `tickets/`: written after approval, one file each, numbered in dependency order. Each ticket can ship and be verified alone, so a bad one can be reverted alone. Give each its intent, invariants (what must stay true), done-when, dependencies, and size (S / M / L).

If the user also asked you to build it, continue with `/how-to-implement`, one PR at a time in ticket order.
