---
name: delivery-sharing-and-safety
description: Use when a demo needs to be packaged, shared, hosted, tested, or handed off — building a clone-and-run repo, deploying on free/secure hosting, QA-automating an app, logging prompts, cataloging a finished demo, and protecting client IP. The rules that let a fast, public, share-it-freely workflow stay allowed.
---

# Delivery, Sharing & Safety

A demo isn't done when it works on your machine — it's done when someone else can clone it and run it in the call, on free infrastructure, without leaking a single client name. This is the discipline that turns a one-off into a reusable asset and keeps the whole public workflow safe.

**The plays:** shippable-repo · deploy-free-and-secure · qa-automation · log-your-prompts · demo-catalog · protect-client-ip

---

## Shippable repo
"Demo-ready" means someone else can run it unaided, right now. Make it **clone-and-run** in the call itself — no hidden setup. Keep the file set minimal (`index.html`, `config.js`, data file, `README.md`, `LICENSE`, `prompts.md`), add a `.gitignore` that hides secrets and internal notes, and a README that shows examples not architecture. **Protect the live demo**: make changes on a branch, keep the presenter's version always working, merge later. On Windows add a `.gitattributes` marking binaries so CRLF conversion can't corrupt them.
> "You should just be able to point them to your GitHub repository and say clone it, run it — and in the call itself be able to run with it. It should be that clear." — the team
> **Example — the shippable repo:** `index.html · config.js · data.json · README.md · LICENSE · prompts.md` + a `.gitignore` hiding `.env *.key credentials.json token.json meeting.md data/`. Personal identity, neutral names — `git clone && open index.html` runs it in the call.

## Deploy free and secure
Free infrastructure only — no paid services, no custom domains. Deploy static front-ends to **GitHub Pages** (a private repo can still serve public Pages) or a free **Cloudflare** account for anything needing a worker. Prefer a **private repo** shared directly with whoever needs to clone it. Gate internal/sensitive demos behind access control (e.g. Cloudflare Access) and be careful what you put on Pages. Don't call it "live" until the owner has verified it serves the current build.
> "Create a private GitHub repo and share it with this one person so I can clone it and run it." · "The repo will be private, the pages public — but be careful what you put on Pages." — the team

## QA automation with Playwright agents
Once an app has real surface area, don't QA by hand. Run a three-agent workflow: a **planner** designs the test cases, an **explorer** exercises buttons/loading states/timeouts, a **generator** emits TypeScript specs, runs them, and produces a pass/fail report with screenshots. Let product owners handle data-dependent checks; let agents own the mechanical grind. For lighter cases, have the coding agent self-check in-browser via CDP (see [[operating-the-agent]]).
> "It launches three agents: a planner designs the test cases, an explorer tests button functionality and loading states, and a generator produces the TypeScript spec files — comprehensive testing without heavy manual effort." — the team

## Log your prompts
The prompts are part of the deliverable. Keep every agent prompt in a `prompts.md`, and capture full **prompt + response** conversations as formatted markdown — a README that reads exactly like the conversation, doubling as a reproducibility record and a "how it was built" story. Where it teaches something, turn it into an NYT-style narrative data story. Automate commits: `git diff` → generate a conventional-commit message → commit.
> "Keep a list of all the prompts you're giving the agent in one markdown file so I can glance at it." · "Create a readme with all your prompts and responses as markdown, formatted exactly like the conversation." — the team

## Demo catalog
Every finished demo goes into one shared, searchable index — name, one-line description, capability it demonstrates, context, live URL, repo link, date, who built it. Make "submit to the catalog" the final step of every task (~5 minutes at the end of standup). The team produces demos faster than anyone can remember them; an uncatalogued demo is a lost asset that gets rebuilt from scratch.
> "There is no shared, searchable index of what has been built, what it demonstrates, who built it, and where the code lives… Add 'submit to demo catalog' as the final step of every task." — the team

## Protect client and company IP
Demos live on public GitHub, so guard what goes in. **No client, company, or brand names** in repo names, code, or commits — use neutral role words ("the client," "the reviewer"). Commit and push only with your **personal** identity, never a work/org ID (a work-ID commit gets flagged as an IP leak and you'll be told to delete the repo). Commit **no data**. Never auto-read or send `.env`/secret files or modify env vars without explicit permission — prefer a deterministic hook to enforce it. Never hardcode or commit API keys.
> "Never ever commit with your work IDs — only use your personal IDs. And don't mention client or company names in any repository, or you'll be asked to delete it." — the team

---

**The through-line:** clone-and-run on free hosting, prompts and catalog captured, and zero client IP in any public repo. One work-ID commit or a leaked env file is a security incident — these rules are the price of the fast public workflow.

**Sister skills:** [[building-client-demos]] · [[demo-build-craft]] · [[presenting-and-storytelling]] · [[memory-and-improvement]]

---
_Provenance & half-life: distilled from the team's demo-building sessions (Nov 2025–Jul 2026). Last benchmarked 2026-08 — adherence 0.36 → 0.93 with skill (blind LLM grader, single sample — directional). The plays are durable, but any model / prompt / pricing specific decays fast — re-run the benchmark against the current model before trusting a number, and retire a rule the model already follows on its own._
