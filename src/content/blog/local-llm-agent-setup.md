---
title: "My Local LLM Agentic Setup: Agentic Coding on 2× RTX 3090"
description: "A self-contained local agentic AI development setup running on 2× RTX 3090 — repo-contained Ollama, Pi and OpenCode harnesses, ECC skills, and an MCP server stack."
pubDate: 2026-12-05
updatedDate: 2026-12-20
heroImage: "/blogs/local-llm-agent-setup/local-llm-agent-setup.png"
tags: ["local-llm", "ollama", "ai-agents", "mcp", "gpu"]
categories: ["Tech"]
draft: false
---

I've been running fully local agentic coding setups for a while, and the pain was never the model — it was everything around it. Model downloads scattered across machines, system-wide services that fight with each other, MCP servers installed per project, and session state that vanishes when you switch machines.

So I consolidated the whole thing into a single self-contained repo: [my-local-agent-setup](https://github.com/anuradhawick/my-local-agent-setup). Everything — configs, launchers, MCP servers, sessions, and even the inference engine — lives inside it. Here's what the stack looks like and what actually works.

## Hardware: 2× RTX 3090 (NVLink, 48 GB VRAM)

The target hardware is two RTX 3090s bridged with NVLink, giving a combined 48 GB of VRAM. That's the number that matters most: with a 256K context, a 27B–35B model with a `q8_0` KV cache needs roughly 22–27 GB, so both models fit comfortably across the pair.

## Inference: repo-contained Ollama

Rather than relying on the system `ollama.service`, the repo ships its own user-level Ollama daemon under `./data/ollama-bin` with models stored under `./data/ollama/models`. Two big wins:

- **No sudo, no systemd conflicts.** It's just a binary in your repo, started via `just start`.
- **Reproducible.** The binary version (`v0.40.25`) is known, and `just upgrade-ollama` bumps it when you want.

I run two models at 256K context with Flash Attention and a `q8_0` KV cache:

| Model | Role | Size (disk) | VRAM @ 256K | Speed |
|---|---|---|---|---|
| `qwen4:35b-a3b` | Default agentic MoE coder (MTP, vision) | 36 GB | ~27 GB | ~140 tok/s |
| `qwen3.8:27b` | Lightweight dense coder | 17 GB | ~22 GB | ~126 tok/s |

Both fit across the NVLink-pooled 48 GB — you can swap them mid-session without a restart.

## Agent harnesses: Pi and OpenCode

I run two terminal agents against the same local models so neither is a dead end:

- **[Pi](https://pi.dev/)** (`@earendil-works/pi-coding-agent`) is my default. It's minimal, has built-in subagents (`scout`, `planner`, `worker`, `reviewer`) and workflow commands like `/implement`, `/scout-and-plan`, and `/implement-and-review`. I like that MCP exposure is explicit — servers are either `direct` (always in context) or `deferred` (available on demand), which matters a lot for moderate-context local models.
- **[OpenCode](https://opencode.ai/)** is the alternative TUI, wired to the exact same local models, skills, and MCP servers. Bonus: `just web` boots a web chat UI (localhost by default; pass `host="0.0.0.0"` to bind the LAN), so I can poke at the agent from my phone on the same LAN — OpenCode v2 fixes the login username to `opencode`, with the password coming from `OPENCODE_SERVER_PASSWORD` in `.env`.

On top of both sits the **[ECC](https://github.com/affaan-m/ecc)** operating layer — core profile plus curated TDD, review, and security skills — so both harnesses share the same behavioral rules instead of each accumulating their own.

## The MCP stack — and why CodeGraph is the star

This is the part I'd tell anyone starting with local models: **your context budget is the scarcest resource**. The MCP servers I run:

- **CodeGraph** ([colbymchenry/codegraph](https://github.com/colbymchenry/codegraph)) — a local AST & call-graph index. This is the one I keep as `direct` in Pi. With a 27B model, reading a 3,000-line file to find one function is a terrible trade; an index that answers "who calls `validateSession`?" in one tool call is the difference between working and not. You index a repo once (`just index /path/to/repo`) and the agent navigates by symbols instead of grepping blindly.
- **Context7** — up-to-date library/framework docs. Local models are trained on whatever they were trained on; this gets *current* API docs and examples.
- **DeepWiki** — live architecture and docs for any GitHub repo, which is how I onboard into unfamiliar code without burning my own context on exploration.
- **Fetch** — live web docs and release notes as markdown.
- **Web Search** — zero-key DuckDuckGo search via `duckduckgo-mcp-server`.
- **Browser** — `@playwright/mcp` driving system Chrome headless, for JS-heavy pages, clicking, screenshots, and QA-ing local apps.
- **Computer Use** — `computer-use-linux` driving the native Linux desktop (GNOME Wayland/X11): AT-SPI2 accessibility trees, bounded screenshots, window targeting, and mouse/keyboard input — for desktop apps a browser can't reach. `just computer-use-setup` wires up AT-SPI2 and window targeting without sudo.

Everything except CodeGraph is `deferred` in Pi: the model sees the tool exists and calls it when needed, instead of paying context for every tool description all the time.

## The day-to-day workflow

Everything is orchestrated by a [justfile](https://just.systems/), so the muscle memory is short:

```bash
just setup          # install repo-local tools, ECC core, verify MCP connections
just models         # start Ollama + pull both models (~55 GB total)
just index ./myapp  # build the CodeGraph AST index for a target repo
just pi ./myapp     # launch Pi (auto-starts Ollama; Ctrl+P switches models)
just monitor        # ECC Control Pane web UI, live-synced with Pi sessions
```

A few recipes I use more than I expected:

- `just verify` — end-to-end checks: GPU/NVLink, Ollama, tool-calling, MCP, CodeGraph. Run it once after any hardware or binary change.
- `just sessions` / `just export-session` — Pi sessions are JSONL files in `data/pi-sessions/`, and I can export one to an interactive HTML report. Great for reviewing what the agent actually did.
- `just gpu` — `nvtop` on the dual 3090s, watching both cards split the load.
- `just gpu-tuning` — optional persistence mode + 300W power cap on both cards (needs sudo).

Since those web UIs default to localhost, the repo also wires up Tailscale for access from anywhere: `just ts-setup` (one-time, sudo) enables Tailscale SSH, and `just ts-on` / `just ts-monitor-on` serve the OpenCode web UI and ECC Control Pane over private Tailnet HTTPS (`https://<host>.<tailnet>.ts.net`) — never via funnel, so access stays strictly inside my tailnet. `just pair-ts` prints a one-time pairing link + QR code for my phone and desktop.

One more addition since this post first ran: the repo now also carries [Rakazo](https://github.com/elie222/rakazo) — an open-source, self-hosted stack for running your own AI teammates with persistent memory, routines, and computer use — but that one deserves its own write-up, so I'll cover the setup in a future post.

## Where I'd go further

Two optional upgrades are wired in as scripts:

- **Strata** (`just strata`, ~120 GB disk) — swap the Ollama daemon for the [dual-3090 Strata stack](https://github.com/q8atnight/strata-dual-3090) to run 125B MoE models. Stop Ollama first so both GPUs are released.
- **Zagitta GPU unlock** (`just gpu-unlock`) — the well-known VRAM unlock mod, cloned and prepared on your system. I keep this as a deliberate, one-command opt-in rather than a surprise.

## Try it

The [repo is on GitHub](https://github.com/anuradhawick/my-local-agent-setup) with a full README, the justfile, all launcher scripts, and `.env.example` for swapping models, context length, or adding a `CONTEXT7_API_KEY`. It's honest about what it is: a self-contained, opinionated setup that works on 2× 3090s — I'd happily take PRs for other VRAM budgets.
