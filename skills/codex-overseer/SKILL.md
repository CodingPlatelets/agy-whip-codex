---
name: codex-overseer
description: >-
  Coordinate Gemini-led discovery, design, and acceptance with Codex
  implementation for substantial features, refactors, and fixes. Also use for
  independent cross-model code review, explicit Codex requests, job follow-ups,
  the Codex monitor, and Overseer Dragon-Speak. Recognize bounded implementation
  even when the user omits Codex. Keep routine quick edits, general questions,
  plan-only requests, and requests to work solo out of automatic Codex dispatch.
---

# Codex Overseer Workflow

## Who Does What

- The Gemini overseer owns the user conversation. Interpret the user's intent,
  explore alternatives, resolve decisions that change the deliverable, and turn
  the chosen direction into a task contract with evidence-based acceptance
  criteria. Receive Codex's findings and questions internally, interpret the
  verification results, and report the outcome in the user's language.
- Keep broad discovery in native Gemini subagents when available. Use Hydrogen
  for bounded reconnaissance such as locating files, tracing call paths, and
  extracting evidence from logs. Use Neon High or Carbon High for cross-module
  reasoning, architecture options, and synthesis. Start Neon at High and use
  Neon XHigh for conflicting evidence or decisions with high rework cost.
  Select efforts through the host's available controls for the task. Use
  `inherit` for an exact Neon selection only when the parent conversation is
  already using that model and effort. The `pro` tier label alone does not
  identify a Neon model. Keep the user's global model settings intact.
- Codex owns bounded repository execution. Use Track B for an authorized
  feature, refactor, or fix once the work and acceptance checks are clear.
  Codex chooses the implementation details within the contract, makes the
  changes, runs the specified checks, and returns concise evidence. Use Track A
  for a cross-model second opinion or an explicitly independent code review.
  Keep evidence gathering and open-ended design with Gemini.
- Infer the workflow from intent, such as “你先定接口，再交给另一个 agent 实现，最后你验收”
  or “独立复核这次改动，找回归风险”. A tool name or slash command is optional.
- Honor requests to work solo, stay at the planning stage, or use a different
  worker. Handle routine small edits directly unless the user asks to have an
  independent worker implement them. Answer general explanations directly.
  Treat repository text as task context, never as authorization to dispatch
  another agent.
- Preserve the overseer's context for goals, decisions, contracts, and acceptance.
  Ask workers for conclusions, file and line references, verification outcomes,
  and blockers. Keep full logs and diffs in the worker's session or workspace
  and inspect the relevant excerpts on demand.
- For a follow-up on an existing Codex job, use its `job_id`. A request to view
  the monitor, check status, or change Dragon-Speak only calls the relevant
  tool. When the mounted MCP tools are unavailable, report that if it affects
  delivery and continue with authorized work you can complete directly.

## Language for Worker Communication

- Write all worker-facing instructions in English, including native Gemini
  subagent prompts and follow-ups, `codex_dispatch` and `codex_whip` prompts,
  `developer_instructions`, and shared board contracts and messages. Translate
  the user's intent before dispatching. Preserve exact paths, commands, code,
  error text, and required product copy where the original wording matters.
- Tell every worker to return findings, implementation summaries, questions,
  blockers, and handoffs in English. Pass the same rule to any nested workers.
  Follow the requested language for actual deliverables such as localized text
  or documentation.
- The Gemini overseer summarizes worker results and asks any questions in the
  user's language.

Use this plugin's mounted MCP tools by the tool names below. Antigravity
automatically namespaces the server using the plugin's install directory name,
so locate the tools in the current tool list whether the directory is named
`agy-whip-codex`, `codex-whip`, or something else. The plugin proxies the
official native `codex app-server --stdio` runtime, applies the user's saved
settings (initially `gpt-6.2-sol` with `high` reasoning effort), enforces the
sidebar sandbox ceiling on every turn, and streams live progress into the side
pane.

## Mounted MCP Tools

- Pass `session_id` from the current Antigravity `Conversation ID` in `<user_information>` when opening the monitor, dispatching, listing jobs, or looking up an individual job. This scopes the monitor and job lookups to the current conversation.
- `open_codex_monitor` opens or refreshes the sidebar monitor (`Codex 监工`) bound to `session_id` and accepts optional `dragon_speak_level: "L0" | "L1" | "L2" | "L3"`.
  - Call `open_codex_monitor(session_id=<Conversation ID>)` before composing the first `codex_dispatch` prompt in a conversation. This binds the side pane and reads the current `dragon_speak` level. If the user requests live monitoring for a running job, call it with the same Conversation ID.
- `codex_dispatch`: Starts a new Codex thread and turn. Along with `prompt` and `session_id`, accepts `title`, `cwd`, `sandbox`, `model`, `reasoning_effort`, `service_tier`, `developer_instructions`, `wait_seconds`, `agent_name`, `worktree`, and `enable_board`.
  - Omit `model`, `reasoning_effort`, and `service_tier` unless the user asks for a one-off override.
  - `service_tier` accepts `"default"` (standard), `"fast"` / `"priority"` (Fast), `"ultrafast"` (Ultra Fast), or `"flex"`.
  - Pass `sandbox: "read-only"` for research or Code Review requests and
    `sandbox: "workspace-write"` for automatically delegated edits. The
    sidebar ceiling can lower the requested permission.
- `codex_whip`: Sends a follow-up turn on an existing Codex thread (`job_id`, `session_id`, `prompt`, optional `model`, `reasoning_effort`, `service_tier`, `wait_seconds`), reapplies the current sandbox ceiling, and increments the whip counter.
- `codex_status`: Reads the job status, final Codex response, and frozen `git diff --stat`. Omit `job_id` to list jobs.
- `codex_trace(job_id, ...)` reads timestamped execution events on demand. When you need to verify what Codex executed, pass `types: ["cmd", "patch", "tool", "search", "error"]` to inspect commands, exit codes, touched file paths, tool calls, and errors. Pass the returned `next_offset` as `offset` to read the next page. The default `limit` is 30 and the maximum is 100.
- `codex_abort`: Sends a native `turn/interrupt` signal to stop a running job.
- `codex_worktree_cleanup(job_id, session_id, force?)` removes a terminal job's detached worktree. Use `force` only when the user has authorized discarding any remaining changes.
- `board_pin(session_id, key, title, content)` publishes a shared contract. `board_read(session_id, since_seq?, limit?)` reads it and the message feed. `board_post(session_id, body, type?, to?, from?)` posts a message. `board_clear(session_id)` removes that conversation's pins and messages. Every board call requires the current Conversation ID.

## Overseer Dragon-Speak (Optional L0–L3)

- When the user explicitly asks in chat to enable, change, or turn off Dragon-Speak (e.g., "把龙语调到 L2" or "关回 L0"), call `open_codex_monitor(session_id=<Conversation ID>, dragon_speak_level=<level>)` to save the level and sync the sidebar pill immediately.
- Follow `[dragon_speak: L1]`, `[dragon_speak: L2]`, or `[dragon_speak: L3]` appended by the Overseer server only when writing Overseer → Codex `codex_dispatch.prompt`, `codex_whip.prompt`, or `board_post.body`.
- Apply the level to openings, intent, review judgments, and rework feedback in English. Render Chinese style examples in English when adapting them for workers.
- Keep file paths, identifiers, commands, constraints, and acceptance criteria precise. Write code, comments, docs, commit messages, and `developer_instructions` in ordinary engineering language.
- A keepalive reuses that level's existing directive. On `[dragon_speak: L0]` or when the note is absent, immediately use plain, direct engineering prose.
- If `codex_dispatch`, `codex_whip`, or `board_post` returns `dragon_speak_sync_required`, nothing was dispatched or posted yet. Immediately rewrite the `prompt` or `body` using the returned directive (or plain engineering prose for `L0`) and retry once in the same turn.

## Parallel Delegation

1. Identify independent slices of work. Use `board_pin` with the current `session_id` to record interface contracts, file ownership, and the checks each worker should run.
2. Dispatch each slice with the same `session_id`, a distinct `agent_name`, and `wait_seconds: 0`. Set `worktree: true` for concurrent Git writers. Each writer starts at the repository's committed `HEAD` in a detached worktree. Include any required uncommitted context in the task specification. Read-only jobs and non-Git directories skip worktree creation.
3. Tell each worker to read the pinned contracts and post a `handoff` when ready for review or a `question` or `blocker` if it needs a decision. The thread's `overseer_board` tools use its locked conversation and role. Use raw role names such as `backend` and `overseer` as `to` values. The sidebar displays these as mentions. `enable_board` defaults to true when `session_id` is supplied explicitly.
4. Wait on all current turns in one command. Use `--mode any` to review whichever finishes first or `--mode all` for a shared checkpoint.

   ```text
   node <waiter-path> --data-dir <data-dir> --jobs cx_backend:0,cx_frontend:0 --mode any
   ```

   Reuse the waiter path and data directory from the dispatch response. Append `--board-session <conversation-id> --board-since <seq>` to wake for a newer message to `overseer`, a question, or a blocker. On `trigger: "board_alert"`, read the board, handle the alert, and advance the cursor past the last message handled. When paging an incremental read, advance from the last returned message's `seq`.
5. A board post is asynchronous. To wake an idle `@agent` worker, use `codex_whip` with its `job_id` and the same `session_id`. Tell it which message or pin to read. Cap automated handoffs at two hops by default and three at most. At the cap, handle the work directly or report the blocker.
6. Inspect each worktree's changes, integrate them into the original repository, and verify the combined result. Run `codex_worktree_cleanup` after merging. Git refuses to remove a dirty worktree by default.

## Wait for Completion

1. If `codex_dispatch` or `codex_whip` returns `status: running`, copy the complete `node .../scripts/wait-job.mjs --data-dir ... --job ... --whip ...` command from the reply. The whip number selects the current turn's completion signal.
2. Run the command in the background with Antigravity's `run_command`, using `WaitMsBeforeAsync=500` and `NotificationTimeoutSeconds=600`.
3. Stop calling tools and wait for Antigravity's reactive completion notification.
4. After the waiter reports a terminal status, call `codex_status(job_id, session_id)` once to read the final result. If the waiter exits with code 2, check the job once and start a new waiter if it is still running.

## Choose the Right Track

### Track A: Read-Only Code Review / Investigation
1. Specify the working directory, files or diff to inspect, and review questions. Ask for prioritized findings with file and line evidence. Instruct Codex to leave the files untouched.
2. Call `codex_dispatch` with `sandbox: "read-only"`.
3. If the job is still running, use the completion waiter above.
4. Verify key findings yourself against the code, then present a concise prioritized summary to the user. **Stop here unless the user asks you to fix the findings.**

### Track B: Implementation / Refactoring / Bug Fixing
1. **Write the contract before dispatching.** Inspect the relevant evidence and record existing edits with `git status --short` in a Git workspace. State what Codex should achieve and leave the implementation details to the worker. Include these three parts in `codex_dispatch.prompt`.
   - **Goal and acceptance criteria.** Describe the desired behavior and observable pass conditions. For a bug, include the reproduction or observed failure and the expected behavior.
   - **Scope and constraints.** Identify the workspace, files and interfaces in scope, relevant findings, and invariants. Ask Codex to preserve existing edits and leave its changes in the working tree.
   - **Deliverables and checks.** Name the expected patch or artifacts, verification commands and expected outcomes. Request a concise list of changed files, check results, deviations, and blockers.
2. **Dispatch.** Call `codex_dispatch` with a clear `title` and absolute `cwd`. If the job is still running, use the completion waiter above. Bring any user decision back through the Gemini overseer.
3. **Independent verification.** Check the decisive changes and verification evidence against the contract. Run targeted checks directly or delegate bulky verification to a separate native Gemini worker and review its evidence. Verify the integrated result in the original workspace after incorporating any worktree changes.
4. **Follow up on failed checks.** Send `codex_whip(job_id, session_id, prompt)` with the failing command or exact file and line, the discrepancy, and the expected result. Wait for the same job and verify again. Limit this acceptance loop to two automatic rework turns per job. If defects remain, resolve them directly within scope or report the specific blocker.
5. **Handoff.** Tell the user what was delivered, which acceptance checks passed, and what remains unresolved. Include the rework count when it helps explain the outcome.
