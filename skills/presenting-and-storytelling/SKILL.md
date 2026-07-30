---
name: presenting-and-storytelling
description: Use whenever you present, demo, report progress, or design how a build tells its story — structuring the UX of a demo, writing what's on screen, choosing what to show and to whom, quantifying results, or rehearsing a live walkthrough. Covers output-first, making the capability obvious, one-click flows, self-explanation, quantifying, action-over-analysis, and choreographing the live run.
---

# Presenting & Storytelling

A demo persuades in the first few seconds, or not at all. Lead with the running output, make one capability unmistakable, let a cold viewer understand it with no narrator, put a number on every claim, and rehearse the live run beat by beat. The reviewer judges in one glance — spend those seconds on the thing itself.

**The plays:** output-first · capability-obvious · one-click · self-explanatory · quantify-the-story · action-over-analysis · research-the-audience · choreograph-the-demo · show-the-why · single-glance-insight · client-handoff-brief

---

## Output first, process never (unless asked)
The single most-enforced rule. The first thing on screen is the **output** — the deployed page, the running demo, the artifact. Process comes later, and only if asked. If the output isn't ready, say so in one sentence, show exactly where you are, and continue. Keep the how-you-built-it record ready for *after* it lands — the reviewer always asks "how do I reproduce this?" once it works, never before.
> "This is like visiting a restaurant when you're hungry and the chef comes in and says, 'First I added the ghee…' At which point you say, 'Buddy, just give me the food.'" — the team

## Make the capability obvious
Decide the ONE capability the demo proves and make it the loudest thing on screen. Assume the audience knows only the buzzword ("I want agents") — take them up the curve visually: show agents spawning, steps running, decisions being made. It must *read* as the capability and actually work in the room. "Production-ready" is irrelevant; *visible + works once* is the bar.
> "His ask is really: build something. It should be obviously agentic, and it needs to work as a demo. Doesn't matter if it goes into production or not." — the team

## One-click demo
Every demo is triggerable in a single click. Ship preloaded example cards — clicking one loads its data AND runs the whole flow. Each example bundles everything it needs (same schema, only text differs). Manual input stays as a secondary path. Never open on an empty state that demands a file before anything happens — on bad meeting-room Wi-Fi, every extra step is a chance to stall.
> "Remember how we've structured all of our demos? Click one card, the rest of it happens." — the team

## Self-explanatory demo
A demo gets forwarded and opened by someone who wasn't in the room — it must explain itself. Put a short header at the top (what it does, who it's for, what to look for), give clickable examples, and name outputs with business-friendly actionable titles ("Maximize pricing," not "baseline linear model"). Pass the cold-open test: hand it to someone with zero context — do they get it in 30 seconds? The demo IS the sales document once it leaves your hands.
> "Add a three-four paragraph explanation of what each app does at the beginning, so somebody who looks at this page without any context of our discussion understands what this demo is doing." — the team

## Quantify the story
Every finding needs a specific number. "The model performs better" dies in a client meeting; "252 test cases, 100% pass rate" is a slide. Convert every qualitative claim to a figure — counts, percentages, pass rates, dollars, latency — and always capture the **cost** of the demo itself, often the headline. Don't let the LLM compute figures in-prose; have it write code (see [[operating-the-agent]]).
> "$22 for 2,300 slides." · "252 test cases, 100% pass rate." · "this is the kind of thing you can do for about $2." — the team

## Action over analysis
Every output should answer "what do I do?" not "what do I know?" A dashboard is what people ask for when they don't know what they want. Go further and give the answer: lead with the action, bubble actions up, sink the analysis down, keep the dashboard one click away. Put the most important thing at the front, never buried.
> "As you shift from an analysis dashboard to an action dashboard, the actions should bubble up and the analysis should sink down below." — the team

Format: **do X → get this benefit → here's the proof.**

## Research the audience before you present
Don't pick what to demo at random or present without context. Feed an AI agent what you know about the stakeholders (transcripts, emails, role) and ask it what they care about and which prototype to show — then have it draft tailored talking points. Open by stating your objective: "I'd like your feedback on X," not a context-free walkthrough. The same build shown to the wrong stakeholder falls flat.
> "Instead of choosing prototypes randomly, use AI agents to research stakeholders using available context and transcripts to determine the most relevant solution to present." — the team

## Choreograph the live run
A demo is rehearsed, not improvised. Script the run beat by beat — opening, each click, the switch that reveals the "aha," the close. Build **presenter controls** (a speed slider, pause/resume, step-back) so the room's pace drives the story, not the app's. Keep it to the length you'll actually get.
> "Here's how I'll conduct the demo. I'll pull up one of your malls and say, look — now there's this person… then I'll switch to a different user… That entire demo won't take more than 3 minutes." — the team

## Show the why, not just the what
Every result carries its reason — you'll have to explain it to the client, and a reviewer only trusts what they can validate. Surface *why* alongside each output; for agentic changes show the **before/after diff** on hover; log the steps as an in-app audit trail; use color + hover reasons to critique parts, then synthesize.
> "The text must contain not just the message but also the reason why it is showing the message… because I'll have to explain to the client." — the team

## Single-glance insight
Visuals exist to convey a message, not to plot data faithfully. Aim for animated infographics where one glance lands the point. Animate transitions (the signature "cards fanning out and filling in sequence" reads as *something is happening*), use actionable titles, and prefer a striking legible infographic over a precise-but-dull chart when the goal is a message.
> "Create something akin to animated infographics… a single glance can tell them exactly what insight we are trying to show." — the team

## Client handoff brief
Any demo that reaches a client needs a one-page brief — what it does, what data it'd need to be real, what production would cost, and who to contact. It's the sales document business development carries without you in the room, turning a one-off impression into a reusable asset with a clear next step.
> "Each demo that goes to a client should have a handoff brief — one page: what it does, what data you'd need to make it real, what it would cost for production, and who to contact. This is the sales document." — the team

---

**The through-line:** the reviewer can judge a demo in one glance — so every second and every pixel goes to the output, the capability, and the number. Everything else waits until they ask.

**Sister skills:** [[building-client-demos]] · [[demo-build-craft]] · [[demo-strategy-and-scope]] · [[delivery-sharing-and-safety]]
