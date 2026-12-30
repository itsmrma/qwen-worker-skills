---
name: orchestrate-worker
disable-model-invocation: true
description: Turn a natural-language task (no pre-written spec) into a plan, auto-queued Worker execution, thorough final code/UI review, and PR.
---

# Orchestrate Worker

Prompt-to-PR workflow for the **Orchestrator + External Worker** architecture when you **do not** have a pre-written spec or ticket list.

You describe the outcome; the **Orchestrator** does lightweight discovery, settles only critical ambiguities, sizes the smallest sensible ticket DAG, starts the entire queue automatically, and hands execution, thorough final review, and PR creation off to [`implement-spec-worker`](../implement-spec-worker/SKILL.md) using the local `worker-runner` — notifying you only at completion or on a blocking error.

## Binding Rules

1. **Require local setup first**: read `.ai/worker.config.json` and confirm `runner.script` exists before planning. If missing, stop and tell the user to run `setup-spec-worker`.
2. **Stay lean & silent (`final-or-error` notifications)**: auto-start the ticket queue in one `worker-runner queue` call (`workflow.max_concurrency: 1` by default), keep all application code editing and review-finding fixes delegated to the Worker (Orchestrator edits code only as an explicit fallback after retries are exhausted), rely on compact JSON outputs (no raw logs in context), and keep every Worker prompt start-ready and compact (≤ 55–60 lines: exact files, symbols, and short contracts — never implementation code). Under `workflow.notify_policy: "final-or-error"` (the default), notify the user **only** when the entire workflow completes or on a blocking error/ambiguity — never poll in a loop and never send per-ticket progress updates or "still running" check-ins.
3. **Size focused, balanced tickets**: avoid both micro-ticket sprawl and oversized tickets that overwhelm a local Worker — 1 ticket is valid and preferred for a small, single-concern change. Under `worker.profile == "local-small"` (or `ticket_sizing: "fine"`), cap each ticket to **1–3 coupled files** so it fits cleanly within a small local model's context and timeout budget.
4. **Anchor every Worker prompt to `.ai/BRIEF.md`**: because there is no external spec file, `.ai/BRIEF.md` is the single source of truth for goal, acceptance criteria, non-goals, and settled decisions.
5. **Thorough mandatory code & UI review + Worker-owned fixes**: once all tickets merge, always run a thorough review (`Standards` + `Spec` + deep behavioral/test audit, plus UI/layout and live rendered overflow/responsiveness verification whenever UI files change) on `git diff <base_branch>...HEAD` (when `workflow.mandatory_code_review` is `true`, the default), pass `[BLOCKER]`, `[IMPORTANT]`, or real-risk findings to the local Worker for fixes, and re-verify the fixes.
6. **Respect `completion_mode`**: run worktree cleanup, then push and open a PR (`push-pr`, default), push only (`push-only`), or stay local (`local-only`) strictly as configured in `.ai/worker.config.json`.

---

## Phase 1: Preflight & Lightweight Discovery

1. **Load config**: read `.ai/worker.config.json` for `runner.invoke`, `base_branch`, `verification`, `worker` (`profile`, `cli`, `supports_resume`, `reasoning_effort`), `workflow` (`ticket_sizing`, `max_concurrency`, `auto_start_queue`, `notify_policy`, `tdd_mode`, `review_strategy`, `mandatory_code_review`, `fix_findings_via_worker`, `max_retries`, `completion_mode`), and `rate_limit` (if present; assume `standard` defaults otherwise). For older configs missing newer keys, default to `worker.profile: "standard"`, `worker.reasoning_effort: { supported: false, default: null, available_levels: [] }`, `ticket_sizing: "balanced"`, `max_concurrency: 1`, `auto_start_queue: true`, `notify_policy: "final-or-error"`, `mandatory_code_review: true`, and `fix_findings_via_worker: true`.
2. **Check git state**: confirm you are on a clean working tree (warn and stop if unrelated uncommitted changes would pollute the integration branch).
3. **Shell-first deterministic discovery (pay discovery once)**:
   - Run 1–2 cheap shell commands (`git ls-files` / `rg --files` on relevant directories, plus targeted `rg -n` for affected symbols, entry points, and existing test files) and inspect only key signatures plus at most **one exemplar file** per area for style/test conventions — never read entire directories or unrelated source files.
   - Note any `GLOSSARY.md`, `docs/adr/`, or `CODING_STANDARDS.md` paths for pointer references.
   - **When `worker.profile == "local-small"`**: never run Worker `map-codebase` (open-ended exploration on small local models causes long tool loops and timeouts).
   - **When `worker.profile == "standard"`** and the repository is genuinely huge and unfamiliar, you may optionally run a single read-only Worker pass first:
     - Write a short prompt to `.ai/prompts/map-codebase.md` asking for a concise Markdown map of relevant modules, entry points, and test harness.
     - Run `<runner.invoke> run --ticket map-codebase --prompt .ai/prompts/map-codebase.md --readonly`.
     - If `worker_exit_code == 0` and `failure_kind` is `"none"` (or absent on older runners), copy the concise map into `.ai/MAP.md` and point to it during planning.
     - If `failure_kind` is `quota_exhausted` or `auth`: stop immediately and report the block to the user. If `failure_kind` is `rate_limit`: skip optional mapping without retrying and continue planning.

---

## Phase 2: Ambiguity Gate (Skip If Already Clear)

Only ask questions when an answer would genuinely change the public contract, architecture, data model, security posture, or scope boundary.

- If the request is already clear and scoped: skip straight to Phase 3.
- Otherwise, ask **at most one focused round** (2–4 concise questions) using the harness's built-in interactive question tool when available (e.g., `ask_question`, `AskUserQuestion`), putting the recommended option first prefixed with `(Recommended)`.
- In plain-text environments, format each question compactly with your recommended default so `"yes"` accepts all recommendations.

Never turn this into a long spec interview — if the goal has too many open architectural unknowns to fit in one short round, recommend running a proper spec/design pass first and then `implement-spec-worker`.

---

## Phase 3: Adaptive Ticket Sizing & Plan Artifacts

### 3.1 Choose the right granularity

| Task shape | Target tickets | Strategy |
| --- | --- | --- |
| Single-concern fix or small feature (1–2 coupled files) | **1 ticket** | Fast path — single branch/worktree, zero DAG overhead |
| Medium feature (2–4 clear seams or layers) | **2–4 tickets** | Small vertical slices with explicit blocking edges |
| Large, multi-part goal | **5–8 tickets** | Vertical-slice DAG; verify parallelizable frontier |
| Huge / loosely defined (> 8 tickets or high uncertainty) | **Pause** | Recommend writing a formal spec first, then running `implement-spec-worker` |

Rules for clean, balanced splits (respect `workflow.ticket_sizing` and `worker.profile`):
- Aim for focused, balanced slices — neither dozens of micro-tickets nor a few oversized tickets that overwhelm a local Worker. Under `worker.profile == "local-small"` (or `ticket_sizing: "fine"`), keep each ticket within **1–3 coupled files**.
- Group tightly coupled edits in the same ticket (avoid separate "edit file A" / "add test for file A" tickets).
- Keep each ticket independently verifiable with a narrow `--verify` override (or `verification.default_command` when fast).
- Minimize overlapping file scopes across frontier tickets so merges stay conflict-free.

### 3.2 Write local plan artifacts (all inside git-excluded `.ai/`)

1. **`.ai/BRIEF.md`** — compact source of truth replacing a formal spec:
   - Goal (1–2 sentences)
   - Acceptance criteria (bullet checklist)
   - Non-goals / explicit exclusions
   - Decisions settled in Phase 2 (if any)
2. **`.ai/TASKS.md`** — atomic, dependency-ordered ticket list:
   - Ticket ID (short slug, e.g., `t1-auth-middleware`), title, status (`[ ]`), `depends_on`, exact target files & symbols (no vague globs when known), optional single exemplar path, and 2–4 concrete acceptance criteria.
3. **`.ai/PLAN.md`** — execution plan consumed by `implement-spec-worker`:
   - Spec pointer: `.ai/BRIEF.md`
   - Integration branch name (`feat/<slug>`, `fix/<slug>`, or `chore/<slug>`)
   - Ticket DAG & initial unblocked frontier
   - Shared contracts, function/type signatures, seams, and invariants across tickets (never implementation bodies)
   - Narrow per-ticket `--verify` command pattern + full `verification.default_command`, and domain doc pointers (`GLOSSARY.md`, `docs/adr/`, coding standards)

### 3.3 Auto-start queue (pause only if configured or oversized)

- **Default (`workflow.auto_start_queue: true`, ≤ 8 tickets, no unresolved Phase 2 ambiguities)**: skip any extra confirmation prompt, create the integration branch from `base_branch`, and proceed immediately and silently into Phase 4:
  ```text
  git checkout -b <integration-branch> <base_branch>
  ```
- **Pause for confirmation only when** `workflow.auto_start_queue` is `false`, or the plan exceeds safe sizing (> 8 tickets / high uncertainty). When pausing, present a compact summary table (integration branch, `completion_mode`, ticket list with `depends_on` & exact target files, Worker CLI/model/profile/`reasoning_effort`, `max_concurrency`, `rate_limit.profile`, and verification command) and create the branch once confirmed.

---

## Phase 4: Execute, Review & Ship

Hand off directly to **`implement-spec-worker` starting at Phase 2** (skip its Phase 1 planning since `.ai/BRIEF.md`, `.ai/TASKS.md`, `.ai/PLAN.md`, and `<integration-branch>` are already prepared):

- **Automatic Queue Execution (Phase 2 of `implement-spec-worker`)**: write all `.ai/prompts/<id>.md` files and `.ai/queue.json` upfront, launch `<runner.invoke> queue --manifest .ai/queue.json --base <integration-branch>` once (sequential `max_concurrency: 1` by default; `worker.reasoning_effort.default` — usually `low` — escalating within `available_levels` only for complex tickets), and stay completely silent until the queue finishes or hits a blocking error (resuming with `--resume` silently after handling any recoverable failure via Phase 2.5).
- **Thorough Final Code & UI Review (Phase 3 of `implement-spec-worker`)**: when all tickets are merged, run a deep review (`Standards` + `Spec` + behavioral/edge-case/test audit, plus UI/layout and live rendered overflow/responsiveness checks whenever UI files change) on `git diff <base_branch>...HEAD`, write `.ai/REVIEW.md` (`[BLOCKER]` / `[IMPORTANT]` / `[NIT]`), pass `[BLOCKER]`, `[IMPORTANT]`, or real-risk findings to the local Worker via `review-fixes`, and re-verify the fixes (including visual re-check for UI findings).
- **Close & Single Final Notification (Phase 4 of `implement-spec-worker`)**: run `<runner.invoke> cleanup`, execute `workflow.completion_mode` (`push-pr` by default, or `push-only` / `local-only`), and send **one final summary** (with PR URL when `push-pr`) before stopping immediately without polling remote CI.

*(If `implement-spec-worker` is not installed in the current environment, follow the three bullets above using `.ai/worker.config.json` and the runner's `queue` / `run` / `merge` / `cleanup` JSON contracts, staying silent until final completion or blocking error, stopping immediately on `quota_exhausted`/`auth`, omitting `--session` on `timeout`, keeping prompts start-ready at ≤ 55–60 lines with map & contracts only, and never loading raw logs.)*
