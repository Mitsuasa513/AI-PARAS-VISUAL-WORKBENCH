---
name: local-ai-workbench
description: >
  Launch and operate the Local AI Workbench - a zero-dependency, browser-based
  monitoring dashboard for local GPU utilisation, token generation speed
  (vLLM / llama.cpp / LM Studio / Strata / Maya), power draw, CPU, memory and daily token
  totals.
  Use when the user asks to start, open, or configure the AI workbench,
  GPU monitor, or local inference dashboard. Handles Node.js detection and
  installation automatically.
metadata:
  short-description: Local AI Workbench monitor
---

# Local AI Workbench

A self-contained Node.js local monitoring dashboard. It displays:

- GPU name, utilisation, memory, temperature, power draw, fan speed, P-state
  (via `nvidia-smi`; falls back to demo data if unavailable)
- Token generation and prompt speed (vLLM `:8080`, Maya `:8083`, llama.cpp `:8089` or LM Studio `:1234`)
- Maya model discovery through `/v1/models`, including Inkling 2 models
- Multi-thread and multi-client usage for Maya, Strata, llama.cpp, vLLM and
  LM Studio. Up to 3 inference slots are displayed; per-slot context, input
  and output are shown when the backend exposes them
- Per-task average **and peak** tok/s for both generation and prompt speed. The
  two share one window (they reset together when the model changes or a new
  task starts), so the peak can be read directly against the average.
- Per-task and daily cumulative token counts (LM Studio server logs, or the
  llama.cpp / Strata cumulative counters)
- Host CPU, disk, and memory (Windows: `typeperf`; other OS: Node `os` module)
- Five visual skins: Native Console, Cyberpunk, Apple, Scroll, Emerald Garden
- Bilingual UI: every skin has a 简体中文 / English dropdown in its top bar
  (the choice is remembered in `localStorage`; static labels and the live
  values written by the page scripts are both translated)

The server binds to `127.0.0.1` only and never sends data off-machine.

## Prerequisites

- Node.js >= 18 (auto-installed by the start scripts if missing)
- Optional: NVIDIA driver (`nvidia-smi`), llama.cpp server, or LM Studio server
  for real inference metrics; without these the dashboard shows demo/placeholder
  values and marks the data source accordingly.
- Optional: Strata (`strata serve`, default `:8081`) is detected automatically
  on the llama.cpp port and shown as its own backend.
- Optional: vLLM and compatible forks are detected through `/v1/models` and
  Prometheus `/metrics`. The default URL is `http://127.0.0.1:8080`.
- Optional: Maya is detected through `/v1/status`, `/v1/models`, `/metrics` and
  `/slots`. The default URL is `http://127.0.0.1:8083`.

## Quick Start

### Windows

```bat
scripts\start.bat
```

Or manually:

```bat
cd <skill-root>
node server.js
```

### macOS / Linux

```bash
bash scripts/start.sh
```

Then open <http://127.0.0.1:4173> in a browser.

## Configuration (environment variables)

| Variable      | Default                    | Description                                    |
|---------------|----------------------------|------------------------------------------------|
| `PORT`        | `4173`                     | HTTP port for the dashboard                    |
| `VLLM_URL`    | `http://127.0.0.1:8080`   | vLLM/OpenAI-compatible server URL              |
| `VLLM_API_KEY`| empty                      | Bearer token for protected vLLM endpoints      |
| `MAYA_URL`    | `http://127.0.0.1:8083`   | Maya server URL                                |
| `LLAMA_URL`   | `http://127.0.0.1:8089`   | llama.cpp server URL (also used to spot Strata) |
| `LLAMA_API_KEY` | empty                   | Bearer token for llama.cpp servers started with `--api-key` (Qwen4); falls back to `STRATA_API_KEY`, then `~/.config/qwen4/api-key` on loopback |
| `LMSTUDIO_URL`| `http://127.0.0.1:1234`   | LM Studio server URL                           |
| `STRATA_URL`  | `http://127.0.0.1:8081`   | Strata server URL, only needed on its own port |

## Data Source Priority

1. `nvidia-smi` for GPU metrics
2. LM Studio `server-logs/YYYY-MM/*.log` for token stats (preferred)
3. LM Studio `conversations/*.conversation.json` (fallback)
4. Maya `/v1/models`, `/v1/status`, `/metrics` and `/slots` (active model,
   context, 1–3 thread/client usage, totals)
5. Strata `/v1/status`, `/metrics` and `/slots` (model, speed, hardware, totals
   and per-slot concurrency where available)
6. vLLM `/v1/models` + `/metrics` (model, running/waiting requests, context,
   throughput, KV usage, totals)
7. llama.cpp `/props`, `/metrics` or `/slots` (slot count, active/queued
   requests and token deltas)
8. LM Studio `/api/v1/models`, `/props` or `/slots`, server logs and
   conversations (parallel configuration, active client requests and totals)
9. Demo data (clearly labelled) when no real source is reachable

## Notes

- The dashboard does **not** require internet access at runtime.
- `ensure-node.sh` / `ensure-node.bat` detect and install Node.js via
  `winget`, `choco`, `scoop`, `brew`, `apt`, `dnf`, or `pacman`.
- To change the skin, navigate to `/cyberpunk.html`, `/apple.html`, or
  `/scroll.html`, or `/oz.html`, or use the skin selector in the top bar of
  any page.
- Daily totals: LM Studio is read from its own server logs; llama.cpp and
  Strata, vLLM and Maya have no per-day log, so the server differences their cumulative
  counters into `.daily-tokens.json` (local date, resets at midnight). For
  llama.cpp the `/metrics` counters are exact but need `--metrics`; the
  `/slots` fallback can miss a request that starts and ends between two polls.
- The Backend Settings trigger lives in the top toolbar next to Refresh; it falls
  back to the floating bottom-right pill if a skin has no toolbar.
- llama.cpp is auto-discovered: if the configured URL is dead, :8082 and :8089 are
  probed (skipping ports reserved by vLLM / Strata / Maya / LM Studio), so the
  Qwen4 launcher on :8082 is picked up without any configuration.
- Model profiles enrich the inference card for models the engine does not fully
  describe (currently Qwen4: family, hybrid-attention architecture, MoE 35B-A3B,
  vision, MTP speculative decoding).
- Multi-thread detail uses per-slot token fields when any backend exposes
  them. If a backend exposes only aggregate live values, the panel still counts
  configured slots, active requests and queued clients (up to 3) and labels
  missing per-thread values instead of inventing them.
