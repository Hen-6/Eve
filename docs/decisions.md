# Decisions — Eve Project

Rolling log of locked decisions. Newest at the top. Each entry has a date
and a short rationale; the **why** lives in the interview transcript, not
here. This file is the canonical reference for "what did we decide."

---

## 2026-06-12 — Foundation decisions

### Name & wake word
- **System name**: Eve
- **Wake word**: "Eve" (configurable)

### Base & architecture
- **Base repo**: Open-LLM-VTuber (Python/FastAPI). Provides the realtime
  audio/visual loop. We do **not** rebuild it.
- **Avatar engine reference**: AIRI. We **port patterns** (Live2D
  emotion/motion controller, idle-presence design), do not fork.
- **Action layer is terminal commands, not MCP**. The LLM reads a
  markdown **command catalog** at decision time and runs the matching
  command via `subprocess`. No MCP server to build.
- **No from-scratch tool builds** for screen capture, file ops, etc.
  Research existing GitHub CLIs and add their usage to the command
  catalog.
- **Cross-device (phone <-> computer)**: build the framework/interface
  only. Defer the implementation. Computer-closed -> phone takes over
  is the target scenario.
- **Eve is a connector, not a worker**. The hard part is not invoking
  Claude Code / remote agent — it's supervising long-running processes
  and reporting back when they finish.

### Avatar
- **Engine**: Live2D
- **Model storage**: a directory the user can drop models into
- **Switching**: by voice command
- **Default model**: configurable per-user; **not** shipped with Eve

### Voice (research pending → see voice-research.md)
- **Quality bar**: as realistic as possible, free only
- **Recommended default stack**: openWakeWord (wake) + Moonshine Medium Streaming (ASR) + Kokoro-82M (TTS) + Edge TTS (cloud fallback) + OpenVoice V2 (custom voice)

### LLM
- **Pluggable endpoint + key** via config file
- **No code change needed to switch providers**

### Repository & license
- **Path**: `~/Eve/`
- **Public GitHub repo**
- **License**: AGPL-3.0 (strict copyleft; no commercial relicensing;
  network-accessible modifications must publish source). Stricter
  than MIT as requested.

### Privacy / IP hygiene (added after leak scare)
- **Eve ships with NO Live2D model, NO voice samples, NO backend
  hostnames, NO API keys**. The user supplies all of these.
- The repo contains `eve.example.yaml` (placeholders only). Real config
  goes in `eve.config.yaml` which is gitignored.
- All example commands in docs use `<placeholder>` style.
- GitHub secret-scanning is on for the repo.

### Documentation policy
- All planning docs live under `~/Eve/docs/`
- The original brief is preserved at `docs/project-brief.md` for
  historical context; the README is the current canonical description.

---

## 2026-06-12 — Voice stack research (recommendation, pending user approval)

### TTS — Text-to-Speech
- **Default (local)**: **Kokoro-82M** (`hexgrad/Kokoro`, 7.4k stars, Apache 2.0, M-series MPS accelerated, 8 languages, 15+ voices, near-realtime)
- **High-quality cloud fallback**: **Edge TTS** (`rany2/edge-tts`, 11.2k stars, free personal use under Microsoft ToS, 70+ languages, streaming)
- **Custom voice clone**: **OpenVoice V2** (`myshell-ai/OpenVoice`, 36.7k stars, MIT, 10-second zero-shot cloning, M-series OK) — user supplies their own reference audio
- **Future GPU tier (optional)**: **Fish Speech S2 Pro** (`fishaudio/fish-speech`, 30.8k stars, SOTA benchmarks, 4B params, requires GPU; **check FISH AUDIO RESEARCH license** before commercial)
- **Rejected**: ChatTTS (model is CC BY-NC 4.0 — non-commercial only), Coqui TTS (archived since Aug 2024, no active dev)

### ASR — Speech-to-Text
- **Default**: **Moonshine Medium Streaming** (`usefulsensors/moonshine`, Apache 2.0, native streaming, **6.65% WER — beats Whisper Large v3 (7.44%)** at 1/6 the size, 107ms latency on M-series MBP, ONNX)
- **Escape hatch (cloud)**: **Groq Whisper API** (free tier, ~300-500ms, Whisper large-v3 quality)
- **Multilingual alternative**: SenseVoice via sherpa-onnx (70ms for 10s audio, 50+ languages, emotion + audio event detection; custom license — read carefully)
- **Future flexibility layer**: sherpa-onnx as the framework wrapping Moonshine/SenseVoice/Parakeet behind one API

### Wake-word — "Eve"
- **Default**: **openWakeWord** (`dscripka/openWakeWord`, Apache 2.0, custom "Eve" model trained from text only via Colab, no real recordings needed, ONNX runtime on Mac)
- **Pair with**: VAD for false-positive reduction (Silero is CC BY-NC 4.0; for commercial-grade, use WebRTC VAD or Picovoice VAD instead)
- **Backup wake-phrase**: Moonshine's built-in `IntentRecognizer` (no extra dependency) for redundant trigger
- **Tune**: threshold 0.3-0.4 for the short "Eve" syllable
- **Rejected**: Porcupine (1 free custom word tied to Picovoice Console, no self-host, paywall for distribution), Snowboy/PocketSphinx/Mycroft Precise (EOL/dead)

### Suggested final voice stack (the pick)
- Wake word: openWakeWord, custom "Eve" model
- ASR: Moonshine Medium Streaming
- TTS local: Kokoro-82M
- TTS cloud fallback: Edge TTS
- TTS custom persona voice: OpenVoice V2
- TTS future GPU tier: Fish Speech S2 Pro

All components: free, local-first, open-source, Mac M-series friendly, with clear upgrade paths.

## 2026-06-12 — Cross-device framework (deferred per user)

- **Decision**: build framework only (interfaces, not implementations)
- **Recommended v1 stack (when implemented)**: a cloud relay (e.g. PocketBase) as the relay, TTL-based leader election, JSON file + version counter for state, native OS power-state hooks on each platform
- **Why CRDT not needed**: single-writer in practice (only the live device writes); no merge conflicts to solve
- **Why not iCloud Drive**: eventual, non-realtime, doesn't fit push-to-iPhone-on-Mac-sleep scenario
- **iOS constraint**: always-on microphone is not viable on iOS; the iPhone's wake trigger must be app-open, not a hot word
- See `docs/cross-device.md` for full design-space survey and concrete interface definitions.

## 2026-06-12 — Backend commands research

### Claude Code CLI (for `claude_code` catalog entry)
- **Install**: `curl -fsSL https://claude.ai/install.sh | bash` (recommended) or `brew install --cask claude-code`. npm path still works but is officially deprecated.
- **Binary location**: `~/.claude/local/claude`
- **Minimum SDK integration version**: 2.0.0
- **Mode for Eve**: `claude -p "<task>" --output-format stream-json --verbose --input-format stream-json --permission-mode bypassPermissions --allowedTools "Read,Glob,Grep,Write,Edit,MultiEdit,Bash" --session-id <uuid> --append-system-prompt "<catalog text>" --strict-mcp-config --setting-sources "" --cwd <path>`
- **Completion detection**: parse stdout for `{"type":"result", "subtype":"success"|"error", "result":..., "session_id":..., "total_cost_usd":..., "duration_ms":..., "usage":{...}, "is_error":...}`. This event appears exactly once at the end of the stream.
- **Exit codes**: 0 = success, 1 = general error, 2 = hook/tool blocked. Note: exit 0 with `is_error: true` in the result event is also possible (denied tool, hit budget) — always check `is_error`.
- **Session storage**: `~/.claude/projects/<sanitized-cwd>/<session-id>.jsonl` (overridable with `CLAUDE_CONFIG_DIR` env var)
- **Session resume**: `claude -p "..." --resume <uuid> continue` (the trailing `continue` is required to avoid waiting on stdin)
- **Cost tracking**: `total_cost_usd` and `usage.{input_tokens, output_tokens, cache_creation_input_tokens, cache_read_input_tokens}` are in every result event
- **Critical gotchas**:
  - `--session-id` must be a UUID, not a free-form string
  - `--append-system-prompt` reads raw text, not a file path
  - `--input-format stream-json` requires the prompt on stdin, not argv
  - Subprocess pipe buffer default 64KB can truncate large tool outputs — use `limit=16*1024*1024`
  - `--setting-sources ""` prevents project `.claude/settings.json` from leaking
  - Multiple concurrent `claude` procs in the same cwd share session dir — always use unique `--session-id`
  - SIGTERM during long run may not flush session file — implement 5s grace period

### Remote agent (for `remote_agent_oneshot` catalog entry)
> Specific flag names depend on the user's agent. The catalog references
> the configured flag names from `eve.config.yaml`. The example below
> shows the **NousResearch hermes-agent** shape that was researched
> during planning; users with a different agent should adjust.

- **Verification command** (run on the user's server first):
  `ssh <user>@<host> "<path>/<agent-binary> --help"`
- **Common one-shot flag patterns** (verify against actual `--help`):
  - `--query` / `-q` (NousResearch hermes-agent)
  - `--oneshot` / `-z` (some agents)
  - The catalog uses the configured flag name from `eve.config.yaml`
- **Common quiet flag**: `--quiet` / `-Q`
- **Common source tag**: `--source <name>` (tag the session as tool-sourced)
- **Recommended invocation**:
  ```bash
  ssh <user>@<host> "<path>/<agent-binary>" --quiet --query '<task>' --source eve
  ```
- **Completion signal**: `subprocess.run()` returning. Exit 0 = success, stdout = final response text + (optionally) a `session_id: <id>` line.
- **Safety**: many agents auto-approve dangerous commands in non-interactive mode (`--yolo` or equivalent). Eve pre-screens prompts for destructive patterns.

### Process supervisor design (key decisions)
- **Job state persisted to `~/.eve/jobs/<job_id>.json` at every state transition**
- **States**: queued → running → (done | timeout | error | cancelled) → archived
- **Eve activation on completion**: persona layer speaks the result via TTS + sets avatar emotion + optional desktop notification
- **Idempotency**: same kind + same user_prompt within 60s = return existing job, don't fire duplicate
- **Watchdog**: on Eve startup, scan jobs dir for `running` state with dead PIDs → mark as `error: eve_restarted_while_running`
- **Concurrency**: one job per backend at a time, but multiple backends can run in parallel
- **Serialization of narration**: single queue for avatar speech so Eve doesn't talk over herself

## 2026-06-12 — Open-LLM-VTuber deep dive (steal/wrap/build)

### Steal as-is
- `ServiceContext` DI pattern (per-session, factory-based, clean)
- `*_factory.py` plugin pattern for ASR/TTS/VAD/Agent
- `BasicMemoryAgent` + `chat_history_manager.py` (JSON history files)
- `silero.py` VAD state machine
- `stream_audio.py` RMS chunking for frontend lip-sync
- `sentence_divider` + `pysbd` for sentence tokenization

### Wrap with improvements
- **Emotion tags** (`[joy]`, `[anger]`): add confidence scoring, multi-emotion blending, duration metadata
- **Memory unbounded** in BasicMemoryAgent: add sliding window + optional SQLite summarization
- **VAD dual-stage**: keep both, add wake-word gate (openWakeWord) before backend trigger
- **RMS lip-sync + lipSyncScale=2.0 monkey-patch**: keep Cubism WavFileHandler but add a viseme override layer

### Build from scratch
- **Live2D rendering layer**: Cubism WebSDK is heavy and has complex internals; consider a Python-side renderer or a simpler JS wrapper
- **Wake-word detection**: not present in Open-LLM-VTuber; Eve adds openWakeWord
- **Session persistence across restarts**: `ServiceContext` loses state on restart
- **Hot configuration**: no hot-reload in base
- **Native macOS pet window**: PyWebView or a thin native shell, not Electron

### Critical v1 limitations to address
- v1 is in maintenance mode (v2 in planning). Pin to a known version.
- No hot-reload, no wake-word, no streaming TTS for most backends.
- Lip-sync is energy-only (RMS), no phoneme-level realism.
- Chat history = JSON, no search, no summarization.

## 2026-06-12 — AIRI deep dive (port/skip)

### Port (Python implementations of these patterns)
- **Emotion state machine** (9 emotions) with per-emotion Live2D motion + VRM expression mapping
- **Per-frame expression controller** that blends expressions every frame with proper identity values
- **Motion manager plugin pipeline** (pre/post/final stages) with idle detection
- **Response categoriser**: XML-like thinking tag parser that dynamically extracts emotion/state from LLM output
- **Beat-sync motion plugin**: spring dynamics on ParamAngleX/Y/Z based on audio frequency bands

### Skip (over-engineered for single-user desktop)
- xsAI provider-agnostic LLM layer
- DuckDB WASM (browser-side) + pgvector (server)
- Computer-use MCP via Chrome extension
- Gateway mode (Telegram/Discord)
- Capacitor mobile
