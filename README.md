# team-brainstorm

Adversarial brainstorming using a team of parallel subagents — a Hermes Agent skill that pressure-tests an idea with independent perspectives that debate each other.

This is a native port of [`levalencia/agent-god-mode`](https://github.com/levalencia/agent-god-mode)'s `team-brainstorm` skill (originally written for Claude Code) to [Hermes Agent](https://hermes-agent.nousresearch.com/docs). The Claude-specific team tools (`TeamCreate`, `Task`, teammate messaging) are mapped onto Hermes's `delegate_task` subagents, with the adversarial debate run as a second parallel round.

## What it does

Given an idea, it convenes a panel and returns a verdict:

- **Devil's Advocate** — attacks the idea, runs a premortem
- **Optimist** — champions it, pre-empts criticism
- **Creative Explorer** — SCAMPER alternatives and a minimal viable version
- **Researcher** — grounds the debate in web/codebase evidence
- **Technical Architect** *(optional)* — feasibility, when a codebase is in scope

The lead (you) runs Socratic clarification first, spawns the panel, forces a debate round, then synthesizes a report: verdict (go / no-go / needs-more-work), validated strengths, real risks, alternatives, premortem findings, and next steps.

## Files

- `SKILL.md` — the skill (workflow, teammate prompts, output template)
- `references/questioning-frameworks.md` — Socratic, Six Thinking Hats, SCAMPER, and premortem question banks

## Install (Hermes)

Copy this folder into your Hermes profile's skills directory, e.g. `~/.hermes/skills/productivity/team-brainstorm/`. It triggers on requests like "is my idea good?", "debate this", or "team brainstorm".

## License

MIT
