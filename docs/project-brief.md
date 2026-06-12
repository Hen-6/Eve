# Eve — Project Brief (Original)

> This is the original brief from the first session, preserved for
> historical context. The current canonical description is in
> [`README.md`](../README.md).

---

## Concept

A "live secretary" — an AI agent always present on the user's Mac, that:

1. **Handles local work** — e.g., dispatches prompts to Claude Code, runs shell commands, manages files
2. **Handles remote work** — connects to a remote agent instance (user's own server)

## Reference research: two source repos

### Open-LLM-VTuber

**What it is:** Python/FastAPI desktop AI companion with Live2D avatar. Voice and text chat. Desktop pet mode.

**Architecture:** VAD (Silero) → ASR → LLM Agent → TTS → Avatar

**Key layers (all pluggable):**
- LLM: Claude, Ollama, OpenAI-compatible, Llama.cpp — via BasicMemoryAgent
- ASR: 8 implementations — Whisper, FunASR, sherpa-onnx, Azure, etc.
- TTS: 16+ implementations — MeloTTS, Kokoro, Coqui, Edge TTS, ElevenLabs, etc.
- Tools: MCP (Model Context Protocol)
- Server: FastAPI + WebSocket, per-session ServiceContext DI

**Strengths:** Mature pipeline, excellent ASR/TTS coverage, MCP tool system, offline-capable, active development.
**Weaknesses:** Vue frontend, no autonomous execution, no computer-use, desktop pet only.

### AIRI

**What it is:** Full monorepo AI VTuber platform. Browser, Electron desktop, Capacitor mobile. 3D (VRM/Three.js) + 2D (Live2D) avatars. Game-playing agents. Claude Code plugin.

**Strengths:** Polished frontend, VRM + Live2D, game agents, browser + desktop + mobile, computer-use MCP, xsAI provider-agnostic LLM.
**Weaknesses:** Heavier stack (monorepo, Electron), more complexity to maintain.

---

## What the user wants (evolved through interview)

**Core goal:** A "live secretary" — always present on their Mac:
- Voice (realistic) + screen awareness + typed messages
- Live2D avatar, always-on desktop pet, AI-driven motion
- Two main functions:
  1. **Emotional connection** (the "alive" half)
  2. **Content work** — connector to user's remote agent and Claude Code
- Wake word activation
- Cross-device framework (deferred)
- Public repo, AGPL-3.0 (or stricter than MIT)
- User supplies: Live2D model, remote agent host, LLM endpoint

## Key decisions made (rolling — see docs/decisions.md for current state)

- Base: Open-LLM-VTuber
- Avatar: Live2D, switchable models
- Action layer: terminal commands in a markdown command catalog (not MCP)
- Process supervision: job state on disk, Eve narrates on completion
- Voice stack: openWakeWord + Moonshine + Kokoro-82M (with Edge TTS cloud fallback, OpenVoice V2 for custom voice)
- License: AGPL-3.0
- Repo: https://github.com/Hen-6/Eve
