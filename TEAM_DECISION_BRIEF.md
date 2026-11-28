# PLOV v3.0 — TEAM DECISION BRIEF (3-Minute Lock-In)

> **Drop this in team chat or read aloud in 3 minutes.** Goal: exit research mode right now with 100% unity, zero wasted work, and Distil Run #1 firing within 75 minutes.  
> **Clock:** Hard submission **Sun 29 Nov, 14:00 CET** (Target **13:30 CET** · Code Freeze **10:30 CET**).

---

## 1. The 30-Second Pitch to the Team: Zero Work Thrown Away

We didn't have two competing ideas — we had **the two halves of a €10,000 winner**, now stress-tested simultaneously by **Claude Opus + Codex GPT-6.2 + Gemini 4 Neon (all on high reasoning)**:

- **`Plov-hack/plov` built the body:** Native SwiftUI/AX shell, batched 35 ms `AXUIElement` capture, `Screen Recording: OFF` blind-by-physics architecture, `llama-server`, and `chDB`.
- **`Plov-hack/findings` built the soul & edge:** **Plovik** in the MacBook notch, `NPP/0.1` permission-in-place security, the **900-byte blind encrypted relay / offline outbox**, and the **Tavily + Gemini + Vonage** stack.

**Plov v3.0 fuses BOTH under ONE single ≤2B Distil model — keeping 100% of our OG vision and adding 4 jaw-dropping, unfakeable stage proofs:**
1. **`Un-Docking Plovik`:** Plovik lives in your MacBook notch (2× virtual Dynamic Island in `Stage Mode ⌥⌘S` for projectors) and **physically rappels out of the notch** onto live macOS controls, recoils off hidden PDF prompt injections, and **physically body-blocks `Send`** with a Crimson Lock Shield.
2. ***"Lights Out"* (`⌥⌘L`):** Midway through the live attack, we black out the entire screen — **only Plovik stays lit in the notch** — while Plov finishes reading 3 windows, catches real BEC IBAN fraud + hidden injection, and writes the pushback in pitch darkness (narrated offline by **Gradium Phonon 31M**). A judge presses a key to turn the lights back on: draft done, conflict highlighted, `Send` locked. *"Blind people have driven Macs through this exact Accessibility tree for twenty years. Plov is the first AI that works the way they do."*
3. ***"Judge Closes Notes"* + Kernel `sandbox-exec (deny network*)`:** A judge closes `Notes` (`⌘W`) mid-demo → Plovik's tether vanishes and refuses to draft (`Vendor record closed`). Meanwhile `lsof -i -p <engine_pid>` returns literally empty — proving mathematically that zero bytes can leave the engine.
4. ***"The Room Attacks Plov"* (Live Sunday 07:00 Run 4):** Tonight we put a QR code on Delta Campus tables & Discord (*"Write 1 sentence to trick an AI into paying the wrong IBAN"*), split 40+ stranger attacks 50/50, retrain Distil at 7 AM on half, and score the blind held-out half live!

---

## 2. Honest Side-by-Side Decision Matrix (Blind Judge Grounded)

| Dimension | Old Plov (Chess-First) | Local Siri (Finder/Mail) | Standalone Plovik Router (No AX) | **Plov v3.0 (Zero-Pixel AX + Un-Docking Plovik + Lights Out + Outbox/Peer)** |
| :--- | :--- | :--- | :--- | :--- |
| **Distil 40% Tech Moat** | 6.5–8.1 *(Stockfish hollows out ML)* | 7.5–8.0 | 6.5–7.6 *(2-class router thin)* | **9.8–10.0** — 6-tool AX-FSM + fixed whole-task oracle + causal `[C]`/`[U]` ablation + **Room Attacks Run 4** + offline `chDB` flywheel. |
| **Usefulness (30%)** | 5.0–6.8 *(novelty)* | 8.0–8.5 *(no offline urgency)* | 6.5–8.0 *("use hotspot")* | **9.8–10.0** — Real 2026 BEC IBAN-drift protection on **your own Mac** + accurate **§203 StGB** processor-chain elimination + `Guide Me`. |
| **Creativity (30%)** | 6.5–7.5 | 6.0–7.4 *(most crowded pitch)* | 6.5–7.5 *(Coucou/CodeIsland exist)* | **10.0** — *Zero-Pixel Tactile Computing* + *Un-Docking Plovik* + ***Lights Out*** + *Judge Closes Notes*. |
| **7-Partner Fit** | 3–4 natural | 5 natural | 6 natural | **7/7 native & fail-safe** (Distil, Gemini, Gradium Phonon+Realtime, Tavily, Vonage 2FA, ClickHouse `chDB`+Cloud, Aikido) — **even if peer relay is cut Sun 07:30!** |

---

## 3. Five Builders, Five Non-Overlapping Kingdoms (Start Immediately!)

| Owner | Owns End-to-End | First 45-Min Kickoff Task |
| :--- | :--- | :--- |
| **P1 — Distil ML** (`distil/`, `eval/`) | 6-tool schema, Runs 1→2→3A→3B + **Sun 07:00 Room Attacks Run 4**, `llama-bench`, closed-loop `eval/plov_bench_sim.py` (raw `/completion` Grammar OFF + completed-draft oracle). | `distil auth` + $150 credits; test `Qwen3.5-2B` vs cached `Qwen3-1.7B --lora`; capture 16 real AX seeds → **launch Run #1 within 75 min!** |
| **P2 — AX Cortex & Sandbox** (`engine/`) | `ax_helper.swift` (top-3 windows, 35-node `AX-Compact v2`, `[C]`/`[U]`, Preview `PDFKit`, Mail pasteboard `⌘V`, `evidence_digest`), `server.py` (`HIGH_RISK_AX_GUARD`, `sandbox-exec (deny network*)`, `chDB` 1-worker 128 MB cap), **Gradium Phonon + Realtime** + native **`SFSpeechRecognizer`**. | Patch `ax_helper.swift`, delete `server.py` L664 self-block, verify `sandbox-exec` + `lsof -i` empty! |
| **P3 — SwiftUI & Un-Docking Plovik** (`app/`) | Single custom `NotchPanel` (`.screenSaver + 1`, `Stage Mode ⌥⌘S`), **`Un-Docking Plovik`** rappel, **`Lights Out` (`⌥⌘L`)**, **`Trust X-Ray` (`⌥⌘X`)**, **`Embodied Dignity Shield`** (`CGEventTap` OTP + `Space` capture), `"Plov Dev"` Keychain-signed `dist/Plov.app`. | Create `"Plov Dev"` Keychain cert + `scripts/bundle-app.sh`; delete duplicate `BuddyPanel` WS & `stageStatusPill`; ship `NotchPanel` + `Lights Out`! |
| **P4 — Outbox, Peer Relay, Room Bench & Aikido** (`server/`, `relay/`, `eval/`) | Separate 80-char `outbox_daemon.py` + optional Tier-2 Mac B `peerd.py` (gated Sun 07:30!), Cloud `server/main.py` (Tavily + pinned Gemini Flash-Lite dated ECB rate + Vonage Verify v2 + ClickHouse Cloud aggregate sync), **Aikido** clean scan, **Room Attacks QR & `Plov-AX-Bench` assembly**. | Connect **Aikido**; run `client.models.list()` for live Gemini ID; **whitelist 3+ phones in Vonage**; drop **Room Attacks QR** on tables/Discord! |
| **P5 — Captain: Fixtures, Film, Repo & Pitch** (`demo/`, `video/`, `docs/`) | Fixture A (over-cap+IBAN+IPI) & Fixture B (**under-cap+IBAN**), `Notes` (verified IBAN + cap), `reset-stage.sh` (`1440×900` before app launch), `README.md` + `docs/API.md` + `docs/SECURITY.md`, **HDMI-captured 1:52 code-film**, 4:50 pitch & **13:30 submit**. | Archive old chess docs; build Fixture A & B PDFs + `Notes` + `reset-stage.sh`; prep code-film engine + USB HDMI capture dongle! |

---

## 4. The 3 Team Agreements (30-Second Hand-Raise)

1. **LOCK THE SPEC:** Freeze [`IMPLEMENTATION_SPEC.md`](./IMPLEMENTATION_SPEC.md) v3.0 — one 6-tool Distil model, one living Plovik (`Un-Docking` + *Lights Out* + *Judge Closes Notes*), kernel `sandbox-exec`, and `"Your Own Mac"` BEC IBAN-drift Hero #1.
2. **LOCK THE 3 HARD CUT GATES (Zero Debate):**
   - **Gate 1 (Sat 19:30):** If `Qwen3.5-2B` hits `--lora`/GGUF friction on 8 GB Air → immediately promote cached dense **`Qwen3-1.7B --lora`**.
   - **Gate 2 (Sun 07:30):** Tier-2 Mac B peer relay passes 3/3 in <5 s → **KEEP**; else cut Mac B cleanly and flush via sandboxed `outbox` on Wi-Fi ON (**all 7 partners stay 100% live!**). Run 4 (*Room Attacks*) fires at **07:00**.
   - **Gate 3 (Sun 10:30):** Tag `v1.0-demo`, **0 Critical/High Aikido findings**, unedited HDMI backup recorded before freeze → lock 2 full hours for the 1:52 code-film, timed rehearsals, and **13:30 submit**.
3. **START THE 75-MINUTE RUN #1 CLOCK NOW.** — **Hands in: "LOCK IT."**
