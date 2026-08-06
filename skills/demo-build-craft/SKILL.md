---
name: demo-build-craft
description: Use when architecting or writing the code for a web demo — choosing the file shape, stack, and structure; handling assets, config, streaming, animation, and code style. Covers single-file client-side demos, extreme compression, config-not-code, the standard reusable stack, reproducibility, progress/streaming, animated UI, and clean-code house rules.
---

# Demo Build Craft

Every technical choice serves one fact: the demo is a file someone double-clicks on bad meeting-room Wi-Fi and forwards over email. So the default is **one self-contained client-side file**, domain knowledge in config with the logic kept generic, output streaming, and the UI alive. Lead with the four rules below — they're the ones that actually change the build.

**The shape — every demo starts here:**
```html
<!doctype html><html><head><meta name="viewport" content="width=device-width,initial-scale=1">
<style>/* all CSS inline; light + dark */</style></head><body>
<div id="app"></div>
<script>
const CONFIG = { title:"…", examples:[…], prompt:"…", labels:{…} };  // ALL domain data lives here
async function run(ex){ try {                       // one top-level try/catch
    showProgress();                                 // never look frozen
    const out = await generate(ex);                 // generic — reads only its argument + CONFIG
    animateIn(render(out));                          // morph, don't snap
} catch(e){ showError(e); } }
// render/generate/animateIn stay 100% domain-free — a new domain edits CONFIG only.
</script></body></html>
```

---

## 1 · One file, inline everything, no CDN
The deliverable is a single `index.html` that runs on double-click — or one `uv run <raw-url>` with inline deps. Zero install, no backend (a backend is "one of those rare exceptions"), no CDN `<script>`/`<link>` — **inline the CSS, the JS, and the assets** (images/data as `data:` URIs) so the file stands alone. Call the LLM straight from the browser; run compute in-browser (Pyodide, WASM, DuckDB). This is the single highest-value rule: a CDN that won't load on bad Wi-Fi is a blank screen in the room.
> "Single index.html bundle. Ideally runnable without installation using uvx and a GitHub URL." · "No backend — I can now see a way to completely avoid it." — the team

## 2 · Config, not code
Push everything domain-specific — prompts, schemas, labels, data — into a `CONFIG` object at the top as (almost) pure data, and keep the logic below it **completely generic**. The real test: adding a new domain must mean editing `CONFIG` only; if logic must change, 2–3 lines, not new functions per case. Naming a `CONFIG` object isn't enough — the logic underneath has to actually be domain-free.
> "script.js should not have anything analysis-specific. Tomorrow when I add modeling, you'll only update config.js." — the team

## 3 · Never look frozen — progress + one top-level try/catch
A demo must never appear stuck. Stream LLM output token-by-token, show a progress indicator for anything slow (model load, Pyodide, batch runs), and wrap the whole thing in **a single top-level try/catch** — one global handler, not defensive try/catch at every step. Make this explicit and early; it's the rule agents skip most.
> "We definitely want it streaming. Show a progress indicator for any long computation. Always show errors — but use a single top-level catch block." — the team

## 4 · Feel real — animate, fit the viewport, both themes
Demo UI should feel like a product, not a draft. Animate state changes so views morph rather than snap (the "cards fanning out and filling in" reads as *something is happening*), fit content to the viewport with **no scrolling at any resolution**, support **light and dark**, and use real photos over placeholder dots.
> "Convert this into a smooth transition — the right side should animate instead of jump." · "It should fit within the viewport without scrolling at any resolution." — the team

---

## Also — banked, not foregrounded
These matter but shouldn't crowd the four rules above. Put the durable ones in the agent's style file (see [[memory-and-improvement]]) so they apply on every build without spending prompt space:
- **Standard reusable stack** — copy from a working demo of the same shape: a bootstrap LLM-provider helper, an async streaming helper, a saveform localStorage helper, a Supabase-style client for sessions.
- **Compress** — images ultra-compressed, ~50 KB, AVIF/WebP; config tiny ("30 lines, max 50"); deleting code is a win.
- **Reproducible** (after it works, not before) — commit the scripts and `index.html`, commit **no data**; scripts regenerate any intermediate data. Capture the prompts (see [[delivery-sharing-and-safety]]).
- **Clean-code house rules** — short and readable (tens of lines), lowercase-with-hyphens names, fast modern tools (`uv`, `oxlint`, `httpx`, `typer`), static typing, event listeners not inline `onclick`.

---

**The through-line:** one small self-contained client-side file, domain in config and logic generic, everything alive — because the demo is a file you hand someone that has to just work when they double-click it.

**Sister skills:** [[building-client-demos]] · [[demo-strategy-and-scope]] · [[operating-the-agent]] · [[delivery-sharing-and-safety]]

---
_Provenance & half-life: distilled from the team's demo-building sessions (Nov 2025–Jul 2026). Last benchmarked 2026-08 — build ablation, 3 samples × 2 judge models: composite 0.51 (no skill) → 0.73 (this skill), ~3–5σ; judges 2.5 → 7.1/10. The plays are durable, but any model / prompt / pricing specific decays fast — re-run the benchmark against the current model before trusting a number, and retire a rule the model already follows on its own._
