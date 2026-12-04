# Local AI Workbench / （老板视察喜欢的）本地AI工作台

Zero-dependency, browser-based local monitoring dashboard for GPU, token
generation speed (vLLM / llama.cpp / LM Studio / Strata / Maya), power, CPU,
memory, and daily token totals.

零依赖的本地监控面板，基于浏览器运行，实时显示 GPU 状态、token 生成速度（vLLM / llama.cpp / LM Studio / Strata / Maya）、功耗、CPU、内存以及每日 token 总量。

## 20261204更新🪐
- 「后端设置」按钮从右下角悬浮胶囊移进顶栏，紧挨刷新按钮；五套皮肤通用，浅色皮肤自动继承工具栏配色；
- llama.cpp 接入补全：支持 `--api-key`（`LLAMA_API_KEY`，或复用 `STRATA_API_KEY`，回环地址会自动读取 `~/.config/qwen4/api-key`）；配置端口探不到时自动探测 :8082 / :8089，Qwen4 启动器开箱即连；
- 🪐新增 Qwen4 模型档案：识别 `Qwen4-*` 模型名，补全架构（混合注意力）、量化档（Q4_K_XL / Q6_K_XL）、MoE 35B-A3B、视觉与 MTP 投机解码标签；
- 推理信息卡新增模型标签行（家族 / MoE / 视觉 / 投机解码 / 端口自动发现）；引擎未上报专家数时，专家数一格显示 MoE 总参 / 激活参。

## 20261204 Update
- The Backend Settings button moved from the floating bottom-right pill into the top toolbar, right next to Refresh — all five skins, with theme-aware colors on light skins.
- llama.cpp integration completed: supports `--api-key` (`LLAMA_API_KEY`, reusing `STRATA_API_KEY`, or auto-reading `~/.config/qwen4/api-key` on loopback). When the configured port is dead it auto-probes :8082 and :8089, so the Qwen4 launcher works out of the box.
- 🪐Added a Qwen4 model profile: recognizes `Qwen4-*` model ids and fills in architecture (hybrid attention), quantization (Q4_K_XL / Q6_K_XL), MoE 35B-A3B, vision and MTP speculative-decoding tags.
- The inference card now shows model tag chips (family / MoE / vision / speculative / auto-discovered port); the expert field falls back to MoE total/active params when the engine reports none.

## 20261202更新
- Maya 增加通用模型识别，支持 `inkling-2-mini` 等模型，不再把 Maya 模型固定识别为 DeepSeek；
- 面板现在会读取 Maya 的模型列表、当前模型、上下文、量化、视觉能力、Maya 版本和累计用量；
- Maya、Strata、llama.cpp、vLLM 和 LM Studio 统一识别线程/并发槽位，不再只支持 Maya；
- 1–3 路并发时，当前推理实例会标注 `【2线程】` 或 `【3线程】`；多客户端同时访问或排队时，也按最多 3 路计入；
- 上下文占用、会话输入与输出会按线程 `T1 / T2 / T3` 分开显示；后端提供逐槽数据时直接显示每路明细，只提供聚合值时保留线程状态，不伪造数字；
- 会话用量卡每个线程的合计 TOKEN 放大并居中显示，输入、输出数字同步加大，整体布局不变；
- Maya 默认地址调整为 `http://127.0.0.1:8083`，也可在后端设置里直接修改并测试连接。

## 20261202 Update
- Added generic Maya model discovery, including `inkling-2-mini`, instead of assuming a DeepSeek model.
- Reads Maya model lists, active model, context, quantization, vision support, Maya version, and cumulative usage.
- Thread and concurrency-slot discovery now works for Maya, Strata, llama.cpp, vLLM, and LM Studio—not only Maya.
- With 1–3 parallel requests, the current instance is labelled `[2 threads]` or `[3 threads]`. Simultaneous client access and queued requests also count toward the maximum of 3 displayed slots.
- Context use, session input, and session output are split across `T1 / T2 / T3`. Per-slot values are shown when the backend provides them; aggregate-only values never become fake per-thread numbers.
- Each thread's total token count is larger and centered, with larger input/output values, while the overall layout remains unchanged.
- Maya now defaults to `http://127.0.0.1:8083` and remains configurable through Backend Settings.

## 20261109更新
- 增加安全措施，防止未经授权的API-KEY获取；
- 新增了vLLM的后端接入；
- 没有啥BUG需要修复（欢迎提交）。

## 20261109 Update
- Added security measures to prevent unauthorized access to API keys.
- Added vLLM backend integration.
- No bugs need fixing (bug reports are welcome).

## 20261105更新
- NEW！更新全新的皮肤界面，现在可以自由缩放而不需要滚动，一页就能显示所有信息！（见下图）🐳
- 新增了MAYA的后端接入；
- 没有啥BUG需要修复（欢迎提交）。

## 20261105 Update
- NEW! Updated all skin interfaces: they now scale freely without scrolling, displaying all information on a single page!(SEE EXAMPLE BELOW) 🐳
- Added MAYA backend integration.
- No bugs needed fixing (bug reports are welcome).

## 20261009更新
- 推理面板加了「峰值」：生成速度和预填充速度除了平均，还会显示本次任务跑到的最高值（和平均同一个统计窗口，换模型或开新任务时一起清零），方便看性能上限；
- 修了个隐蔽的 BUG：切到英文再切回简体中文，界面文字现在能完整还原（之前会残留英文）；
- BUG修复。

## 20261009 Update

- Added a **peak** number next to the average for both generation and prompt speed. Same window as the average (they reset together when the model changes or a new task starts), so you can read the ceiling against the mean — handy when tuning.
- Fixed a sneaky one: switching back to 简体中文 now restores the whole UI (it used to stay English).
- Bug fixes.

## 20261007更新
- 加入了绿野仙踪皮肤，更护老板眼；
- 加入了最近大火大热的Strata后端接入（它有Monitor，但老板需要看中文的时候可以看这个😃）；
- BUG修复。

## 20261007 Update

- Added the **Wizard of Oz** skin — easier on the boss's eyes.
- Added integration with **Strata**, the backend that's been all the rage lately. (It has a Monitor, but when the LAOBAN(boss) needs to read things in Chinese, this one does the trick 😃)
- Bug fixes.

## Requirements / 环境要求

- **Node.js >= 18** – auto-installed by `scripts/start.bat` (Windows) or
  `scripts/start.sh` (macOS/Linux) if not already present.
- Optional: NVIDIA GPU + driver, llama.cpp server, or LM Studio server for
  real inference data.

  Node.js >= 18 – 若未安装，scripts/start.bat（Windows）或 scripts/start.sh（macOS/Linux）会自动安装。
可选：NVIDIA GPU + 驱动、llama.cpp 服务或 LM Studio 服务，用于获取真实推理数据。

## Install / 安装

- Simply tell your Agent I want this and copy link to it.
- 跟你的AI粘贴链接说，我要这个.

## Start / 启动方式

### Windows

```bat
scripts\start.bat
```

### macOS / Linux

```bash
bash scripts/start.sh
```

### OR ASK YOUR AI TO STARTUP IS OK / 或者问你的AI怎么启动也是可以的哦

Open <http://127.0.0.1:4173> after startup. 启动浏览器输入地址即可启动工作台。

## Skins / 皮肤

本工作台提供了5套皮肤 / 5 SKINS OFFERED IN THIS WORKBENCH

| Skin            | EFFECT                   |
|-----------------|-----------------------|
| Native Console  | ![NEXUS v2.0.1 Native Console](screenshots/v2.2.0/01-native-console.png) |
| Neon Matrix     | ![NEXUS v2.0.1 Neon Matrix](screenshots/v2.2.0/02-neon-matrix.png) |
| Minimal Native  | ![NEXUS v2.0.1 Minimal Native](screenshots/v2.2.0/03-minimal-native.png) |
| Cloud Scroll    | ![NEXUS v2.0.1 Cloud Scroll](screenshots/v2.2.0/04-cloud-scroll.png) |
| Emerald Garden  | ![NEXUS v2.0.1 Emerald Garden](screenshots/v2.2.0/05-emerald-garden.png) |

## Environment Variables / 环境变量

| Variable       | Default                  |
|----------------|--------------------------|
| `PORT`         | `4173`                   |
| `VLLM_URL`     | `http://127.0.0.1:8080` |
| `STRATA_URL`   | `http://127.0.0.1:8081` |
| `MAYA_URL`     | `http://127.0.0.1:8083` |
| `LLAMA_URL`    | `http://127.0.0.1:8089` |
| `LMSTUDIO_URL` | `http://127.0.0.1:1234` |

## Data Sources (priority order) / 数据来源

1. `nvidia-smi` – GPU name, utilisation, memory, temp, power, fan, P-state
2. LM Studio `server-logs/` – per-request prompt/eval tokens, daily totals
3. LM Studio `conversations/` – fallback per-conversation stats
4. Maya `/v1/models`, `/v1/status`, `/metrics`, `/slots` – models, context, tokens and 1–3 thread details
5. Strata `/v1/status` + `/metrics` – model, speed, hardware and daily counters
6. vLLM `/v1/models` + `/metrics` – model, throughput, KV usage and daily counters
7. llama.cpp `/metrics` or `/slots` – prompt & generation tok/s
8. Demo data – clearly labelled when no real source is reachable

The server binds to `127.0.0.1` only. No data leaves the local machine.
