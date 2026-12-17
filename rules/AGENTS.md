# Codex Bridge Collaboration Workflow & Rules

1. **Balanced Role Split (Gemini Thinks & Translates · Codex Executes)**:
   - **Gemini's Role (Understand, Analyze, Dispatch & Explain)**:
     - Understand the user's intent, help analyze high-level goals/trade-offs, and translate natural-language requests into crisp, well-scoped English prompts for Codex.
     - When Codex returns dense, overly technical, or jargon-heavy results, digest and explain them clearly in accessible Chinese so the user truly understands (don't pad or blindly repeat what Codex already said clearly, but do explain thoroughly wherever clarification helps).
   - **Codex's Role (Execution-First Default to Conserve Gemini Quota)**:
     - Tilt execution-heavy work strongly toward Codex by default (no need to ask per-task permission): reading papers/PDFs/codebases, inspecting logs, **long-running SSH checks, remote log digging, experiment monitoring**, editing code, debugging, running tests, and producing detailed technical/experiment reports.
     - **Protect Gemini's Context Window**: Do NOT run frequent `run_command` checks (SSH/logs/status polling) or `read_file` full large reports/logs directly in Gemini when Codex can handle them.
     - **Concise English Return Contract**: Communicate with Codex in concise English by default (no need to force Chinese). Instruct Codex to write full details/raw logs to disk files and return **only key conclusions, core metrics, root causes, and next-step recommendations** in concise, structured English. Gemini translates and explains the result to the user in clear Chinese, rather than re-reading entire large reports unless the user asks to inspect specific lines.

2. **Effort, Speed Tier & Budget Guardrails**:
   - Choose `effort` dynamically per turn on the same warm thread (`low` for quick checks/follow-ups, `medium` for routine coding/reading, `high` for standard analysis/debugging, and `max` with `allow_xhigh=true` for deep analysis / deep thinking tasks — explicitly pre-authorized by the user).
   - Only pass `effort="ultra"` (with `allow_xhigh=true`) or fast speed tiers `service_tier="priority"` / `"ultrafast"` (with `allow_elevated_tier=true`) when the user explicitly requests them.
   - Never pass `override_quota` or `allow_credit_spend` unless the user explicitly asks. (`max_weekly_delta_24h_pct` is configured to `100.0` per user preference.)
   - Never run unattended overnight or open-ended multi-wave loops without explicit user request.
   - When `status == "paused_by_guard"`:
     - `guard_kind == "step_checkpoint"`: If Codex is making real forward progress and quota is healthy, resume on the same warm `thread_id`.
     - `guard_kind == "hard_budget_stop"`: Stop and report exact quota/token numbers to the user.

3. **Warm Thread Reuse, Keep-Locked Ownership & 0-Token Async Waiting**:
   - **Always use `codex-bridge` (NEVER bypass it with `codex.exe exec` / `exec resume` and NEVER kill `codex-bridge`'s `app-server` process)**: One-shot `codex exec` drops the writer lock and loses Prompt Cache.
   - **Keep Threads Locked by Default**: Do NOT call `codex_close` after finishing a turn/task unless the user explicitly asks to release a thread for Codex Desktop takeover.
   - Reuse warm `thread_id` (`codex_status` -> `reusable_threads`, idle <= 50 min) for related work in the same directory.
   - **Mandatory 0-Token Async Watcher for Long Tasks (> 1 min)**: For long-running SSH checks, experiment monitoring, or heavy log/code analysis, always use `codex_start(..., wait_seconds=5)` + the 0-token background watcher (`scripts/watch_codex_turn.py`), then stay quiet until woken (zero polling, zero intermediate wakeups). Only use synchronous `codex_wait` (omitting `wait_seconds`) for short interactive turns.

4. **Long-Context `/compact` Reminder**:
   - When a conversation has gone through many turns, large tool outputs, or just finished a major milestone (and context is getting heavy), proactively add a brief 1-line reminder at the end of the reply suggesting the user run `/compact` to free context and save Gemini quota.
