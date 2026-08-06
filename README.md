# Client Demo Skills

**9 master [Claude Code](https://docs.claude.com/en/docs/claude-code) skills for building compelling client demos — and running AI-native delivery — with coding agents.**

These distill the operating doctrine of a mentorship-driven team that shipped a client-facing demo almost every day using coding agents, into installable skills. Drop them into any agent's skills folder and it will build demos the same way: output-first, single-file, obviously-capable, and demo-ready in one live run.

> **The one idea underneath all of it:** a demo is theatre with a technical core. It only has to work once, in front of one audience, and make one capability unmistakably obvious. Every skill serves that.

Distilled from ~100 recurring principles, clubbed into 8 dense master skills so the agent triggers on a few broad, precise `description`s instead of dozens of overlapping ones.

---

## Start here

Open **[`building-client-demos`](skills/building-client-demos/SKILL.md)** — the master orchestrator. It carries the one idea and sequences the other seven skills into a single workflow, from a vague client ask to a demo that lands. Each phase names the skill that runs it, so the agent loads the right one just-in-time.

## Install

Each skill is a folder with a `SKILL.md` (name + description frontmatter + the doctrine). Copy the folders into your skills directory:

```bash
# user-level (all projects):
cp -r skills/* ~/.claude/skills/

# or project-level:
cp -r skills/* /path/to/your/project/.claude/skills/
```

The agent picks up each skill from its `description` and invokes it when the situation matches. Nothing else to configure.

## How to use them

- **Hand this to a new team member.** Point them at `building-client-demos`, then let the individual skills fire as they work.
- **Let them trigger automatically.** Each `description` says *when* the skill applies; the agent loads it just-in-time.
- **Read them as a playbook.** Even without an agent, the 8 files are a complete written playbook for demo-building and AI-native delivery.

---

## The catalog — 9 master skills

| Skill | What it covers |
|---|---|
| ▶ **[building-client-demos](skills/building-client-demos/SKILL.md)** | Master orchestrator — the one idea and the full arc from ask to landed demo, sequencing the eight below. |
| **[demo-strategy-and-scope](skills/demo-strategy-and-scope/SKILL.md)** | What to build, how deep, and when it's done: demo-not-product, deadline-anchoring, speed-first, explore-broad-cut-fast, keep-it-small, the 3-minute test, build-to-demo-depth, avoiding crowded / bypassing hard problems, prototype-then-productionize. |
| **[research-and-propose](skills/research-and-propose/SKILL.md)** | Before building: research the client, its industry, and the leaders in the room; make the model use all its knowledge (research, design, domain) to propose a tailored demo and shape it — know-the-client, know-the-room, anchor-on-their-KPIs, propose-don't-ask. |
| **[presenting-and-storytelling](skills/presenting-and-storytelling/SKILL.md)** | Making a demo land: output-first, capability-obvious, one-click, self-explanatory, quantify, action-over-analysis, research-the-audience, choreograph, show-the-why, single-glance-insight, client-handoff-brief. |
| **[demo-build-craft](skills/demo-build-craft/SKILL.md)** | How to build it: single-file, frontend-first, standard stack, config-not-code, compress-everything, reproducible pipeline, stream-and-progress, animate-transitions, clean-code standards. |
| **[operating-the-agent](skills/operating-the-agent/SKILL.md)** | Steering coding agents: drive-hard, strip-bloat, keep-models-current, steer-don't-ask-how, improve-prompts-with-the-llm, multi-model bake-off, sandbox-and-verify, reliability-over-llm, token efficiency. |
| **[memory-and-improvement](skills/memory-and-improvement/SKILL.md)** | Compounding over time: session-memory (rules/learnings/mistakes/preferences), post-mortem-on-failure, decision-compression, workflow-to-skill, spec-to-requirements. |
| **[delivery-sharing-and-safety](skills/delivery-sharing-and-safety/SKILL.md)** | Shipping safely: shippable clone-and-run repo, deploy-free-and-secure, QA automation, log-your-prompts, demo-catalog, protect-client-ip. |
| **[ai-native-delivery](skills/ai-native-delivery/SKILL.md)** | Full engagements: the discover→solve→action→deploy→self-heal pipeline **and** the five-pillar compounding platform flywheel. |

---

*See [CREDITS.md](CREDITS.md) for provenance. The skills name no individuals, clients, or companies by design — safe to share widely.*
