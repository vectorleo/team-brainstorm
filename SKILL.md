---
name: team-brainstorm
description: Use when user wants adversarial team brainstorming of ideas.
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [brainstorm, ideas, decision-making, critique, subagents]
    related_skills: [spike]
---

# Team Brainstorm

Adversarial brainstorming using a team of parallel subagents, each embodying a distinct perspective that debates the others. Unlike a single-agent brainstorm (which role-plays perspectives serially), this spawns real independent subagents that challenge, counter-argue, and build on each other's findings.

## When to Use

Use when the user wants a thorough, adversarial test of an idea — "is my idea good?", "debate this", "team brainstorm", "pressure-test this concept". Also triggers on any request to convene a panel or get multiple independent perspectives on a decision. Higher token cost than single-agent brainstorming, but materially deeper analysis.

## Initial response

> "I'll convene a brainstorm team to explore your idea from multiple adversarial perspectives. Share the idea, and I'll ask a few clarifying questions before launching the team."

## Workflow (6 phases)

### Phase 1 — Idea capture
Parse the idea and record: **core concept**, **stated goals**, **implied constraints**, and **whether it touches an existing codebase** (look for a repo/project in the working directory or user mention).

### Phase 2 — Socratic clarification (lead-driven)
Before spawning anyone, ask 2–4 rounds of clarifying questions (2–4 per round, never more) covering **scope**, **assumptions**, **success criteria**, and **constraints**. Use `references/questioning-frameworks.md` for question banks. After each round: "I have more questions if useful, or I can launch the team. Your call."

### Phase 3 — Spawn the team (parallel)
Use `delegate_task` to spawn all teammates **in one call** (they run concurrently). Give each a self-contained `goal` (role + deliverable) and put the refined concept + any codebase context in `context`. If a codebase is involved, add the **Technical Architect**. Pass a forgiving `output_schema` so results come back structured (require only the fields you will read).

**1. Devil's Advocate** — attacks the idea
> You are the Devil's Advocate on a brainstorm team.
> CONCEPT: {refined concept}
> CONTEXT: {codebase context, if any}
> YOUR ROLE: Attack this idea ruthlessly but constructively. Find every weakness, risk, and failure mode. Challenge assumptions others would accept. Identify what could go wrong at every level (technical, business, user, timeline). Run a premortem: imagine this failed in 6 months — what went wrong?
> DELIVERABLE (return as structured findings): 1) top 5 risks with likelihood/impact, 2) assumptions that could prove false, 3) premortem failure modes, 4) warning signs, 5) the strongest points you'd attack in the Optimist's case.

**2. Optimist** — champions the idea
> You are the Optimist on a brainstorm team.
> CONCEPT: {refined concept}
> CONTEXT: {codebase context, if any}
> YOUR ROLE: Champion this idea and find its strongest arguments. Identify benefits, opportunities, and value creation. Find evidence and precedents that support it. Explore best-case outcomes and what makes them achievable. Pre-emptively counter the risks a critic would raise.
> DELIVERABLE (return as structured findings): 1) top 5 benefits with evidence, 2) opportunities created, 3) best-case scenario and path to it, 4) rebuttals to likely criticisms, 5) success precedents.

**3. Creative Explorer** — generates alternatives
> You are the Creative Explorer on a brainstorm team.
> CONCEPT: {refined concept}
> CONTEXT: {codebase context, if any}
> YOUR ROLE: Generate creative alternatives and enhancements. Apply SCAMPER (Substitute, Combine, Adapt, Modify, Put to other use, Eliminate, Reverse). Explore unconventional approaches from other domains. Ask "what if we did the opposite?". Find the minimal version that captures the core value.
> DELIVERABLE (return as structured findings): 1) SCAMPER analysis, 2) top 3 alternative approaches with trade-offs, 3) minimal viable version, 4) cross-domain analogies, 5) enhancement opportunities.

**4. Researcher** — gathers evidence
> You are the Researcher on a brainstorm team.
> CONCEPT: {refined concept}
> CONTEXT: {codebase context, if any}
> YOUR ROLE: Gather factual evidence to ground the debate. Use web search to find similar implementations, best practices, and lessons learned. If codebase context exists, search it for related patterns and integration points. Find data that supports or challenges the concept; identify anti-patterns and case studies.
> DELIVERABLE (return as structured findings): 1) similar implementations (successes and failures), 2) industry best practices, 3) anti-patterns to avoid, 4) codebase context (files/patterns/integration points), 5) key data points.

**5. Technical Architect** (only when a codebase/project is in scope)
> You are the Technical Architect on a brainstorm team.
> CONCEPT: {refined concept}
> CONTEXT: {codebase context}
> YOUR ROLE: Evaluate technical feasibility and design implications. Analyze fit with the existing architecture, identify dependencies and constraints, propose a high-level implementation approach, estimate complexity, and flag conflicts with existing patterns.
> DELIVERABLE (return as structured findings): 1) feasibility rating (straightforward/moderate/complex/risky), 2) key dependencies, 3) proposed approach, 4) hardest unsolved problems, 5) architectural trade-offs.

### Phase 4 — Debate round (Hermes adaptation)
Hermes subagents are isolated (they cannot message each other), so the lead runs the debate as a second parallel `delegate_task` call:

- **Devil's Advocate (round 2)**: feed it the Optimist's round-1 benefits + the Creative Explorer's alternatives; ask it to attack them directly and state which benefits survive.
- **Optimist (round 2)**: feed it the Devil's Advocate's round-1 risks; ask it to propose concrete mitigations and state which risks it cannot fully resolve.

This forces the confrontation the single-agent skill only simulates.

### Phase 5 — Synthesis
After both rounds, the lead writes the resolved picture: where teammates **agreed** vs **disagreed**, then extracts:
- **Validated strengths** (survived the Devil's Advocate)
- **Real risks** (the Optimist couldn't fully mitigate)
- **Best alternatives** (that address the identified risks)
- **Evidence base** (from the Researcher)
- **Technical feasibility** (from the Architect, if applicable)
- **Verdict**: go / no-go / needs-more-work, with a one-line reason.

### Phase 6 — Output
Write the full report to `docs/brainstorms/YYYY-MM-DD-{topic-slug}-team.md` (create the dir if needed). Then give the user a concise chat summary: verdict, top 3 validated strengths, top 3 real risks, and next steps. Offer to explore any contested point further.

Use this report skeleton:

```markdown
# Team Brainstorm: {Idea}
**Date**: YYYY-MM-DD · **Method**: adversarial multi-agent team · **Verdict**: GO / NO-GO / NEEDS MORE WORK

## Executive Summary
{2-3 sentence refined description incorporating debate outcomes}

## Idea Evolution
- Original concept, refined understanding, key clarifications

## Debate
| Topic | Devil's Advocate | Optimist | Resolution |
|---|---|---|---|

## Analysis
### Validated Strengths
### Real Risks
| Risk | Likelihood | Impact | Mitigation | Residual |
|---|---|---|---|---|
### Creative Alternatives
| Alternative | Pros | Cons | Addresses |
|---|---|---|---|
### Premortem Findings
- **Failure mode** → **Prevention**

## Research Findings
### External evidence / precedents
### Anti-patterns to avoid
### Codebase context (if any)

## Technical Assessment (if applicable)
- Feasibility, dependencies, proposed approach, hardest problems

## Recommended Next Steps
1. ... 2. ... 3. ...
```

## Quality checklist
- All teammates completed their analysis (round 1 + debate round)
- Devil's Advocate genuinely challenged; Optimist genuinely defended
- Creative alternatives were evaluated against the identified risks
- Research grounded the debate in evidence
- Technical feasibility assessed (if codebase in scope)
- Synthesis captures both agreement and disagreement
- Output file written; verdict is honest (not defaulting to GO)

## Notes
- Do not spawn the team before Phase 2 clarification — a well-defined problem is required.
- Keep teammate goals self-contained: they share no conversation state with you or each other.
- `output_schema` should be forgiving; require only fields you will actually read in synthesis.
- Questions and pacing: see `references/questioning-frameworks.md` (Socratic, Six Thinking Hats, SCAMPER, premortem).
