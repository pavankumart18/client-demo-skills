---
name: research-and-propose
description: Use before building a demo — when you want the agent to research the client, its industry, and the specific leaders who'll be in the room, then use all of its knowledge (research, design sense, domain framing) to PROPOSE a tailored demo and shape it into a great one, instead of building blind or asking you what to make.
---

# Research & Propose

Most agents build the literal thing you typed, with default styling, for no one in particular. The scarce move is the opposite: point the model at the client and the room *first*, tell it to bring everything it knows — research, design, domain judgment — and have it **propose** the demo that will land with these specific people, then shape it. A demo built for a named leader's actual concern beats a generic one every time.

**The plays:** know-the-client · know-the-room · anchor-on-their-KPIs · use-all-your-knowledge · propose-dont-ask · shape-it-into-a-demo

---

## Know the client
Before a line of code, have the agent research the company: what they do, their industry, where the pressure is right now (recent results, a strategy shift, a competitor, a regulation). Feed it whatever real context you have — the call transcript, emails, their site, the deck they sent — and ask what *this* business is actually trying to move. A demo grounded in their real situation reads as built-for-them, not off-the-shelf.
> "Decode the brief first — paste it and ask *what does this person actually want?*" — the team

## Know the room
Research the specific people who'll watch it. Roles, what each one owns, what they've said publicly, what they care about. The same build shown to the Head of Analytics and to the CFO should not be the same build. Have the agent read the stakeholder context and tell you who's in the room, what each will react to, and which angle wins them.
> "Instead of choosing prototypes randomly, use AI agents to research stakeholders using available context and transcripts to determine the most relevant solution to present." — the team

## Anchor on their KPIs
Find the handful of numbers leadership actually tracks and frame the whole demo around *moving one of them*. Not "here's what the data shows" — "here's the move that shifts your churn / your ROAS / your SLA, and by how much." Ask the agent to surface the client's real metrics from the context and make the demo speak in those terms. See [[presenting-and-storytelling]] (quantify) and [[operating-the-agent]] (make it write code for the numbers, never guess them).

## Use all your knowledge
Explicitly tell the model to stop minimizing effort and bring everything: research the domain like an analyst, design like a designer (real layout, real hierarchy, real color — not default Bootstrap), and reason like an expert in the client's field. Agents default to the lazy, generic version; the instruction "use everything you know about X, and think like an expert who does this for a living" visibly raises the ceiling.
> "Have it think like an expert, see what an expert's critique would be, and generate the approach — I'm not giving you any hints." — the team

## Propose, don't ask
Don't hand the agent a spec and don't let it hand the question back to you. Have it **propose**: 2–3 concrete, ranked demo concepts for these people — each with what it shows, which leader it targets, the one capability it proves, and why it'll land — then recommend one with a lean. You're choosing between researched options, not staring at a blank prompt. A proposal is a decision made *for* you (see [[memory-and-improvement]] · decision-compression).
> **Example — what a proposal looks like:** "For the VP of Marketing, 3 options ranked — **(1) Churn-save action board** (proves the one capability, moves her retention KPI) *— recommended*; (2) segment explorer; (3) campaign-ROI heatmap. Lead with (1): her stated pain is silent churn."

## Shape it into a demo
Turn the chosen proposal into the build, then keep shaping it against the room: does it open on the output, prove the one capability in a glance, carry the number that matters to *these* stakeholders, run in one click? Iterate the proposal → primary build → align to their KPIs → the final demo. The research isn't a document you file; it's the thing that bends every later choice. Hand it to [[demo-build-craft]] to build and [[presenting-and-storytelling]] to make it land.
> "Research the stakeholders, propose the most relevant solution, then draft the tailored talking points — open by stating your objective, not a context-free walkthrough." — the team

---

**The through-line:** research the client and the actual people in the room, tell the model to use everything it knows, and make it *propose* the demo that moves their number — so what you build is aimed at named people and a real metric before you write any code.

**Sister skills:** [[building-client-demos]] · [[demo-strategy-and-scope]] · [[presenting-and-storytelling]] · [[ai-native-delivery]]

---
_Provenance & half-life: distilled from the team's demo-building sessions (Nov 2025–Jul 2026). Last benchmarked 2026-08 — adherence 0.38 → 0.96 with skill (blind LLM grader, single sample — directional). The plays are durable, but any model / prompt / pricing specific decays fast — re-run the benchmark against the current model before trusting a number, and retire a rule the model already follows on its own._
