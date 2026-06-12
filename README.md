# Eve — Living Desktop Secretary

**A Live2D AI companion that lives on your Mac, listens for the wake word "Eve", and connects you to your real work — Claude Code, your remote agent instance, and the rest of your toolchain — by voice, screen-awareness, and text.**

> This is the canonical project home. All planning docs, the command catalog, and Eve's own code live here. AGPL-3.0 (copyleft; no commercial relicensing; network-copyleft).

> ⚠️ **Asset + backend disclosure notice.** Eve is a *framework*. The Live2D model, voice samples, LLM endpoint, and remote agent host are **not** part of this repository — they are user-supplied configuration. See [`eve.example.yaml`](./eve.example.yaml) for the config shape and placeholders.

---

## What Eve is

A **living desktop secretary** that fuses two equal functions into one persona:

1. **Emotional connection** — a continuous, AI-driven Live2D presence on your desktop. Always-on-top, transparent, movable. Voice in, voice out with realistic TTS. Sees your screen on demand. Reads and replies to typed messages. Has memory, mood, idle motion — feels alive.

2. **Content work** — Eve is a **connector**, not a worker. When you ask her to *do* something, she routes the intent to the right backend:
   - **Claude Code** for local coding work
   - A **remote agent** (your own server) for remote/heavy work
   - **Screen capture, file ops, shell** via best-in-class open-source CLIs
   She reports back when a process finishes, summarises what was done, and surfaces results in voice + on-screen text.

## What Eve is not

- Not an MCP orchestrator. Backend tools are **terminal commands** wrapped in a markdown **command catalog** the LLM reads at decision time.
- Not a from-scratch pipeline. Built on **Open-LLM-VTuber** for the realtime audio/visual loop; Live2D engine patterns borrowed from **AIRI**.
- Not a closed product. AGPL-3.0. No commercial relicensing.

## Wake word

**"Eve"**. Configurable in `eve.example.yaml`.

## Avatar

Live2D model. Storage directory is configurable; multiple models supported, switchable by voice command.

The user supplies their own Live2D model and storage location; Eve does not ship with one.

## LLM

Pluggable. Endpoint + API key via `eve.config.yaml` (gitignored). See [`eve.example.yaml`](./eve.example.yaml) for the schema.

## Reference repos

- **Open-LLM-VTuber** — Python/FastAPI base. Mature VAD→ASR→LLM→TTS pipeline, MCP tool hook, desktop pet mode.
- **AIRI** — TypeScript/Vue reference. Source of Live2D emotion/motion controller patterns and idle-presence design. **Not forked as a base** — patterns are ported into the Eve layer.

## Open decisions tracked

- **Voice quality**: best free TTS/ASR (research, see `docs/voice-research.md`)
- **Wake-word engine**: openWakeWord (default, see `docs/voice-research.md`)
- **Command catalog format**: see `docs/command-catalog-spec.md`
- **Long-running process supervision**: see `docs/process-supervisor.md`
- **Cross-device seam**: framework only, deferred — see `docs/cross-device.md`

## Project layout

```
~/Eve/
├── LICENSE                       AGPL-3.0
├── README.md                     this file
├── eve.example.yaml              config template — copy to eve.config.yaml and fill in
├── docs/
│   ├── project-brief.md          original brief
│   ├── voice-research.md         TTS/ASR/wake-word research notes
│   ├── command-catalog-spec.md   how the LLM-readable command list works
│   ├── process-supervisor.md     long-running job + notification design
│   ├── cross-device.md           phone <-> computer handoff (deferred)
│   ├── risk-register.md          adversarial risk review
│   └── decisions.md              rolling log of locked decisions
├── eve/                          the Eve layer code (Python) — not yet started
└── (upstream Open-LLM-VTuber lives in a sibling directory, not vendored)
```

## Status

**Foundation phase.** No code yet. Next actions:

1. Write `eve.config.yaml` schema and `eve.example.yaml` template
2. Lock final research items (voice, wake-word, GitHub CLIs for catalog)
3. Clone Open-LLM-VTuber, verify desktop pet + voice loop
4. Port Live2D motion/emotion controller from AIRI patterns
5. Build command catalog + process supervisor
6. Wire persona + memory
