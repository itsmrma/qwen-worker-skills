---
name: orchestrate-worker
disable-model-invocation: true
description: Turn a natural-language task (no pre-written spec) into a plan, sized ticket DAG, delegated Worker execution, final diff review, and PR.
---

# Orchestrate Worker

Prompt-to-PR workflow for the **Orchestrator + External Worker** architecture when you **do not** have a pre-written spec or ticket list.

You describe the outcome; the **Orchestrator** does lightweight discovery, settles only critical ambiguities, sizes the smallest sensible ticket DAG, gets a fast plan confirmation when warranted, and hands execution, final review, and PR creation off to [`implement-spec-worker`](../implement-spec-worker/SKILL.md) using the local `worker-runner`.

## Binding Rules

1. **Require local setup first**: read `.ai/worker.config.json` and confirm `runner.script` exists before planning. If missing, stop and tell the user to run `setup-spec-worker`.
2. **Stay lean as Orchestrator**: run sequentially by default (`workflow.max_concurrency: 1`), keep all application code editing and review-finding fixes delegated to the Worker via `worker-runner` (Orchestrator edits code only as an explicit fallback after retries are exhausted), rely on compact JSON outputs (no raw logs in context), and keep every Worker prompt start-ready and compact (≤ 55–60 lines: exact files, symbols, and short contracts — never implementation code).
3. **Size focused, balanced tickets**: avoid both micro-ticket sprawl and oversized tickets that overwhelm a local Worker — 1 ticket is valid and preferred for a small, single-concern change. Under `worker.profile == "local-small"` (or `ticket_sizing: "fine"`), cap each ticket to **1–3 coupled files** so it fits cleanly within a small local model's context and timeout budget.
4. **Anchor every Worker prompt to `.ai/BRIEF.md`**: because there is no external spec file, `.ai/BRIEF.md` is the single source of truth for goal, acceptance criteria, non-goals, and settled decisions.
5. **Mandatory two-axis code review & Worker-owned fixes**: once all tickets merge, always run `code-review` (`Standards` + `Spec`) on `git diff <base_branch>...HEAD` (when `workflow.mandatory_code_review` is `true`, the default) and pass `[BLOCKER]`, `[IMPORTANT]`, or real-risk findings to the local Worker for fixes.
6. **Respect `completion_mode`**: run worktree cleanup, then push and open a PR (`push-pr`, default), push only (`push-only`), or stay local (`local-only`) strictly as configured in `.ai/worker.config.json`.

---

## Phase 1: Preflight & Lightweight Discovery

1. **Load config**: read `.ai/worker.config.json` for `runner.invoke`, `base_branch`, `verification`, `worker` (`profile`, `cli`, `supports_resume`, `reasoning_effort`), `workflow` (`ticket_sizing`, `max_concurrency`, `tdd_mode`, `review_strategy`, `mandatory_code_review`, `fix_findings_via_worker`, `max_retries`, `completion_mode`), and `rate_limit` (if present; assume `standard` defaults otherwise). For older configs missing newer keys, default to `worker.profile: "standard"`, `worker.reasoning_effort: { supported: false, default: null, available_levels: [] }`, `ticket_sizing: "balanced"`, `max_concurrency: 1`, `mandatory_code_review: true`, and `fix_findings_via_worker: true`.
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

### 3.3 Quick plan confirmation gate

Present a compact summary table before dispatching any Worker:

- Integration branch & `completion_mode` (default `push-pr`)
- Ticket list (ID, summary, `depends_on`, exact target files) and `ticket_sizing` (default `balanced`, or `fine` under `local-small`)
- Worker CLI, model (`worker.model_override` or harness default), `worker.profile` (`standard` / `local-small`), `reasoning_effort` (`default` and `available_levels`, or `unsupported`), `max_concurrency` (default `1`), `mandatory_code_review` (default `true`), `fix_findings_via_worker` (default `true`), `rate_limit.profile` / pacing, and verification command

Wait for a quick confirmation **before** running Workers, **unless**:
- The user explicitly asked to proceed autonomously (e.g., *"go ahead"*, *"skip confirmation"*, *"vai diretto"*), **or**
- The plan is a single unambiguous ticket with low blast radius.

Once confirmed, create the integration branch from `base_branch`:

```text
git checkout -b <integration-branch> <base_branch>
```

---

## Phase 4: Execute, Review & Ship

Hand off directly to **`implement-spec-worker` starting at Phase 2** (skip its Phase 1 planning since `.ai/BRIEF.md`, `.ai/TASKS.md`, `.ai/PLAN.md`, and `<integration-branch>` are already prepared):

- **Execution (Phase 2 of `implement-spec-worker`)**: dispatch unblocked frontier tickets from `.ai/TASKS.md` via `<runner.invoke> run --ticket <id> --base <integration-branch> --prompt .ai/prompts/<id>.md [--effort <level>]` (with `.ai/BRIEF.md` as the spec pointer; sequential `max_concurrency: 1` by default for low Orchestrator token cost; keep `worker.reasoning_effort.default` — usually `low` — and escalate within `available_levels` only for complex tickets when supported), enforce the JSON micro-gate (`failure_kind`, `worker_exit_code`, `verify_exit_code`, scope), merge via `merge`, and apply Phase 2.5's `rate_limit` circuit breaker, `quota_exhausted`/`auth` fail-fast, `workflow.max_retries`, and Orchestrator fallback on failures.
- **Mandatory Final Code Review (Phase 3 of `implement-spec-worker`)**: when all tickets are merged, always run the full two-axis `code-review` (`Standards` + `Spec`) on `git diff <base_branch>...HEAD` (falling back to the equivalent direct two-axis review only if the `code-review` skill is unavailable), write `.ai/REVIEW.md` (`[BLOCKER]` / `[IMPORTANT]` / `[NIT]`), and pass `[BLOCKER]`, `[IMPORTANT]`, or real-risk findings to the local Worker via one `review-fixes` pass — the Orchestrator edits code only as an explicit fallback after retries are exhausted.
- **Close & PR (Phase 4 of `implement-spec-worker`)**: run `<runner.invoke> cleanup`, summarize the goal, tickets, fallbacks, review outcome, and verification status, then execute `workflow.completion_mode` (`push-pr` by default, or `push-only` / `local-only`). If `push-pr`, report the PR URL and stop immediately without polling remote CI.

*(If `implement-spec-worker` is not installed in the current environment, follow the three bullets above using `.ai/worker.config.json` and the runner's `run` / `merge` / `cleanup` JSON contracts, stopping immediately on `quota_exhausted`/`auth`, dropping concurrency to `1` and avoiding `--session` or code-retry churn on `rate_limit`, omitting `--session` on `timeout`, keeping prompts start-ready at ≤ 55–60 lines with map & contracts only, and never loading raw logs.)*
