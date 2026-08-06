---
name: ai-native-delivery
description: Use when scoping how a whole engagement will run (beyond a single demo) — running discovery, delivering solutions into a client's workflow, or building work so it compounds across engagements. Collapses the classic delivery pipeline into its AI-native form (discover → solve → action → deploy → self-heal) on a shared platform flywheel where every engagement both uses and builds reusable assets.
---

# AI-Native Delivery & the Compounding Platform

The same demo philosophy scaled up to full engagements. Two ideas run together: the **pipeline** collapses each classic delivery stage into a faster AI-native one, and the **platform** sits between engagements so every cycle both draws from it and feeds it. The point of the whole thing: *the process leverages the platform and builds it at the same time.*

---

## Part 1 — The AI-native pipeline

| Classic | AI-native | What changes |
|---|---|---|
| Prospect | **Discover** | Mine the client's own data for use cases. |
| Propose | **Solve** | Skip the multi-week pilot proposal — just solve. |
| Build | **Action** | Deliver the action to the person who acts, not code. |
| Deliver | **Deploy** | Embed into their process — queries, pipelines, tooling. |
| Maintain | **Self-heal** | Agents watch logs, spot issues, update the system. |

> A forward-deployed engineer used an in-warehouse AI engine to find **15 use cases** — ~**80% overlap** with an expensive 3-month strategy consulting engagement — then solved all 15, actioned them to stakeholders, and let agents self-heal the result. *"This process leverages and builds the platform."*

### Discover — point AI at the data
Don't run a months-long strategy discovery. Point an AI engine (e.g. a warehouse-native LLM like a warehouse-native LLM) at the client's actual data and let it surface concrete, ranked, **buildable** use cases — not abstract "opportunity areas." Sit forward-deployed, close to the data, so discovery and solving blur into one motion.

### Solve, don't propose
The most persuasive proposal is a solved problem. Instead of a 4-6 week pilot proposal needing iterations and approvals, take the use cases and actually solve them — all of them, not a sampled pilot. A solved problem needs no approval cycle to prove it's possible. (Mirrors the demo-side instinct in [[presenting-and-storytelling]] and [[demo-strategy-and-scope]]: show it working, don't describe a plan.)

### Deliver the action, not the code
The deliverable isn't the solution's code — it's the **action**, routed to the specific stakeholder who acts on it (e.g. an automated email per owner), stated as **what to do · why · how much it saves**. Code and dashboards sit unused; a specific, quantified action to the right person gets taken.

### Deploy into the workflow
"Deliver" becomes "deploy" when the change becomes part of how the client already works — queries and pipelines in their warehouse, new tooling in their stack, workflow adjustments — so it runs without you and without a separate system to remember. A standalone deliverable beside the real workflow slowly rots.

### Self-heal
"Maintain" becomes "self-heal" when agents do the maintenance: continuously review production logs and telemetry for failures and drift, propose and (where safe) apply fixes — with you **supervising** the loop, not hand-maintaining it. Manual maintenance doesn't scale across many deployments and lets issues fester between check-ins.

---

## Part 2 — The compounding platform flywheel

A shared platform sits between engagements and runs in two directions at once: **assets accelerate each engagement** on the way in, and **each engagement compounds the assets** on the way out. The tenth engagement begins where the ninth ended — the platform is the moat.

> "Every engagement runs faster **and** improves the platform."

Five kinds of asset, each of which both speeds up work and gets sharpened by it:

- **Domain context & ontologies** — versioned domain rules, thresholds, ontologies, pattern libraries that guide the agents, kept as data not code. *"Store each segment's churn threshold in a versioned table"* → engagement updates it → *"allow multiple thresholds based on churn severity."*
- **Connectors & tools** — reuse the connector "whose issues are already fixed"; wrap each new capability into a clean reusable tool (*"wrap the anomaly detection into HI / MED / LOW"*) and contribute it back.
- **Skills, hooks, agents** — the harness is itself an asset. Reach for existing patterns so agents wire up in minutes; build each new capability as a reusable skill (this bundle is an example); add hooks for deterministic cross-cutting behavior (*"a post-mortem hook to auto-test after every run"*). See [[memory-and-improvement]].
- **Golden datasets & benchmarks** — test from day one against real outcomes (*"score against customers who really churned"*), and bank each engagement's client-validated results as a reusable truth set the next one benchmarks against.
- **Telemetry & observability** — instrument every run; mine past logs to seed the next playbook (*"flag which CRM fields tend to arrive dirty"*), and on any hard diagnosis add the missing signal (*"log any additional data that prevented diagnosis"*) so it's there next time.

### Do
- Run the engagement stage-by-stage in AI-native form, not the slow classic cadence.
- Before starting, **pull** the relevant platform assets so you don't start from zero.
- Design every engagement to **deposit** something back — a rule, a tool, a skill, a benchmark, a log pattern.
- Measure the flywheel: each cycle should be faster and more accurate than the last.

### Don't
- Don't run an AI engagement on prospect→propose→build→deliver→maintain — it throws away the speed and the compounding.
- Don't treat engagements as one-offs that leave nothing behind, or rebuild what the platform already holds.

---

**The through-line:** collapse the pipeline so weeks of proposal, hand-off, and maintenance overhead disappear — and route every stage through a shared platform so the work you do today makes tomorrow's engagement start further ahead.

**Sister skills:** [[building-client-demos]] · [[memory-and-improvement]] · [[operating-the-agent]] · [[delivery-sharing-and-safety]]

---
_Provenance & half-life: distilled from the team's demo-building sessions (Nov 2025–Jul 2026). Last benchmarked 2026-08 — adherence 0.11 → 0.56 with skill (blind LLM grader, single sample — directional). The plays are durable, but any model / prompt / pricing specific decays fast — re-run the benchmark against the current model before trusting a number, and retire a rule the model already follows on its own._
