# Eyal's Claude Code skills

A set of [Claude Code](https://docs.anthropic.com/en/docs/claude-code) skills for planning, implementing, reviewing, and merging software.

## Architecture

A human talks to one orchestrator. The orchestrator runs workers, and each worker uses the skills below. The inspector watches how they all work.

![Orchestrator, workers, and inspector](assets/architecture-orchestrator.png)

Inside a worker:

![Skills inside a worker](assets/architecture-worker.png)

## Install

Run these commands inside Claude Code:

```text
/plugin marketplace add eyalmutzary/skills
/plugin install eyal-skills@eyalmutzary
/eyal-skills:how-to-setup-eyal-skills
```

The first command tells Claude where the plugin lives.  
The second installs the skills.  
The third configures the optional extras:

- Claude settings and the ELI5 output style
- A personalized `CLAUDE.md`
- [RTK](https://github.com/rtk-ai/rtk), so shell output is filtered before it reaches the model
- Eyal's status line
- The inbox pane, dev-command permissions, a keep-awake hook, and a twice-weekly worktree sweep
- Matt Pocock's planning skills

Restart Claude Code after setup.

Plugin skills start with `eyal-skills:` to avoid conflicts with other plugins. For example:

```text
/eyal-skills:how-to-use-eyal-skills
```

Use that skill whenever you are unsure what to do next. Tell it where you are, such as: “I have a plan but no tickets.”

> This plugin is installed directly from GitHub. It is not yet listed in Anthropic's public plugin directory.

## Workflow (high level)

| Phase | Your attention | Main skills |
| --- | --- | --- |
| **Plan** | Full | `/how-to-idea` for a vague request, `/how-to-plan` (plan, second opinion, tickets), `/how-to-explain-plan` to understand it before you approve |
| **Implement** | AFK | `/how-to-implement-stack` (`/how-to-implement` per PR: build, one fresh review, the repo's `verify` skill, open the PR) |
| **Review & merge** | Half | Review stack, `/how-to-babysit-pr`, `/how-to-fix-pr-comments`, then plan the next batch |

Many sessions at once: run `/how-to-orchestrate` in its own session. It starts workers, answers their routine questions, and brings you only what needs you.

The length of a plan follows its risk: a small change needs little or no plan. See `/eyal-skills:how-to-use-eyal-skills` for guidance.

`/how-to-plan` uses `/grilling` from Matt's plugin to settle open product decisions. The setup skill installs the plugin when needed.

## Skills in this repo

| Skill | What it does |
| --- | --- |
| `how-to-setup-eyal-skills` | Configure `~/.claude` (settings, `CLAUDE.md`, RTK, status line, inbox, hooks, worktree sweep, Matt's plugin) |
| `how-to-use-eyal-skills` | “What should I do next?” router for the workflow |
| `how-to-explain` | Explain a concept, bug, or system at your altitude |
| `how-to-triage-new-task` | Decide: implement now, plan first, shape the idea first, or ask |
| `how-to-idea` | Turn a vague request into a clear, whole product spec before planning |
| `how-to-plan` | Turn a request into an approved plan and tickets: facts, compared approaches, second opinion, docs PR |
| `how-to-explain-plan` | Walk an implementation plan step by step before coding |
| `how-to-review-plan` | Review an implementation plan before you build it |
| `how-to-write-code` | Coding conventions (shape, naming, frontend notes) |
| `how-to-write-prompt` | Guidelines for reused prompts: skills, system prompts, `CLAUDE.md` |
| `how-to-implement` | One change to one reviewed, verified PR |
| `how-to-implement-stack` | Autonomous batch: reviewed, verified PR stack from a work breakdown |
| `how-to-debug-e2e` | Prove changes locally (Playwright, a mirrored backend) |
| `how-to-QA` | Prove a PR really does what it should, with a QA report |
| `how-to-match-figma` | Turn a Figma design into an exact spec, then list UI gaps after each build |
| `how-to-babysit-pr` | Get PRs merged without you watching: conflicts, comments, CI, merge |
| `how-to-orchestrate` | Master session that runs many worker sessions and escalates only what needs you |
| `how-to-inspect` | Watch how the master and workers use the skills, and report gaps |
| `how-to-fix-pr-comments` | Judge each review comment as a claim, not an order; fix or decline, then reply |
| `how-to-help-me-review-pr` | Prep for a human PR review |
| `explain-diff-html` | Rich HTML walkthrough of a diff or PR |

## Output styles

| Style | What it does |
| --- | --- |
| `ELI5` | Plain, short answers; what happened, did it work, what next |

Applied via setup (`outputStyle` in `settings-public.json`), not by the plugin alone.
