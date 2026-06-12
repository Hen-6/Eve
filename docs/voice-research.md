# Voice Stack Research — Eve (June 2026)

Free / open-source TTS, ASR, and wake-word engines evaluated for Eve.
Decision: pick **one primary TTS + one fallback**, **one ASR**, **one wake-word**.

All engines in this doc are evaluated for: license, free-for-commercial-use, M-series Mac support, active maintenance, quality. Eve is AGPL-3.0, so engines with non-commercial-only licenses are **flagged**.

---

## TTS — Text-to-Speech

Goal: realistic, free, Mac-friendly, multilingual-friendly. Eve wants to feel alive, so quality matters.

### Top 3 ranked for Eve

| # | Engine | Why | GitHub | License | Mac M-series | Quality |
|---|---|---|---|---|---|---|
| **1** | **Kokoro-82M** | Best quality-to-size. 82M params, Apache 2.0, pip-installable, MPS accelerated. 15+ voices in 8 languages. Production-ready today. | [hexgrad/Kokoro](https://github.com/hexgrad/Kokoro) | Apache 2.0 | ✅ (MPS) | Very good for size |
| **2** | **Edge TTS** (via `edge-tts`) | Best free cloud quality, zero hardware needed. Microsoft's production voices. Streaming. 70+ languages. | [rany2/edge-tts](https://github.com/rany2/edge-tts) | NOASSERTION (wrapper) + Microsoft ToS | ✅ (cloud) | Excellent |
| **3** | **Fish Speech S2 Pro** | SOTA benchmarks (best WER on Seed-TTS Eval: 0.99% EN, 0.54% ZH). 4B params, 80+ languages, emotion tags. Needs GPU. | [fishaudio/fish-speech](https://github.com/fishaudio/fish-speech) | FISH AUDIO RESEARCH (read license) | ❌ (needs GPU) | State-of-the-art |

### Voice cloning path (if Eve needs a custom persona voice)
- **OpenVoice V2** — MIT, instant zero-shot cloning from 10s audio, CPU/M-series OK. [myshell-ai/OpenVoice](https://github.com/myshell-ai/OpenVoice)
- **CosyVoice 2** — Apache 2.0, stronger commercial license, streaming, GPU recommended. [FunAudioLLM/CosyVoice](https://github.com/FunAudioLLM/CosyVoice)

⚠️ **Voice cloning legal note**: cloning a copyrighted character's voice is legally ambiguous (not copyright per se, but trademark / right of publicity may apply). Eve ships with a neutral default voice. The user is responsible for any voice clone they generate.

### Comparison table (full landscape)

| Engine | Stars | License | Quality | Multilingual | HW | Streaming | Last push | Commercial |
|---|---|---|---|---|---|---|---|---|
| Kokoro-82M | 7.4k | Apache 2.0 | Very good (small) | 8 langs | CPU/MPS | Near-RT | 2025-08 | ✅ |
| Edge TTS | 11.2k | NOASSERTION | Excellent (MS voices) | 70+ langs | None (cloud) | ✅ | 2026-03 | ⚠️ MS ToS |
| Fish Speech S2 Pro | 30.8k | FISH AUDIO RESEARCH | SOTA | 80+ langs | GPU | ✅ | 2026-06 | ⚠️ read license |
| OpenVoice V2 | 36.7k | MIT | Good | 6 langs + clone | CPU/MPS | Near-RT | 2025-04 | ✅ |
| CosyVoice 2 | 21.6k | Apache 2.0 | Very good | 5+ langs | GPU | ✅ | 2026-05 | ✅ |
| ChatTTS | 39.4k | AGPL + CC BY-NC 4.0 (model) | Very good (conversational) | EN/ZH | GPU | ✅ | 2026-04 | ❌ model NC |
| F5-TTS | 14.7k | MIT | Very good (zero-shot) | EN/ZH | GPU | ❌ | 2026-05 | ✅ |
| MeloTTS | 7.5k | MIT | Good | 6 langs | CPU | RTF <0.1 | 2024-12 | ✅ |
| Piper | 11.1k | MIT | Fair (edge-fast) | 20+ langs | CPU | ✅ | 2025-08 | ✅ |
| Spark-TTS | 11k | Apache 2.0 | Good | EN/ZH | GPU | ✅ | 2025-04 | ✅ |
| Coqui TTS | 45.5k | MPL-2.0 | Good (varies) | 1,100+ | CPU/GPU | Varies | 2024-08 | ✅ (MPL) |
| Tortoise TTS | 14.9k | Apache 2.0 | Very good (slow) | EN | GPU | ❌ | 2024-11 | ✅ |

### Recommendation for Eve
**Primary: Kokoro-82M** (local, Apache 2.0, M-series OK, good enough).
**Cloud fallback: Edge TTS** (when quality matters more than privacy, or languages Kokoro doesn't cover).
**Custom voice: OpenVoice V2** (MIT, 10s zero-shot, M-series OK).
**Upgrade tier**: Fish Speech S2 Pro when a GPU is available.

---

## ASR — Speech-to-Text

Goal: streaming, low latency, Mac-friendly, good WER, ideally free local.

### Top 3 ranked for Eve

| # | Engine | Why | GitHub | License | Streaming | Mac M-series | WER (EN) | Latency |
|---|---|---|---|---|---|---|---|---|
| **1** | **Moonshine Medium Streaming** | Beats Whisper Large v3 (6.65% vs 7.44% WER) at 1/6 the size. Native streaming, no 30s window. ONNX/MPS. | [usefulsensors/moonshine](https://github.com/usefulsensors/moonshine) | Apache 2.0 | ✅ native | ✅ (ONNX) | **6.65%** | 107ms (30s audio) |
| **2** | **Whisper.cpp** | Most mature Whisper port. Metal GPU + CoreML/ANE encoder on Mac. 51k stars, very active. | [ggml-org/whisper.cpp](https://github.com/ggml-org/whisper.cpp) | MIT | ❌ (VAD chunks) | ✅ (Metal + CoreML) | ~7.7% | ~390ms (small, M1 Metal) |
| **3** | **sherpa-onnx + Moonshine/SenseVoice** | Universal streaming ASR framework. Apache 2.0. Most flexible. | [k2-fsa/sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) | Apache 2.0 | ✅ | ✅ (ONNX arm64) | model-dep. | model-dep. |
| **Cloud** | **Groq Whisper API** | Fastest free cloud ASR (free tier, ~300-500ms, Whisper large-v3). | groqcloud.com | Groq ToS | ✅ | ✅ (cloud) | ~7.7% | ~300-500ms |

### Multilingual alternative
- **SenseVoice** (FunAudioLLM) — 70ms for 10s audio, 15× faster than Whisper-Large, 50+ languages, emotion + audio event detection baked in. Custom license, read carefully. [FunAudioLLM/SenseVoice](https://github.com/FunAudioLLM/SenseVoice)

### Recommendation for Eve
**Primary: Moonshine Medium Streaming** via the `moonshine-voice` Python library.
Best accuracy-per-watt, native streaming, ONNX/MPS, built-in intent recognition.
**Upgrade path**: sherpa-onnx wrapping Moonshine + SenseVoice for multilingual coverage.
**Cloud escape hatch**: Groq Whisper API if you want best quality + don't mind cloud.

---

## Wake-Word — "Eve"

Goal: open vocabulary (train "Eve"), free, low CPU, low false-positive rate, Mac arm64.

### Top 3 ranked for Eve

| # | Engine | Why | GitHub | License | Custom WW | Mac | FPR | Active |
|---|---|---|---|---|---|---|---|---|
| **1** | **openWakeWord** | Best balance: mature, zero-cost, self-hostable, Apache 2.0, ONNX runtime on Mac. Train "Eve" from text only via Colab (~1 hour, synthetic data). Pair with Silero VAD for FPR. | [dscripka/openWakeWord](https://github.com/dscripka/openWakeWord) | Apache 2.0 | ✅ | ✅ | <0.5/hr | ⚠️ moderate (last release Feb 2024) |
| **2** | **NanoWakeWord** | Most powerful, active dev, knowledge distillation, phonetic adversarial negatives. 93 stars = small community = risk. | [arcosoph/nanowakeword](https://github.com/arcosoph/nanowakeword) | Apache 2.0 | ✅ (primary) | ✅ PyTorch/ONNX | competitive | ✅ very |
| **3** | **Picovoice Porcupine** | Best raw engineering. Official macOS arm64 SDK with CoreML. Sub-50ms latency. But: 1 free custom word tied to Picovoice Console, no self-host, paywall for distribution. | [Picovoice/porcupine](https://github.com/Picovoice/porcupine) | Apache 2.0 (code) + commercial SDK | ✅ (hosted) | ✅ native | very low | ✅ very |
| **Avoid** | Snowboy, PocketSphinx, Mycroft Precise | EOL/dead/unmaintained. | | | | | | ❌ |

### Recommendation for Eve
**Primary: openWakeWord**.
- Install: `pip install openwakeword`
- Train "Eve" model using the [Colab notebook](https://github.com/dscripka/openWakeWord) with text "eve" only (no real recordings needed).
- Pair with **Silero VAD** (vad_threshold=0.5) to reduce false positives. ⚠️ Silero is **CC BY-NC 4.0** — non-commercial only. For commercial-grade, use WebRTC VAD or Picovoice VAD instead.
- Tune threshold: "Eve" is short (1 syllable) — try 0.3-0.4 to avoid false rejects.

---

## Suggested Eve voice stack (the pick)

If you want one opinionated answer:

- **Wake word**: openWakeWord, custom "Eve" model trained from text
- **ASR**: Moonshine Medium Streaming via `moonshine-voice`
- **TTS local default**: Kokoro-82M
- **TTS high quality fallback**: Edge TTS (cloud, free for personal use)
- **TTS custom voice**: OpenVoice V2 (clone from a 10s reference sample, MIT)
- **TTS future GPU tier**: Fish Speech S2 Pro

All components: free, local-first, open-source, Mac M-series friendly, with clear upgrade paths.

---

## Sources (all GitHub)

TTS: [hexgrad/Kokoro](https://github.com/hexgrad/Kokoro), [rany2/edge-tts](https://github.com/rany2/edge-tts), [fishaudio/fish-speech](https://github.com/fishaudio/fish-speech), [myshell-ai/OpenVoice](https://github.com/myshell-ai/OpenVoice), [FunAudioLLM/CosyVoice](https://github.com/FunAudioLLM/CosyVoice), [2noise/ChatTTS](https://github.com/2noise/ChatTTS), [SWivid/F5-TTS](https://github.com/SWivid/F5-TTS), [myshell-ai/MeloTTS](https://github.com/myshell-ai/MeloTTS), [rhasspy/piper](https://github.com/rhasspy/piper), [SparkAudio/Spark-TTS](https://github.com/SparkAudio/Spark-TTS), [coqui-ai/TTS](https://github.com/coqui-ai/TTS), [neonbjb/tortoise-tts](https://github.com/neonbjb/tortoise-tts), [RVC-Project/Retrieval-based-Voice-Conversion](https://github.com/RVC-Project/Retrieval-based-Voice-Conversion)

ASR: [usefulsensors/moonshine](https://github.com/usefulsensors/moonshine), [ggml-org/whisper.cpp](https://github.com/ggml-org/whisper.cpp), [k2-fsa/sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx), [openai/whisper](https://github.com/openai/whisper), [SYSTRAN/faster-whisper](https://github.com/SYSTRAN/faster-whisper), [FunAudioLLM/SenseVoice](https://github.com/FunAudioLLM/SenseVoice), [huggingface/distil-whisper](https://github.com/huggingface/distil-whisper), [alphacep/vosk-api](https://github.com/alphacep/vosk-api), [NVIDIA-NeMo/NeMo](https://github.com/NVIDIA-NeMo/NeMo), [snakers4/silero-models](https://github.com/snakers4/silero-models), [Vaibhavs10/insanely-fast-whisper](https://github.com/Vaibhavs10/insanely-fast-whisper), [m-bain/whisperX](https://github.com/m-bain/whisperX), [royshil/moonshine.cpp](https://github.com/royshil/moonshine.cpp)

Wake-word: [dscripka/openWakeWord](https://github.com/dscripka/openWakeWord), [arcosoph/nanowakeword](https://github.com/arcosoph/nanowakeword), [Picovoice/porcupine](https://github.com/Picovoice/porcupine)
