# Team Plov — Open-Source, Competitive & Partner Intelligence Report

**Prepared:** Saturday, 28 Nov 2026 · **Event:** Big Berlin Hack 2026 (The Delta Campus, Berlin)  
**Scope:** Live web verification + synthesis of team research (`Plov-hack/findings`, `Plov-hack/plov`, `research/plov10/`, `research/plov_review/`). All GitHub repos, licenses, arXiv papers, and late-2026 SDK details were verified on 28 Nov 2026; anything requiring an on-site check is flagged **[VERIFY]**.

---

## 1. Executive Takeaway: Where Plov Clearly Stands Out

After scouting every major category — macOS cursor buddies, notch pets, AXUIElement computer-use agents, small-model routers, and offline mesh/relay tools — **four crowded neighbourhoods surround one wide-open white space**:

1. **Cursor companions (`HeyClicky`, `Highlight AI`, `Cluely`)** are **cloud-dependent screenshot streamers** (2–7 s/step, streaming private pixels to remote GPUs). None runs a distilled local model over native `AXUIElement` trees with zero Screen Recording permission.
2. **Notch pets & agent monitors (`Coucou`, `CodeIsland`, `Vibe Island`, `Notchi`)** are **passive status/approval surfaces for coding CLIs** (Claude Code, Cursor, Codex). They are not general desktop agents, and none executes offline across arbitrary macOS apps.
3. **AXUIElement macOS agents (`Fazm`, `Vercel agent-desktop`, `Peekaboo`, `Cua`)** prove AX-tree execution is 10–100× faster than screenshots, **but** rely on cloud frontier LLMs by default, lack a cursor-anchored spatial HUD, and have **no fine-tuned in-weight defense against AX Indirect Prompt Injection (IPI)**.
4. **Platform hybrids (`Apple Siri AI 2026`, `Gemini Nano`) & local LLM apps (`Ollama`, `LM Studio`, `Jan`)** either fall back directly to the cloud (requiring developer-built App Intents, 12 GB+ RAM for heavy local tiers, and US-hosted Private Cloud Compute rejected under §203 StGB) or stay trapped offline with no peer relay or store-and-forward queue. Meanwhile, **mesh/relay AI (`Meshtastic` bots, `Bitchat`)** either require extra LoRa radios or only do chat.

**Plov's Defensible White Space:**  
The **first blind-by-design (`Screen Recording: OFF`), sub-400 ms local macOS Accessibility spatial nervous system** powered by a **single Distil-fine-tuned ≤2B multi-turn tool-calling model** where **Un-Docking Plovik** (a) physically rappels out of the MacBook notch onto live `AXFrame` controls with **Wi-Fi physically OFF**, (b) neutralizes **AX-tree indirect prompt injections** in-weight and physically body-blocks irreversible buttons, and (c) embodies Distil Labs' own *"train the small model to know when to defer"* pattern — stripping all local PII to defer live-world fact checks via an **encrypted ~0.9 KB blind peer relay** (or an orbiting amber grain queued cleanly in the notch) when no direct internet exists.

---

## 2. Reusable Open-Source Repositories (Sorted by License Safety)

> **Hackathon Rule:** Big Berlin Hack requires a **newly built** project. Use MIT/Apache-2.0 repos strictly as **dependencies or documented architectural patterns**, keep a `THIRD_PARTY_NOTICES.md`, and add a *"Built Here vs. Reused"* table in `README.md`.

### A. Tier-1 Safe Building Blocks (MIT / Apache-2.0)

| Repo | URL | Stars (Approx.) | Lang | License | What Plov Can Reuse | Notes / Caveats |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Clicky** *(by Farza)* | https://github.com/farzaa/clicky | ~7.8k–8.1k | Swift | **MIT** | Non-activating transparent `NSPanel` buddy, `.screenSaver` click-through overlay, `CGEvent` global hotkeys. | Original streams `ScreenCaptureKit` screenshots to Cloudflare/Anthropic/ElevenLabs; commercial `HeyClicky` is closed-source. *(Already cleanly re-implemented in `Plov-hack/plov/app/`.)* |
| **BorderBeamKit / Libraries.dev** | https://libraries.dev/beam (`Jakubantalik/Libraries.dev`) | ~5.2k | Swift / React | **MIT** | Glowing animated window/element beams. | Keep max 2 active beams (window + target `AXFrame`) so Metal stays free for `llama-server`. `Plov-hack/plov/app/Sources/PlovApp/BorderBeamView.swift` already implements a 60 fps shader-free fallback. |
| **DynamicNotchKit** | https://github.com/mrkai77/DynamicNotchKit | ~450–480 | Swift (SPM) | **MIT** | Drop-in SwiftUI MacBook notch container + automatic `.floating` pill on non-notch screens. | UI shell only; ideal for docking **Plovik** + `NPP/0.1` permission cards into the notch natively inside `PlovApp`. |
| **NotchDrop** | https://github.com/Lakr233/NotchDrop | ~2.1k | Swift | **MIT** | Compact `NotchWindowController` geometry & hover/expand gesture physics. | Add `NSApplication.didChangeScreenParametersNotification` observer for display changes. |
| **Coucou** | https://github.com/Louis-CFM/coucou | ~7.5k | Swift / Tauri | **MIT (code)** | Procedural SwiftUI `Canvas` + `TimelineView` 60 fps notch mascot pattern, fail-open IPC, Allow/Deny approval UX. | **[ASSET TRAP]** Name, "Mochi" mascot art, icon, and sounds are **All Rights Reserved** — borrow code patterns only, never assets. |
| **CodeIsland** | https://github.com/wxtsky/CodeIsland | ~2.3k–2.6k | Swift | **MIT** | Notch approval cards, session state badges, Unix-socket bridge patterns. | Passive monitor for coding CLIs only. |
| **Notchi** | https://github.com/cyrus-cai/notchi | ~40 | Swift | **MIT** | Minimalist notch state animations & auto-mute when focused. | *(Distinct from `sk-ruban/notchi`, which is GPL-3.0 — check exact repo URL before reading!)* |
| **Vercel `agent-desktop`** | https://github.com/vercel-labs/agent-desktop | ~27.2k | Rust + Swift/C | **Apache-2.0** | Best-in-class compact AX-tree serializer returning short element `refs` + headless action dispatch without stealing cursor focus. | Reference for Plov's `AX-Compact v2` serializer (`engine/ax_helper.swift` is already native Swift). |
| **Fazm** | https://github.com/mediar-ai/fazm *(also `m13v/fazm`)* | ~3.2k | Swift / TS | **MIT** | AXUIElement-first macOS desktop agent (<100 ms action speed), AX state diffing. | Cloud LLMs by default; validates AX-first latency claims. |
| **Peekaboo** | https://github.com/steipete/Peekaboo | ~2.6k–5.5k+ | Swift / TS | **MIT** | Native Swift AXUIElement inspection + GUI automation patterns. | Ignore its Screen Recording paths to preserve Plov's blind-by-design guarantee. |
| **AXorcist** | https://github.com/openclaw/AXorcist *(ex-`steipete`)* | ~334 | Swift | **MIT [VERIFY]** | Type-safe Swift `AXUIElement` wrapper with chainable fuzzy queries. | Moved to `openclaw` org — verify root `LICENSE` file before vendoring. |
| **Ghost OS** | https://github.com/ghostwright/ghost-os | ~2.0k | Swift | **MIT** | AX-first macOS MCP server over `AXorcist` + replayable JSON workflow "recipes". | MCP backend for external coding CLIs; no standalone cursor/notch companion or distilled local AX/IPI/deferral model. |
| **MacosUseSDK** | https://github.com/mediar-ai/MacosUseSDK | ~206 | Swift | **MIT** | Low-level Swift AX traversal & delta diffing. | Use **this** (MIT), **NOT** `mcp-server-macos-use` (no LICENSE file). |
| **Cua (`trycua/cua`)** | https://github.com/trycua/cua | ~31k–33k | Rust / Python | **MIT** | Native macOS AX driver & OSWorld evaluation harnesses. | Heavy full suite; reference patterns only. |
| **Desktop Pilot (`desktop-mcp`)** | https://github.com/ForrestKim42/desktop-mcp | ~100–300 | Swift | **MIT** | Zero-screenshot path-based AX grammar (`App/Element/Action`). | Verify Chromium/Electron `AXManualAccessibility` flag. |
| **llama.cpp (`llama-server`)** | https://github.com/ggml-org/llama.cpp | ~80k+ | C++ / Python | **MIT** | Local Metal GGUF inference, `--jinja`, `response_format` JSON schema, GBNF, `--lora`, `--offline`. | Shallow-clone matching tag (e.g. `b11669`) for `convert_hf_to_gguf.py` & `convert_lora_to_gguf.py`. |
| **Gradium Phonon (`xn-ptts`)** | https://github.com/gradium-ai/xn-ptts | New (Oct 2026) | Python / Swift | **MIT / Apache-2.0** *(31M EN weights: Apache-2.0)* | 100% offline on-device TTS (~55–64 MB, ~7–40 ms TTFA, `pip install ptts` or Swift SPM `PhononTTS`). | **[LICENSE TRAP]** Only **Phonon 31M English** is Apache-2.0; **Phonon 40M multilingual is CC BY-NC 4.0** (do not ship). |
| **ClickHouse `chDB` & `clickhouse-connect`** | https://github.com/chdb-io/chdb | ~2k+ | C++ / Python | **Apache-2.0** | In-process offline SQL analytics (2.7 ms queries after 5 s daemon import) + Cloud sync driver. | Pass `path=` for disk persistence; single-process only (run inside persistent `engine/server.py`). |
| **Olib-AI `ConnectionPool`** | https://github.com/Olib-AI/ConnectionPool | Small | Swift / Kotlin | **MIT** | Zero-dependency local mesh + store-and-forward + HMAC/E2E framing patterns. | Reference for Act 2 blind peer relay framing. |
| **Bitchat** | https://github.com/permissionlesstech/bitchat | High | Swift / Kotlin | **Unlicense (PD)** | Swift Noise Protocol E2E (`NoiseSessionManager`) + BLE mesh reference. | Check `bitchat-android` license separately if ever touching Android. |
| **Google `agentmesh`** | https://github.com/google/agentmesh | New | Go / Python | **Apache-2.0** | Zero-trust P2P agent-to-agent relay & identity-bound forwarding architecture. | Strong architectural citation for Google DeepMind judges. |
| **Distil Labs Hackathon Kit** | https://github.com/distil-labs/hackathon | Official | Python / MD | **Open [VERIFY]** | `hackathon.md` Claude Code skill, `merge.py`, `score_local.py`, `agent_loop.py`. | Ground truth for weekend training settings (`zai.glm-5.3-low-thinking`, 30–50 min runs). |

### B. License & Reuse Traps — DO NOT COPY CODE OR WEIGHTS

| Repo / Asset | License / Status | Why Avoid |
| :--- | :--- | :--- |
| **`TheBoredTeam/boring.notch`**, **`Ebullioscopic/Atoll`**, **`sk-ruban/notchi`**, **Open Island** | **GPL-3.0** | Copyleft infects our MIT/Apache-2.0 repo. Study UX only; use `DynamicNotchKit` (MIT). |
| **`OpenInterpreter/01`**, **`cshariq/Sapphire`**, **`Jan`** | **AGPL-3.0** | Strong network copyleft. |
| **`screenpipe/screenpipe`** *(moved from `mediar-ai`)* | **Source-Available Commercial** *(older forks were MIT; current repo restricts commercial use)* | Do not embed or copy code. |
| **`mediar-ai/mcp-server-macos-use`** | **NOASSERTION (no LICENSE file)** | All rights reserved by default despite blog posts claiming MIT. Use `MacosUseSDK` (MIT). |
| **`markqvist/Reticulum`** | **Custom Reticulum License** | Explicitly **restricts AI/LLM/ML usage & dataset creation**. |
| **`microsoft/OmniParser` bundled weights** | **AGPL** *(certain YOLO icon detector weights; code is MIT)* | Avoid shipping vision weights (and Plov is AX-only anyway). |
| **`browser-use/macOS-use` (`mlx-use`)** | **Archived (Sept 25, 2026)** | Read-only / unmaintained. |
| **`Gradium Phonon 40M` multilingual** | **CC BY-NC 4.0** | Non-commercial restriction; use **Phonon 31M EN (Apache-2.0)** only. |
| **`Liquid LFM2 / LFM2.5`**, **`FunctionGemma` / `EmbeddingGemma`** | **Custom / Gemma Terms** | Not Apache-2.0; prefer **Qwen3.5-2B** & **Qwen3-1.7B** (both clean **Apache-2.0**). |
| **`ClaudeNotch`**, **`Coucou` Mochi art/sounds**, **`Rive` Free exports** | **Non-commercial / All Rights Reserved / Watermark** | Rive Free injects a splash screen; draw Plovik in clean code-drawn SVG/CSS or SwiftUI `Canvas`. |

---

## 3. Competitive Landscape Matrix

| Competitor | Category | Architecture | Online / Offline | Blind Spot Where Plov Wins Decisively |
| :--- | :--- | :--- | :--- | :--- |
| **HeyClicky** (`heyclicky.com`, YC S26) | Cursor AI buddy | Swift `NSPanel` + `ScreenCaptureKit` screenshots → cloud LLMs + AssemblyAI/ElevenLabs via Cloudflare | **Cloud-only** | Streams private screen pixels & audio to US cloud servers; slow pixel-guessing; breaks completely with Wi-Fi off. |
| **Apple Siri AI (macOS 27 / iOS 27, Sept 2026)** | OS-native assistant | Three-tier: on-device → Private Cloud Compute → Google Cloud (~1.2T Gemini); requires developer **App Intents** | **Hybrid (Cloud fallback)** | Needs 12 GB+ RAM for heavy local tier (excludes 8 GB MacBook Airs); blind to untagged PDFs/legacy apps without App Intents; US-hosted PCC barred under §203 StGB; no peer relay or user-owned fine-tune. |
| **Claude Computer Use / OpenAI Operator** | Cloud GUI agents | Full screenshots streamed to frontier VLMs (2–7 s/step) | **Cloud-only** | Legally banned in air-gapped clinical (§203 StGB), legal, M&A, and NDA workflows; 10–40× slower; burns $/minute; vulnerable to VPI/IPI. |
| **Highlight AI / Alter / Raycast AI / Cluely / Pieces** | Desktop assistants & overlays | Floating bars, meeting overlays, or launchers; passive OCR/memory or general Ollama/cloud chat | **Cloud / Hybrid** | Either passive context/chat (`Highlight`, `Pieces`, `Cluely`) or launcher macros (`Raycast`, `Alter`) — none runs a specialized distilled local AX-tree action + safety + deferral agent. |
| **Coucou / CodeIsland / Vibe Island / Notchi** | Notch agent pets | Native Swift notch HUDs hooked into Claude Code / Cursor / Codex | **Local UI for cloud CLIs** | Passive approval dashboards for coding terminals; cannot read/operate arbitrary macOS apps or run offline. |
| **Fazm / Vercel `agent-desktop` / Cua** | AX-first desktop agents | Native `AXUIElement` tree + structured element refs (<100 ms dispatch) | **Local exec + Cloud LLM** | Closest technical peers on AX — **but** no distilled <4B local model, no cursor spatial HUD, no in-weight AX-IPI defense, no offline peer deferral. |
| **Ollama / LM Studio / Jan / Msty** | Local LLM chat apps | Local GGUF/MLX inference; Ollama Web Search is a cloud API | **Offline chat / Online search** | Cannot read or act on your desktop, and web search stops dead without your own internet. |
| **Bitchat / Meshtastic AI / Lentera** | Offline mesh & relays | BLE mesh messaging (`Bitchat`), LoRa radio gateway bots (`Meshtastic`), microserver hotspot (`Lentera`) | **Offline / Radio mesh** | Requires dedicated LoRa hardware or manual hubs; `Bitchat` is messaging only; no automatic everyday-device AI relay + desktop control. |
| **RouteLLM / Arch-Router-1.5B / ToolOrchestra** | Small-model routers | External routing or 8B RL orchestration between cloud models | **Cloud-assumed** | Ignore desktop AX state & offline deferral; Distil Labs' own thesis (*"don't build a router — train the small model to defer"*) eliminates the second model entirely. |

---

## 4. Verified 2024–2026 Academic & Industry Citations (Judge Ammunition)

### A. Why Accessibility Trees Beat Screenshots (Latency, Tokens, Accuracy)
- **10×–100× faster execution:** Screenshot VLMs average **2–7 s/action** vs **<100 ms** for native `AXUIElement` dispatch (`Fazm` / `Terminator` benchmarks; verified on our own Mac in `FEASIBILITY.md`: batched AX BFS = **33 ms** Chrome, **70 ms** Finder, **108 ms** Activity Monitor vs **1,436 ms** unbatched DFS).
- **3×–10× fewer tokens (and 78% further compression):** Raw AX trees use **250–1,200 tokens** vs **1,500–4,000+ tokens** per screenshot. **A11y-Compressor** (May 2026, https://arxiv.org/abs/2605.00551) prunes linearized AX trees to **22% of original tokens** while *improving* OSWorld success rates; **FocusAgent** (Oct 2025, https://arxiv.org/abs/2510.03204) trims context via task-relevant AX retrieval.
- **Double the accuracy on OSWorld:** Adding linearized AX trees roughly doubled OSWorld success rates vs screenshot-only (**~7.0% → 15.6–20.7%**, https://arxiv.org/abs/2404.07972). **OSWorld 2.0** (June 2026, https://arxiv.org/abs/2606.29537) shows per-step latency compounds fatally across 108 long-horizon workflows.

### B. Small Local Models (<4B) for On-Device GUI Control (2025–2026 Frontier)
- **GoClick** (Apr 2026, https://arxiv.org/abs/2604.23941): 230M–0.8B on-device GUI grounding.
- **UI-TARS** (2B, https://arxiv.org/abs/2501.12326), **ShowUI** (2B, https://arxiv.org/abs/2411.17465), **GUI-Owl-1.5** (Qwen3-VL 2B/4B, Feb 2026, https://arxiv.org/abs/2602.16855), **Ferret-UI Lite** (3B, Sept 2025, https://arxiv.org/abs/2509.26539), **ZonUI-3B** (WACV 2026, https://arxiv.org/abs/2506.23491), **Step-GUI** (4B, Dec 2025, https://arxiv.org/abs/2512.15431).
- **Distil Labs Research Alignment:** Distil's **Turnslide** paper (NeurIPS 2026 SLM-Agents workshop, https://arxiv.org/abs/2610.07070) models multi-turn tool calling as a guarded FSM, and Distil's blog (*"Don't build a router — train the small model to know when to defer"*, https://www.distillabs.ai/blog/dont-build-a-router-train-the-small-model-to-know-when-to-defer) proves a single fine-tuned student handles ~96% of turns locally and defers cleanly on the edge cases.

### C. Accessibility-Tree Indirect Prompt Injection (Security Differentiator!)
- **Manipulating LLM Web Agents via Accessibility Tree** (July 2025, https://arxiv.org/abs/2507.14799): Universal adversarial triggers embedded directly in AX labels hijack GUI agents.
- **OS-Harm** (June 2025, https://arxiv.org/abs/2506.14866), **EIA** (ICLR 2025, https://arxiv.org/abs/2503.04886), **VPI-Bench** (June 2025, https://arxiv.org/abs/2506.02456), **DMAST** (Mar 2026, https://arxiv.org/abs/2603.01344), **ANGLER** (Oct 2026, https://arxiv.org/abs/2610.41272), **AgentDojo** (https://arxiv.org/abs/2406.13352): Indirect prompt injections succeed **~5× more often** than direct attacks (27.1% vs 5.7%), proving deterministic `[C]`/`[U]` trust separation + in-weight refusal + human-in-the-loop consent are essential.

### D. Connectivity, Privacy & Bandwidth Facts (Germany / EU 2026)
- **German Legal Air-Gap:** **§203 StGB** criminalizes unauthorized disclosure of patient/client secrets (up to 1 yr prison); GDPR Art. 9; EU AI Act Art. 14 (human oversight).
- **Connectivity Drops & Bandwidth:** BNetzA June 2026 shows >98% area 4G/5G on paper (yet Telekom 87% / Vodafone 75% single-operator 5G), while **53% of German users report frequent drops** (62% on trains/autobahns, Verivox), fast ICE Wi-Fi is **≥2027**, Lufthansa Starlink finishes **2029**, and German mobile data averaged **$2.14/GB** (~24× Italy's $0.09/GB, cable.co.uk 2023).
- **The 2,800× Byte Ratio:** Median mobile home page = **2,559 KB** (Web Almanac 2025); a sealed Plov blind-relay query + signed 500 B answer = **~0.9 KB** (~2,800× smaller!).
- **Small Model Factual Hallucination:** Qwen3.5-4B hallucinates **~80% on AA-Omniscience** (Artificial Analysis 2026) — proving *why* a local model MUST know when to defer live-world facts rather than guess.

---

## 5. Apple Native Peer-to-Peer & Late-2026 Partner Tech Traps (Critical Day-Of Reference)

### A. Routerless Apple Peer-to-Peer Verdict
- **USE `Network.framework` (`NWParameters.includePeerToPeer = true` + Bonjour `_plovmesh._tcp`)** for Mac↔Mac / Mac↔iOS peer relay: automatically uses **AWDL (`awdl0`)** with **zero router and zero venue Wi-Fi AP** (requires Wi-Fi/BT hardware radios ON, even while disconnected from all networks!). **CRITICAL macOS Sequoia/Tahoe trap:** Must run inside a signed `.app` bundle (or authorized Terminal) declaring `NSLocalNetworkUsageDescription` + `NSBonjourServices` in `Info.plist`, otherwise macOS silently fails (`-72008`). Always bring a **no-WAN travel router** as a deterministic stage fallback against venue RF/AWDL channel-hopping jitter.
- **DO NOT USE `WiFiAware` (iOS 26):** Supported on iPhone/iPad ONLY — **NO macOS 26 support**.
- **DO NOT USE `MultipeerConnectivity`:** Officially deprecated by Apple, 8-peer cap, encryption off by default.

### B. Partner Tech Integration Quick-Reference & Traps

| Partner | Exact SDK / Model (Nov 2026) | Must-Know Trap |
| :--- | :--- | :--- |
| **Distil Labs** | `distil` CLI + `github.com/distil-labs/hackathon` (`zai.glm-5.3-low-thinking` teacher; `Qwen3.5-2B` + `Qwen3-1.7B` Apache-2.0 students) | `hackathon.md` shows **~30–50 min training runs** (4–6 iterations possible, NOT 6–12 h!). Download gives PEFT LoRA, NOT GGUF. `visual_task: true` blocks synthgen. Always set `--chat-template-kwargs '{"enable_thinking": false}'`. |
| **Google DeepMind Gemini** | `pip install google-genai`; **`gemini-3.5-flash-lite`** (or `gemini-3.1-flash-lite` / `gemini-3.8-flash` / `gemini-4-hydrogen`) | **`gemini-2.5-flash` & `2.5-pro` are deprecated and reroute Dec 1, 2026!** SDK defaults to `v1` — pass `http_options={"api_version": "v1beta"}` if using Live API. |
| **Gradium** | Online: `pip install gradium` (`wss://api.gradium.ai/api/speech/{tts,asr}`)<br>Offline: `pip install ptts` / Swift SPM `PhononTTS` (**Phonon 31M EN**, Apache-2.0, ~55–64 MB, ~7–40 ms TTFA) | Side prize **explicitly requires Realtime Voice API** when online; Phonon is TTS-only (pair with Apple `SpeechAnalyzer` / `yap` or `whisper.cpp` for offline STT). Do NOT use Phonon 40M (`CC BY-NC 4.0`). |
| **Vonage** | **Python SDK v4:** `pip install vonage` (`Vonage(Auth(application_id=..., private_key=...))`) — Verify v2 (SMS channel, NOT silent auth on Wi-Fi) + Messages API | **#1 DEMO-KILLER:** Trial accounts fail with `error 29` on non-whitelisted numbers. **Whitelist all team/demo phone numbers or apply hackathon credits IMMEDIATELY.** Use v4 syntax, not deprecated v3 `vonage.Client`. |
| **Tavily** | `pip install tavily-python` (`AsyncTavilyClient`) — explicit `search_depth="basic"`, `max_results=4`, `chunks_per_source=2`, `include_answer=False` | Set `search_depth="basic"` explicitly so `auto_parameters` doesn't silently burn 2 credits; skip `max_age_hours` (triggers HTTP 434 under load). |
| **ClickHouse** | Offline: `pip install chdb` (Python 3.12, pass persistent `path=`)<br>Cloud sync: `pip install clickhouse-connect` | `import chdb` takes **~5 s** (then **2.7 ms**/query) — MUST run inside persistent `engine/server.py`, never subprocesses. `chdb` is local-only (not a Cloud client). |
| **Aikido Security** | GitHub App (free Developer tier: 2 users, 10 repos) + Aikido MCP/CLI | Connect public repo **Saturday afternoon**; bind all local servers to `127.0.0.1`; never commit `.env` or model weights; capture final clean report screenshot Sunday before 13:30. |
