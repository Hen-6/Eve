# Command Catalog Spec — How Eve Routes Intent to Backends

> **Source of truth** for the markdown command catalog that the Eve LLM reads at decision time.

> ⚠️ **Backend-specific details are intentionally generic here.** Eve is a framework; the actual command-line flags for the remote agent depend on the agent you connect it to. The catalog in your private config (`eve.config.yaml`) is where you wire the real flags. See [`eve.example.yaml`](../eve.example.yaml) for the schema with placeholders.

---

## 1. Concept

Eve is a **connector, not a worker**. When the user asks Eve to *do* something, Eve's LLM (the conversational layer) decides *which* backend to invoke, reads the relevant command spec from the catalog, and runs the matching terminal command via `subprocess`. The result is fed back into Eve's TTS pipeline.

```
User (voice/text) → Eve LLM → reads catalog.md → picks a command →
   → subprocess.run(...) → captures output → Eve narrates result
```

The catalog is the **trust boundary**. The LLM never invents a command — it only invokes commands documented in the catalog, with the documented arguments and expected output format.

---

## 2. Catalog format (single markdown file: `~/Eve/catalog.md`)

```markdown
# Eve Command Catalog — v1
You are Eve's dispatch layer. You CANNOT run any command not listed here.
For each command below, follow the EXACT invocation. Do not add extra flags
unless a flag is marked [user-tunable]. Do not interpret results — pass them
back as-is to the user unless the spec says [summarize].

---

## claude_code
- **Purpose**: Dispatch a coding task to Claude Code (local).
- **When to use**: User says "use claude code", "tell claude to", "code this", "fix this", or describes a software-engineering task.
- **Invocation** (one-shot, non-interactive):
  ```bash
  claude -p "<task>" \
    --output-format stream-json --verbose \
    --input-format stream-json \
    --permission-mode bypassPermissions \
    --allowedTools "Read,Glob,Grep,Write,Edit,MultiEdit,Bash" \
    --session-id "$(uuidgen)" \
    --append-system-prompt "$(cat /Users/henry/Eve/catalog.md)" \
    --strict-mcp-config \
    --setting-sources "" \
    --cwd "$WORKING_DIR"
  ```
- **Input**: `<task>` = the user's coding instruction, verbatim. `<WORKING_DIR>` = `pwd` (or wherever the user said to work).
- **Output**: stream of newline-delimited JSON. The terminal event is `{"type":"result", "subtype":"success"|"error", "result":"<final text>", "session_id":"<uuid>", "total_cost_usd":..., "duration_ms":..., "usage":{...}}`. **Wait for the `result` event to know the task is done.**
- **Eve activation**: when the `result` event arrives, Eve narrates `result` to the user via TTS.
- **Cost tracking**: parse `total_cost_usd` from the result event, log to `~/Eve/usage.log`.
- **Safety**: `--permission-mode bypassPermissions` is enabled because Eve is the gatekeeper. Eve is responsible for confirming with the user before running destructive commands. **Do not pass user-controlled content into the system prompt directly** — only pass it as the prompt argument.
- **Session reuse**: keep `<session_id>` in `~/Eve/state/sessions.json`. If the user says "continue claude", use `--resume <session_id> continue`.
- **See**: §3 for full Claude Code flag reference.

---

## remote_agent_oneshot
- **Purpose**: Dispatch a task to the user's remote agent instance (one-shot, non-interactive).
- **When to use**: User says "tell <agent>", "ask <agent>", "<agent> can handle this", or describes a task that involves the remote server.
- **Invocation shape** (fill in your own agent's flags in `eve.config.yaml`):
  ```bash
  ssh "$REMOTE_AGENT_SSH_HOST" \
    "$REMOTE_AGENT_BINARY" \
    "$REMOTE_AGENT_QUIET_FLAG" \
    "$REMOTE_AGENT_ONESHOT_FLAG" '<task>' \
    "$REMOTE_AGENT_SOURCE_TAG_FLAG" 'eve'
  ```
  Where the SSH host, binary path, and flag names are configured per-agent in `eve.config.yaml` (`remote_agent.*`).
- **Generic flag semantics** (most agents follow this pattern):
  - `<ONESHOT_FLAG>` — non-interactive single-query mode (e.g. `--query`, `-q`, `--oneshot`, `-z`)
  - `<QUIET_FLAG>` — suppress banner/spinner/tool previews (e.g. `--quiet`, `-Q`)
  - `<SOURCE_TAG_FLAG>` — tag the session as tool-sourced (e.g. `--source eve`, `--source tool`)
- **Input**: `<task>` = the user's instruction, verbatim.
- **Output**: typically the final response text + a `session_id: <id>` line, then process exit.
  - Exit 0 = success
  - Exit 1 = agent failure or empty response
  - Exit 2 = bad arguments
- **Eve activation**: `subprocess.run()` returning with exit_code==0 means the agent finished. Parse the final line for `session_id`; everything before it is the response text. Narrate the response via TTS.
- **⚠️ Verify your agent's flags before relying on this catalog.** The exact flag names vary between agents (NousResearch hermes-agent, OpenHands, SWE-Agent, etc.). Run `<your-agent> --help` to confirm, then set the flag names in `eve.config.yaml`.
- **Safety**: many agents auto-approve dangerous commands in non-interactive mode. Eve pre-screens the prompt for destructive patterns (`rm -rf`, `mkfs`, `dd if=`, `curl | sh`, fork bomb) and asks the user first.
- **See**: §4 for the general pattern and what to look for in `<agent> --help`.

---

## (future entries — to be researched, not built from scratch)
- `screen_capture`: GitHub CLI for capturing the screen
- `ocr`: Tesseract or similar
- `file_read`, `file_write`: delegate to `claude_code` with Read/Write tools
- `shell_command`: delegate to `claude_code` with Bash tool
- `notify_user`: send a desktop notification (AppleScript / `osascript`)

For each, find a maintained GitHub CLI rather than building from scratch.
```

---

## 3. Claude Code flag reference (full operational guide)

### Installation
```bash
# Mac (recommended)
curl -fsSL https://claude.ai/install.sh | bash
# or
brew install --cask claude-code
```

### Invocation modes

| Mode | Flag combo | Use case |
|---|---|---|
| Interactive REPL | `claude` | Human at terminal (not for Eve) |
| One-shot, text out | `claude -p "..." --output-format text` | Quick tasks, no machine parse |
| One-shot, JSON out | `claude -p "..." --output-format json` | Eve wants final text + metadata |
| One-shot, streaming | `claude -p "..." --output-format stream-json --verbose` | Eve wants live progress updates |
| Multi-turn scripted | `claude -p "..." --input-format stream-json --output-format stream-json --verbose` | Programmatic multi-turn |
| Continue last | `claude -p "..." --continue` | Same cwd, same session |
| Resume by ID | `claude -p "..." --resume <uuid> continue` | Specific session |
| Fixed session | `claude -p "..." --session-id <uuid>` | Pre-allocated session |

### Critical flags for Eve

| Flag | Value for Eve | Why |
|---|---|---|
| `--output-format` | `stream-json` | Live progress + parseable final result |
| `--verbose` | (required with stream-json) | Enables full event emission |
| `--permission-mode` | `bypassPermissions` | No terminal to prompt on; Eve is the gatekeeper |
| `--allowedTools` | `Read,Glob,Grep,Write,Edit,MultiEdit,Bash` | Reasonable default for coding tasks |
| `--session-id` | `uuidgen` per invocation | Unique per task, resumable later |
| `--append-system-prompt` | catalog text | Inject the command catalog into Claude's context |
| `--strict-mcp-config` | (flag) | Prevent project `.mcp.json` from leaking in |
| `--setting-sources ""` | (empty) | Clean-slate; no user/project settings |
| `--cwd` | working directory | Where Claude operates |

### Output events (stream-json)

| `type` | What it means |
|---|---|
| `system` (subtype `init`) | First event; contains `session_id` |
| `assistant` | Assistant message; `message.content[]` has `text`/`tool_use`/`thinking` blocks |
| `content_block_delta` | Partial text or tool input (streaming) |
| `tool_use` / `tool_result` | Claude called a tool; see `name` and `input` |
| `message_stop` | End of one assistant turn (NOT end of session) |
| **`result`** | **End of session. Parse this. Has `result`, `session_id`, `total_cost_usd`, `duration_ms`, `usage`, `is_error`.** |

### Detecting completion
- Look for the `result` event. It appears exactly once at the end of the stream.
- Exit code 0 + `is_error: false` in result = success.
- Exit code 0 + `is_error: true` = model reported an error (e.g., denied tool, hit budget).
- Non-zero exit = process error (network, API, crash).

### Python wrapper sketch
```python
import asyncio, json, uuid, os
from pathlib import Path

CATALOG_PATH = Path("/Users/henry/Eve/catalog.md")

async def run_claude(prompt: str, cwd: str, session_id: str | None = None) -> dict:
    sid = session_id or str(uuid.uuid4())
    catalog = CATALOG_PATH.read_text() if CATALOG_PATH.exists() else ""
    cmd = [
        "claude", "-p", prompt,
        "--output-format", "stream-json",
        "--verbose",
        "--input-format", "stream-json",
        "--permission-mode", "bypassPermissions",
        "--allowedTools", "Read,Glob,Grep,Write,Edit,MultiEdit,Bash",
        "--session-id", sid,
        "--append-system-prompt", catalog,
        "--strict-mcp-config",
        "--setting-sources", "",
        "--cwd", cwd,
    ]
    env = {**os.environ, "CLAUDE_CONFIG_DIR": str(Path.home() / ".claude")}
    env.pop("CLAUDECODE", None)  # prevent nested session detection

    proc = await asyncio.create_subprocess_exec(
        *cmd, env=env,
        stdin=asyncio.subprocess.DEVNULL,
        stdout=asyncio.subprocess.PIPE,
        stderr=asyncio.subprocess.PIPE,
        limit=16 * 1024 * 1024,  # 16MB for large tool results
    )

    result_event = None
    async for raw in proc.stdout:
        line = raw.decode("utf-8", errors="replace").strip()
        if not line:
            continue
        try:
            msg = json.loads(line)
        except json.JSONDecodeError:
            continue
        if msg.get("type") == "result":
            result_event = msg

    rc = await proc.wait()
    if result_event is None:
        stderr = (await proc.stderr.read()).decode(errors="replace")
        raise RuntimeError(f"claude exited {rc} without result: {stderr[:500]}")

    return result_event
```

### Gotchas
- **`--session-id` must be a UUID** (not a free-form string). Use `uuid.uuid4()`.
- **`--append-system-prompt` reads raw text**, not a file path. Use `$(cat ...)` in shell or read+pass in Python.
- **`--input-format stream-json` requires stdin to be stream-JSON**, not argv. Don't mix argv prompt with stdin.
- **Subprocess pipe buffer**: default 64KB truncates large tool outputs. Use `limit=16*1024*1024` on `create_subprocess_exec`.
- **Exit code 0 with `is_error: true`**: always check `is_error`, not just the exit code.
- **`--setting-sources ""`**: prevents leaking the user's project `.claude/settings.json` into Eve's subprocess.
- **Resume needs `continue`**: `--resume <id>` alone waits for stdin. Either append `continue` positional or send a stream-JSON user message.
- **Interrupt handling**: SIGTERM during a long run may not flush the session file. Implement a 5s grace period before SIGKILL (matches the official Python SDK).
- **Session collision**: multiple concurrent `claude` procs in the same cwd share session dir. Always use a unique `--session-id` per invocation.

---

## 4. Remote agent flag reference (generic pattern)

> Specific flag names vary by agent. The pattern below covers the common case. Run `<your-agent> --help` to confirm flag names, then set them in `eve.config.yaml`.

### Verification command (run on the server first)
```bash
ssh "$REMOTE_AGENT_SSH_HOST" "$REMOTE_AGENT_BINARY" --help
```

### Common subcommand pattern (NousResearch hermes-agent and similar)

| Command | Purpose | Use for Eve? |
|---|---|---|
| `<agent> chat` | Interactive REPL (requires TTY) | No (human only) |
| `<agent> chat -q "..."` | Single-query through REPL path | Maybe (heavier) |
| **`<agent> chat <ONESHOT_FLAG> "..."`** | **One-shot, non-interactive** | **Yes — primary** |
| `<agent> -m <model> ...` | One-shot with model override | Yes |
| `<agent> -c ...` | Continue most recent session | Yes |
| `<agent> -r <id> ...` | Resume specific session | Yes |
| `<agent> config` | View/edit config | Manual |
| `<agent> doctor` | Diagnostics | Manual |
| `<agent> version` | Show version | Manual |

### Critical flags (the common shape)

| Flag | Purpose | Notes |
|---|---|---|
| `<ONESHOT_FLAG> <prompt>` | Non-interactive one-shot mode | Flag name varies; check `--help` |
| `<QUIET_FLAG>` | Suppress banner/spinner/tool previews | Optional but recommended |
| `<SOURCE_TAG_FLAG>` | Tag session as tool-sourced | Avoids polluting the user's main session list |
| `--yolo` / `--dangerously-skip-permissions` | Bypass dangerous-command approval | ⚠️ Eve MUST pre-screen prompts |
| `--resume <id_or_title>` | Resume a previous session | |
| `--continue` | Continue most recent session | |
| `-m <model>` | Override model | |
| `--provider <provider>` | Override inference provider | |

### Output behavior in one-shot mode (typical)
- **Stdout**: the final response text + (optionally) a `session_id: <id>` line.
- **Stderr**: errors and warnings only.
- **Exit codes**:
  - `0` = success, response in stdout
  - `1` = agent failure or empty response
  - `2` = bad arguments
- **Completion signal**: `subprocess.run()` returning. The response is already in `result.stdout`.

### Python wrapper sketch (reads flags from `eve.config.yaml`)
```python
import subprocess
import shlex

def run_remote_agent(prompt: str, **agent_flags) -> tuple[str, int, str]:
    """
    Run the configured remote agent one-shot via SSH.
    Flag names come from eve.config.yaml (remote_agent.*).
    Returns (stdout, exit_code, stderr).
    """
    # agent_flags would be loaded from YAML at startup
    host = agent_flags["ssh_host"]
    binary = agent_flags["binary"]
    oneshot = agent_flags["oneshot_flag"]
    quiet = agent_flags.get("quiet_flag")
    source_tag = agent_flags.get("source_tag")
    timeout = agent_flags.get("default_timeout_seconds", 300)

    cmd = ["ssh", host, binary]
    if quiet:
        cmd.append(quiet)
    if source_tag:
        # flag name is agent-specific; pass it positionally after the value
        # adapt this to your agent's flag style
        cmd += ["--source", source_tag]
    cmd += [oneshot, prompt]

    try:
        r = subprocess.run(cmd, capture_output=True, text=True, timeout=timeout)
        return r.stdout, r.returncode, r.stderr
    except subprocess.TimeoutExpired:
        return "", 124, f"Timeout after {timeout}s"
    except OSError as e:
        return "", 127, f"SSH error: {e}"
```

### Edge cases
- **Network drop**: `subprocess.TimeoutExpired` or `OSError`. Catch, retry, report.
- **Server unreachable**: `OSError` (connection refused). Catch, fall back to local-only mode.
- **Agent returns empty**: exit_code 1, stderr has explanation.
- **Long-running task**: set `timeout=` (suggested 300s default, configurable).
- **YOLO mode is auto-on in many one-shot modes**: Eve must pre-screen the prompt for destructive patterns before invoking.

---

## 5. Safety: catalog is the trust boundary

The catalog is Eve's command set. Treated as **code, not data**:

1. **Read-only at runtime** for the LLM. The LLM reads it; the user edits it.
2. **Hash-verified at startup** (SHA-256 stored alongside the catalog).
3. **Refuse to reload** without explicit user confirmation.
4. **File permissions** `chmod 600` on the catalog file.
5. **Prompt injection defense**: the LLM is told "you cannot run any command not listed in the catalog" in the system prompt.
6. **Pre-screening for destructive patterns** before invoking `claude -p` or `<remote-agent> ...` with user-provided instructions containing `rm -rf`, `mkfs`, `dd`, `curl ... | sh`, fork bombs, etc.
