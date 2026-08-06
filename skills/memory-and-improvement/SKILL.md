---
name: memory-and-improvement
description: Use to make your agent setup compound over time and to plan before building — maintaining persistent memory so you stop repeating instructions, running post-mortems on failures, forcing decisions out of vague advice, turning repeated workflows into skills, and expanding a rough brief into a spec before you start.
---

# Memory & Continuous Improvement

The difference between a team that gets faster and one that repeats itself is what it captures. Give the agent a memory it reads and updates, mine failures for fixes, demand decisions not discussions, promote repeated work into skills, and turn a rough idea into a spec before building. Corrections that get written down compound; the ones you keep re-teaching don't.

**The plays:** session-memory · post-mortem-on-failure · decision-compression · workflow-to-skill · spec-to-requirements

---

## Session memory (rules / learnings / mistakes / preferences)
Give the agent a persistent memory in four buckets — **Rules** you set, **Learnings** it picked up, **Mistakes** it made (so it doesn't repeat them), **Preferences** — kept per-repo and globally, plus a coding-style file it always reads (see [[demo-build-craft]]) and a "current best model for X" note. Let it update memory when you correct something twice, and read it at the start of each session. Deploy durable rules to the global/root config so they apply everywhere.
> "I divide every session into rules, learnings, mistakes and preferences. It learns from it and adds to the right section, so it doesn't repeat the same mistake again." — the team

Teams report ~95% adherence to style rules once they live in memory instead of your head.

## Post-mortem on failure
Turn failures into improvements automatically. Log every tool-call failure with its reason — ideally via a deterministic **hook** so it costs no tokens and always fires ("failed because of a positional argument instead of `arg=`"). Write a short post-mortem after any failed/complex session. Every few weeks, audit the logs and have the agent suggest config changes **prioritized by impact × frequency**. Fix what the logs show fails often, not what you guess.
> "Worth logging while you're running, worth scanning post-facto to identify improvements, and running it semi-automated on a schedule. Prioritize by high impact and high frequency." — the team

## Decision compression
Don't accept vague answers. When you ask for advice or a report, force the output to name the decision you have to make and exactly how to make it: **do X, because Y, here's the proof** — not "here are some things to consider." Apply the same standard to in-app AI: outputs must be specific and business-relevant, never generic or hedged. Vague answers just push the work back onto you.
> "Decision compression — instead of giving me vague random answers, tell me what to do: what am I supposed to decide, and here's how to do it." — the team

## Turn repeated workflows into skills
When you catch yourself doing the same thing manually more than a couple of times, stop and package it as a reusable skill, workflow, or small script — and have the agent itself flag repeated requests and propose automating them. Every recurring manual task is compounding wasted time and a source of inconsistency. (This whole bundle is the pattern applied to itself.)
> "Workflow-to-system: I make a request that often gets repeated, so I may as well build a workflow out of it. If you spot it, tell me how to automate the whole thing." — the team

## Spec to requirements
Turn a rough idea into a buildable spec with the LLM *before* coding. Dictate the rough spec — even messily, out loud — then ask the model to "expand this into a requirements document that clearly specs what needs to be built," using its judgment to fill the gaps you didn't think of. For a vague client brief, decode it first ("what does this person actually want?"), then expand. A few minutes here prevents hours of the agent building the wrong thing.
> "Given this specification, expand this into a requirements document that clearly specs out what needs to be built. Use your judgment to identify what would be important." — the team

---

**The through-line:** capture the correction once and the agent stops repeating the mistake; log the failures and you fix the ones that actually cost you; write the spec first and you build the right thing. Improvement is a system, not willpower.

**Sister skills:** [[building-client-demos]] · [[operating-the-agent]] · [[demo-build-craft]] · [[delivery-sharing-and-safety]]

---
_Provenance & half-life: distilled from the team's demo-building sessions (Nov 2025–Jul 2026). Last benchmarked 2026-08 — adherence 0.28 → 0.52 with skill (blind LLM grader, single sample — noisy, low confidence). The plays are durable, but any model / prompt / pricing specific decays fast — re-run the benchmark against the current model before trusting a number, and retire a rule the model already follows on its own._
