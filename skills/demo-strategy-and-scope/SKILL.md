---
name: demo-strategy-and-scope
description: Use when deciding WHAT to build, HOW deep to go, and WHEN it's done — accepting or defining a task, choosing a problem, scoping a demo, or when a build is bloating. Sets the quality bar (demo not product), anchors work to a real meeting, and cuts scope ruthlessly so the demo fits a live slot.
---

# Demo Strategy & Scope

Set the target before you build. Every task traces to a specific meeting with a date; "done" means good enough to show **once, to one audience** — not production-hardened. Speed beats polish until the direction is proven, and anything that doesn't fit a live slot gets cut. This is the discipline that keeps a demo-a-day rhythm possible.

**The plays:** demo-not-product · anchor-to-a-deadline · speed-first-then-tighten · explore-broad-cut-fast · keep-it-small · the-3-minute-test · build-to-demo-depth · avoid-crowded-problems · bypass-hard-problems · prototype-then-productionize

---

## Demo, not product
"Done" = works once, in the meeting, for one audience. It's theatre with a technical core. Get it working, show it, refine **only if the client asks**. No exhaustive error handling, auth, edge cases, or scale the demo won't exercise — that's wasted work that misses the deadline. When something is genuinely worth hardening, prove the concept here and hand it off.
> "For a 30-second demo this is perfect. If we had a demo today, I could manage with this. So in that sense, it's a pass." — the team

## Anchor every task to a real deadline
Tie the task to a real event and its exact time — a task with no anchoring event has no definition of done and over-builds. Anticipate the ask: clients say "need it tomorrow" on a month's runway.
**Assignment template:** what to build · what it should show · what NOT to build · deadline · quality bar.

## Speed first, then tighten
First pass: prove the concept works, however messy — "I don't care about massive code, just get the functionality right." Only once the reviewer confirms the direction do you go ultra-crazy on tight, small, clean code. Most explorations get cut, so polishing code before the idea is proven is wasted.
> "Speed may be more important than correctness in the first stage… When I tell you this is a promising direction, at that point we'll go ultra-crazy on getting the code right, small and tight." — the team

## Explore broad, cut fast
Run many loosely-scoped probes in parallel, get *something* on screen fast, deepen what demos well, and kill what doesn't — without sunk-cost hesitation. Breadth surfaces the winners; fast cutting stops you pouring time into losers.
> "Drop it then. We'll come back to that in a few months when the models improve." — the team

## Keep it small; drop the hard parts
A small end-to-end demo beats a large half-working one. When a piece gets hard or overloads the demo, defer or drop it — show a dropped-but-important capability as its own standalone demo later.

## The three-minute demo test
The scoping metric: **can you record the whole end-to-end workflow as a ~3-minute video?** If yes, the sponsor can demo it live in ~10 minutes. If it won't fit, it's too complex — cut until it does. If the spec asks for 10 things, ship the first 2 fully and say "the rest follow similarly." Recording *is* the QA: friction on camera = friction in the room.
> "If you're able to complete that entire workflow in 3 minutes, [the sponsor] will be able to demo it in 10. If you're not, the application is too complex for him to demo." — the team

## Build only to demo depth
Build only as deep as the presentation actually reaches — if the demo never surfaces the rules layer, the server, or persistence, don't build it. "A real product would need this" ≠ "this demo needs this." Prefer client-side that dodges infrastructure.

## Avoid crowded problems
Don't enter spaces where base models are improving fast on their own and everyone's already competing — you'll be outrun. Pick angles where the team's edge (orchestration, domain framing, a clever demo) makes the difference. Where models are improving fast, waiting is often the correct move.
> "You absolutely don't want to get into the OCR business right now. One, models are improving. Two, a lot of other people are working on it." — the team

## Bypass hard problems
When a demo hinges on a genuinely hard sub-problem, ask "what would bypass this whole problem?" before "how do I solve it?" The demo cares about the *visible outcome*, not the theoretically-correct method.
> "Rather than finding the exact position and highlighting it, take the string we want and do a fuzzy search for it… Don't spend too much time on PDF positioning — that's a deep problem in itself." — the team

## Prototype first, then productionize
When requirements are fuzzy, build a throwaway prototype to discover what's actually needed — "focus on getting the job done, we don't care about the code." Use the stakeholder's reaction to surface the real requirements, then — only if it proves out — convert it into a reusable, config-driven library.
> "Initially build it as a throwaway prototype… Once we get a sense of the requirements, the next stage is converting it into a library that's reusable." — the team

---

**The through-line:** a hard deadline and a live audience are what create the rhythm and prevent drift. Scope to what one person can show in one room, once.

**Sister skills:** [[building-client-demos]] · [[demo-build-craft]] · [[presenting-and-storytelling]] · [[operating-the-agent]]

---
_Provenance & half-life: distilled from the team's demo-building sessions (Nov 2025–Jul 2026). Last benchmarked 2026-08 — adherence 0.64 → 0.89 with skill (blind LLM grader, single sample — directional). The plays are durable, but any model / prompt / pricing specific decays fast — re-run the benchmark against the current model before trusting a number, and retire a rule the model already follows on its own._
