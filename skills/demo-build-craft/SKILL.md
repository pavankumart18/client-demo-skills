---
name: demo-build-craft
description: Use when architecting or writing the code for a web demo — choosing the file shape, stack, and structure; handling assets, config, streaming, animation, and code style. Covers single-file client-side demos, extreme compression, config-not-code, the standard reusable stack, reproducibility, progress/streaming, animated UI, and clean-code house rules.
---

# Demo Build Craft

Every technical choice serves the demo context: it must load on bad meeting-room Wi-Fi, clone-and-run in the call, and forward over email. So the default shape is **one self-contained client-side file**, everything compressed, domain knowledge in config and logic kept generic, output streaming, UI animated, and code short enough to read in a glance.

**The plays:** single-file · frontend-first · standard-stack · config-not-code · compress-everything · reproducible-pipeline · stream-and-progress · animate-transitions · clean-code

---

## Single-file demo
The default shape is one self-contained file: an `index.html` that runs on double-click, or a script runnable with one `uv run <raw-github-url>` command using inline dependencies — zero install. Embed assets (images, small binaries) as `data:` URIs so it stands alone. Keep the repo tiny: `index.html`, `config.js`, a data file, `README.md`, `LICENSE`, `prompts.md` — nothing else. Reuse code ~99% across pages.
> "Single index.html bundle. Ideally runnable without installation using uvx and a GitHub URL." — the team

## Frontend first
Default to a pure client-side app; a backend is "one of those rare exceptions." Call the LLM directly from the browser, let the user paste their key into localStorage, and run compute in-browser (Pyodide, WASM, DuckDB/SQLite, WebContainers). Ship a masked / row-level-secured dataset queried from a static host so each viewer reads only their own rows — no server. Add a proxy only for a genuine blocker (an unavoidable CORS/websocket case).
> "No backend. Why? Because I thought earlier we can't avoid it — I can now see a way to completely avoid it. All around the theme of simplification." — the team

## Use the standard stack
Reach for the team's small reusable client-side pieces instead of rebuilding plumbing: a **bootstrap LLM-provider** helper (base URL + key), an **async LLM streaming** helper, a **saveform** localStorage persistence helper, and a Supabase-style client for sessions/login and storing runs. Copy patterns from an existing working demo of the same shape rather than starting blank. Your time goes to the capability, not the boilerplate.
> "These typically constitute part of our standard demo stack — bootstrap LLM provider, async LLM streaming, saveform persistence." — the team

## Config, not code
Push everything domain-specific into `config.js` as (almost) pure data — prompts, schemas, labels, blueprints — and keep `script.js` completely generic. Adding a new capability should mean editing config only; if logic must change, keep it to 2-3 lines, not new functions per case. This is the scaffolding that lets you build a much larger, extensible codebase on top of what the agent produces.
> "script.js should not have anything analysis-specific. Everything should come from the user input. Tomorrow when I tell you to add modeling, you'll only need to update config.js." — the team

## Compress everything
Obsess over size — it's what makes demos load on bad Wi-Fi and forward over email. Images: ultra-compressed at high quality, small resolution fine (e.g. 320×320), ~**50 KB** each, always **AVIF or WebP**. Config: tiny, "30 lines, max 50," reads like data not a program. Repos: a handful of files, no committed data. Deleting code is always a win.
> "The images must be ultra-compressed, at high quality… keep it to 50 KB. Always use either AVIF or WebP." · "This YAML cannot be this complicated. Tiny meaning 30 lines. Max 50." — the team

## Reproducible pipeline
Once a demo works, make it reproducible (after it works, not before). Provide a clean run path — pasteable shell commands or a single `uv run <raw-url>` with inline deps. Commit the scripts and `index.html`; commit **no data** — not source, not intermediate, not derived — the scripts regenerate any intermediate data. Capture the prompts too (see [[delivery-sharing-and-safety]]).
> "No data committed in the repository. Not even intermediate data. If I run whatever scripts are required, it should be able to create any intermediate data." — the team

## Stream output and show progress
A demo should never look frozen. Stream LLM output token-by-token (real streaming), show a progress indicator for anything slow (model loading, Pyodide, batch runs), and surface errors with a **single top-level try/catch** — one global wrapper, not defensive try/catch at every stage. Perceived responsiveness is half the impression.
> "We definitely want it streaming the output. Show a progress indicator for any long computation. Always show error messages — but use a single top-level catch block." — the team

## Animate transitions
Demo UI should feel alive and real. Animate state changes smoothly (e.g. D3) so views morph rather than snap; use the "generating" effect of cards/arrows fanning out and filling in sequence; fit content to the viewport with no scrolling at any resolution; support **both light and dark themes**; use real photos and backgrounds over placeholder dots. A demo is presented as a real product, not a draft.
> "Convert this into a smooth transition using D3… the right side should animate instead of jump." · "The tree map should fit within the viewport without scrolling at any resolution." — the team

## Clean-code standards
House rules, banked in the agent's style file so they apply on every build (see [[memory-and-improvement]]): **short and readable above all** (tens of lines, not hundreds); **lowercase-with-hyphens** repo/file names; **fast modern tools** (`uv`, `oxlint` over eslint, `httpx` over requests, `typer` over argparse); **static typing**; clean typography (no em-dashes, event listeners not inline `onclick`); docs show examples, not architecture.
> "The code should be short and readable." · "In all repositories going forward only use lowercase with hyphens." — the team

---

**The through-line:** one small self-contained client-side file, domain in config and logic generic, everything compressed and animated — because the demo is a file you hand someone that has to just work when they double-click it.

**Sister skills:** [[building-client-demos]] · [[demo-strategy-and-scope]] · [[operating-the-agent]] · [[delivery-sharing-and-safety]]
