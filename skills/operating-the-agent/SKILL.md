---
name: operating-the-agent
description: Use when steering a coding agent to produce high-quality output — hitting a hard task, reviewing agent-generated code, choosing a model, decoding a vague brief, improving prompts, comparing models, running/verifying agent code, or controlling token cost. The team's core skill: driving agents well, not writing code by hand.
---

# Operating the Agent

The primary skill is **steering coding agents**, not hand-writing code. Agents default to minimizing effort and pile on defensive bloat, pick stale models, and hallucinate numbers — your value is judgment and pressure: push them past "good enough," strip the cruft, keep models current, make them self-verify, and reserve the LLM for what genuinely needs judgment.

**The plays:** drive-hard · strip-bloat · keep-models-current · steer-dont-ask-how · improve-prompts-with-the-llm · multi-model-bakeoff · sandbox-and-verify · reliability-over-llm · token-efficiency

---

## Drive the agent to death
Agents try to give up midway — doing *less* work, or *easy/low-quality* work. Counter both: make it finish, and raise the standard ("that's not good enough, do it properly"). Crank reasoning effort for hard tasks (e.g. Codex on xHigh). When it truly stalls, switch agents or restart rather than hand-coding around it.
> "Drive it to death. The agent will try and give up midway. Put it in xHigh… What I mean by 'give up' is it'll try to do less work, or low-quality easy work. Raise the standards." — the team

## Strip the agent's bloat
Agents code like a defensive junior: try/except at every step, guardrails, unnecessary data classes, elaborate options, "just in case" branches. For a demo, cut it — target the smallest readable version (300→100 lines is normal), keeping exactly one global error handler. And don't *patch* a bad starting point: restart. Modifying an LLM's mess is slower than regenerating from a clean prompt.
> "200 lines? That is crazy. All this data-class stuff is rubbish. I'd abandon this and tell it to almost start from scratch." — the team

## Keep models current
Agents default to old models because they were trained on old data — always override. Never ship below frontier-minus-one; use the strongest model for hard reasoning/UI and a cheap-fast model for high-volume or latency-sensitive calls. Keep a maintained "current best model for X" note and update it as models release. Explicitly set the model; never accept whatever the agent wrote.
> "Never ever use anything less than [current] anymore. The LLM will write the old model because it's been trained on old data." — the team

## Steer, don't ask how
The meta-skill: you're told *what* to build, not *how* — use the agent to figure out the how. When you don't know the path, have it research and propose one ("think like an expert, generate the approach, run with it"). Learn the domain from the agent, not the reviewer. Decode a vague brief by pasting it and asking "what does this person actually want?" Just start building — don't stall waiting for a method.
> "Have it think like an expert, see what an expert's critique would be, and have it generate prompts… I'm not giving you any hints about what to do." — the team

## Improve prompts with the LLM itself
The model knows why it failed better than you do. **Before:** ask how you should prompt it for this task. **After an error:** ask "how should I prompt you next time so you don't make these mistakes?" and bank the winners in a prompts file the agent reads (~2 of 3 suggestions are keepers). Plan for tasks you want right first time; show a screenshot/drawing of the target UI; meta-prompt before expensive runs.
> "One, I ask an LLM how I should prompt. Two, after I get an output, I tell it what errors it made and ask how I can prompt so it doesn't make these errors." — the team
> **Example — the after-error meta-prompt:** "Here's the task and your last output. Name the 3 mistakes you made, and rewrite my prompt so you won't repeat them next time." → bank the keeper in `prompts.md`.

## Multi-model bake-off
When quality matters, don't bet on one model. Fire the identical prompt at several chat models and coding agents (Claude Code, Codex, open-code…) in parallel, each writing to its own file/link, then judge and keep the best. Record *which model won this task type* and feed it into your "best model for X" reference. Models shift with every release — the bake-off gets the best output now and builds durable knowledge.
> "I run multiple runs and compare… In this case Gemini did the best, followed by [next]. I document that for prompt optimization." — the team

## Sandbox and self-verify
Let the agent run freely, but safely, and make it check its own work. Run agents in a Docker container so reckless code can't damage your machine. Have the agent self-check before reporting done — load the page via CDP, read console errors, take screenshots, and fix. Build deterministic verification environments (chess/Stockfish-style) where the model can objectively check its own output.
> "I use open-code — if it writes crazy code, I don't want it messing up my machine, so it runs in a Docker container." · "Use CDP to load the page and check for console errors, screenshots, and fix them." — the team

## Reliability over LLM
Reserve the model for what genuinely needs judgment; where deterministic code gives a reliable result, use code — cheaper, faster, no hallucination. This matters most for **numbers**: have the LLM *write code* to compute figures, never compute them in-prose. Convert deterministically where you can (markdown → slide, not an LLM call). Pick stacks the agent is reliable in (Python over PowerShell; run in WSL/Linux).
> "Change the mechanism — the conversion to the slide should be deterministic, without using an LLM." · "LLMs are very likely to make numerical mistakes — make it write code to resolve the discrepancies." — the team

## Token and cost efficiency
Agent budgets are a real constraint — the model that can't run doesn't demo. Set explicit token budgets, precreate scripts as tools the agent orchestrates, and compress tool output (token-efficient wrappers on `git diff`/`grep` can save 50%+). Reuse an existing browser LLM subscription via CDP as a CLI — no extra API key or cost — and surface running cost in the UI.
> "Using RTK, prefix a command and it gives an agent-friendly, token-efficient version… net-net it's saved me about 50% of tokens in the last week." — the team

---

**The through-line:** the scarce skill now is steering an agent toward a specific output when you don't know the path — push it hard, keep it honest with code and sandboxes, and bank what you learn so it fights harder next time.

**Sister skills:** [[building-client-demos]] · [[demo-build-craft]] · [[memory-and-improvement]] · [[demo-strategy-and-scope]]

---
_Provenance & half-life: distilled from the team's demo-building sessions (Nov 2025–Jul 2026). Last benchmarked 2026-08 — adherence 0.14 → 0.61 with skill (blind LLM grader, single sample — directional). The plays are durable, but any model / prompt / pricing specific decays fast — re-run the benchmark against the current model before trusting a number, and retire a rule the model already follows on its own._
