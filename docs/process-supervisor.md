# Process Supervisor — Long-Running Job Supervision

The hardest part of Eve's "secretary" function is not invoking Claude Code
or a remote agent — it's knowing **when they're done** and **narrating the
result back to the user**. This doc designs the process supervisor.

---

## Goals

1. **Reliable completion detection**: Eve knows when a backend has finished, even if the result is empty, the connection dropped, or the process crashed.
2. **State persistence**: if Eve restarts mid-job, the job state is on disk and Eve can resume monitoring.
3. **Timeout handling**: long-running jobs are not infinite. Default 5 minutes, configurable per-command.
4. **Eve activation**: when a job completes, Eve re-engages (TTS + avatar + maybe typed message) and narrates the result.
5. **Cost / duration tracking**: every Claude Code call logs cost; every remote-agent call logs duration.
6. **No duplicate work**: if the user triggers the same job twice, the second instance doesn't fire.

---

## Architecture

```
User (voice/text) → Eve LLM
                     │
                     ├──► catalog command (e.g. claude_code or remote_agent_oneshot)
                     │        │
                     │        └──► subprocess invocation
                     │              │
                     │              └──► ProcessSupervisor.submit(job_id, proc, kind)
                     │                          │
                     │                          ├──► write to ~/.eve/jobs/<job_id>.json
                     │                          ├──► set timeout watchdog
                     │                          ├──► parse output for completion event
                     │                          │
                     │                          ▼
                     │              on completion (or timeout, or error):
                     │                          │
                     │                          ├──► update job state to "done"|"timeout"|"error"
                     │                          ├──► push notification to Eve's persona layer
                     │                          │      │
                     │                          │      └──► avatar emotion + TTS narration
                     │                          │             + optional desktop notification
                     │                          │
                     │                          └──► archive job result to ~/.eve/jobs/done/
```

---

## Job lifecycle states

```
queued → running → (done | timeout | error | cancelled)
                       │
                       └──► archived
```

State persisted at every transition. Eve reads `~/.eve/jobs/` on startup to find any `running` jobs whose process is dead → mark as `error` with reason `eve_restarted`.

---

## Job record schema (JSON)

```json
{
  "job_id": "uuid",
  "kind": "claude_code" | "remote_agent_oneshot" | "shell" | "screen_capture",
  "created_at": "2026-06-12T12:34:56Z",
  "started_at": "2026-06-12T12:34:57Z",
  "finished_at": null,
  "state": "running",
  "command": ["claude", "-p", "Fix the auth bug", "..."],
  "cwd": "/Users/henry/project",
  "session_id": "abc-123",
  "timeout_seconds": 300,
  "input": {
    "user_prompt_preview": "Fix the auth bug in login.py",
    "user_instruction": "...",
    "target": "claude_code" | "remote_agent_oneshot"
  },
  "result": null,
  "error": null,
  "log_path": "/Users/henry/.eve/jobs/uuid.log"
}
```

---

## Completion detection per backend

### Claude Code (stream-json)
- Read stdout line-by-line.
- Find the `{"type": "result", ...}` event.
- Parse `result`, `session_id`, `total_cost_usd`, `duration_ms`, `usage`, `is_error`.
- Mark done; push to persona layer.

### Remote agent (one-shot)
- `subprocess.run()` returning is the completion signal.
- Read `result.stdout` = final response text.
- Read `result.returncode`: 0 = success, 1 = failure, 2 = bad args.
- If exit 0 and stdout non-empty → done.
- If exit non-zero → error.
- If `TimeoutExpired` → timeout.
- (If the agent's output includes a `session_id:` line, parse it from the last line for resume support.)

### Generic shell command
- `subprocess.run()` returning. Exit 0 = success, non-zero = error.
- Capture stdout, stderr, return code.

---

## Eve activation on completion

When a job finishes, the supervisor calls `persona_layer.notify(result)`:

```python
# In persona_layer.py
async def notify(self, result: JobResult) -> None:
    """
    Eve re-engages with the user. Speaks the result, plays emotion,
    optionally shows a desktop notification.
    """
    # 1. Generate TTS narration of the result
    narration = await self.summarize_for_tts(result)  # truncate if long

    # 2. Pick an emotion (e.g., 'happy' for success, 'concerned' for error)
    emotion = 'happy' if result.ok else 'concerned'

    # 3. Speak it
    await self.tts.speak(narration, emotion=emotion)

    # 4. Update Live2D expression
    self.live2d.set_expression(emotion)

    # 5. If user is AFK or the result is long, also a desktop notification
    if result.duration_seconds > 60 or self.user_is_afk():
        self.notify_desktop(
            title=f"Eve: {result.kind} done",
            body=result.summary[:200],
        )

    # 6. Push to chat history
    self.history.append({
        "role": "assistant",
        "content": narration,
        "source_job": result.job_id,
    })
```

---

## Idempotency / duplicate prevention

Before submitting a job, check:

```python
async def submit(self, job: Job) -> Job:
    # Check for duplicates: same kind + same user_prompt within last 60s
    for existing in self.recent_jobs(window_seconds=60):
        if (existing.kind == job.kind
            and existing.input.user_instruction == job.input.user_instruction
            and existing.state in ("queued", "running")):
            return existing  # return the existing job, don't fire a new one
    # Else, new job
    job.job_id = str(uuid.uuid4())
    self.persist(job)
    asyncio.create_task(self._run(job))
    return job
```

---

## Timeouts

- Default: 300s (5 min) for Claude Code / remote agent.
- Configurable per-command in the catalog.
- On timeout: SIGTERM the process; wait 5s; SIGKILL if still alive.
- Mark job as `timeout`; notify Eve; narrate "the job took too long — should I keep waiting, or check the latest output?"

---

## Watchdog & crash recovery

- On Eve startup: scan `~/.eve/jobs/` for jobs in `running` state.
- For each, check if the recorded PID is still alive (use `os.kill(pid, 0)`).
- If alive → continue monitoring (or attach a new supervisor to its stdout pipe if possible).
- If dead → mark as `error` with `error: "eve_restarted_while_running"`, surface to user on next interaction.

For SSH-based backends, the PID is the local `ssh` process, not the remote agent. If `ssh` died but the remote process is still running, we lose tracking. **Mitigation**: use a heartbeat file on the server written by a wrapper script, and check it periodically.

---

## Cost / usage logging

Append to `~/Eve/usage.log` on every job completion:

```json
{"timestamp": "2026-06-12T12:34:56Z", "kind": "claude_code", "job_id": "...", "cost_usd": 0.00234, "duration_ms": 15234, "input_tokens": 3421, "output_tokens": 891, "is_error": false}
```

Aggregate by day/week/month. Surface in a future `/eve-stats` slash command or web UI.

---

## Concurrency

- One job runs at a time per backend (configurable).
- Multiple jobs across backends CAN run in parallel.
- A single Eve orchestrator queue serializes the **narration** of results so the avatar doesn't speak two things at once.

---

## Failure modes & mitigations

| Failure | Detection | Response |
|---|---|---|
| Subprocess crashes | Non-zero exit, no result event | Mark error; narrate "X failed: Y" |
| Network drop (SSH) | SSH process exits with error, OSError, timeout | Mark error; offer retry |
| User closes laptop mid-job | Eve process suspended | On wake, check job state; resume or mark error |
| Eve process killed | At next startup, scan jobs dir | Mark running-but-orphan jobs as error |
| Duplicate job | idempotency check | Return existing job |
| Long output (Claude Code) | stream-json volume high | Truncate to result only; don't narrate full trace |
| Malicious prompt injection | catalog hash mismatch | Refuse to run; prompt user to verify catalog |
