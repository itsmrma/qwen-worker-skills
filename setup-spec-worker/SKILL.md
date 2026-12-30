---
name: setup-spec-worker
description: Guided one-time setup for the Orchestrator + External Worker architecture. Interviews the user, detects OS, project verification commands, real CLI flags via --help, and available models on the chosen Worker harness, generates tailored .ai/worker.config.json and .ai/scripts/worker-runner.<ext>, excludes .ai/ in .git/info/exclude, and runs an end-to-end smoke test. Use before running implement-spec-worker or when switching worker CLI, model, or verification commands.
---

# Setup Spec Worker

Idempotent per-project setup for delegating implementation work from an **Orchestrator** agent to an external **Worker** coding-agent CLI.

Run all four steps in order. Never skip dynamic `--help` inspection, never hardcode flags that the installed CLI does not support, and never print secret values.

---

## Step 1: Silent Initial Discovery

Gather workspace facts silently before asking the user any questions so you can present concrete, verified defaults.

Inspect:

1. **OS & shell**: detect Linux, macOS, Windows, or WSL and the active shell (`bash`/`zsh` vs PowerShell).
2. **Installed Worker CLIs**: check `PATH` for common presets: `qwen`, `opencode`, `pi`, `claude`, `codex`, `aider`. Record which are installed and which are missing.
3. **Supporting binaries**: check `git`, `gh`, `glab`, `node`, and `python3` / `python`.
4. **Project stack & verification commands**: inspect root manifests to propose real `build`, `test`, `typecheck`, and `lint` commands:
   - `package.json` (read `scripts` and detect lockfile: `pnpm`, `yarn`, `bun`, or `npm`)
   - `Cargo.toml` (`cargo test`, `cargo clippy`, `cargo check`)
   - `pyproject.toml` / `pytest.ini` (`pytest`, `ruff`, `mypy` / `pyright`)
   - `go.mod` (`go test ./...`, `go vet ./...`)
   - `Makefile` / `CMakeLists.txt` / `justfile` / `pom.xml` / `build.gradle`
5. **Git & repo conventions**:
   - Default branch (`git symbolic-ref refs/remotes/origin/HEAD` or local `main`/`master`).
   - Git remotes (`git remote -v`).
   - Recent `Co-authored-by:` trailers (`git log -n 30 --format="%(trailers:key=Co-authored-by)"`) to detect any existing repo convention for Worker commit attribution.
   - Existing `.ai/worker.config.json` (if re-running, load current values as defaults).
6. **Compatible local skills & trackers**:
   - Check for `docs/agents/issue-tracker.md` (and `AGENTS.md` / `CLAUDE.md` `## Agent skills` section), `.scratch/`, `TASKS.md`, `GLOSSARY.md`, `docs/adr/`.
   - Check whether `implement-spec`, `tdd`, and `code-review` skills are available in the current environment.

---

## Step 2: Interactive Setup Interview (Frontier Rounds)

Present a compact summary of Step 1 findings (OS, detected Worker CLIs, detected verification commands, detected tracker/skills), then interview the user using a **design tree worked in rounds** (inspired by `grill-me`).

### Core Interview Rules

- **Facts are your job, never the user's**: never ask anything you could detect from the filesystem, git, `PATH`, or existing `.ai/worker.config.json`. Put only *decisions* to the user.
- **Work in frontier rounds**: the *frontier* is the set of decisions whose prerequisites are already settled. Ask only the current frontier in each round; wait for the answers, reshape the tree, and ask the next round. Never dump downstream questions in the same round as a choice they depend on.
- **Use the harness's built-in question tool when available**: if the environment provides an interactive structured question tool (e.g., `ask_question`, `AskUserQuestion`, or equivalent), **always use it** to present the current round's frontier. Put the recommended option first, prefixed with `(Recommended)`. Only add a manual `Other` option if the tool does not already provide a free-text input.
- **Plain-text fallback (no built-in question tool)**: format the round exactly like this, wording each question so `"yes"` accepts the recommended answer:

  ```markdown
  ❓ **Q1** - **<question title>**: <question body with concrete choices>

  ➡️ <your recommended answer>

  ---

  ❓ **Q2** - **<question title>**: <question body with concrete choices>

  ➡️ <your recommended answer>
  ```

- **Respect shorthand**: if the user says *"use all defaults"*, *"yes to all"*, or *"use defaults except X"*, settle the remaining frontier branches immediately without asking extra rounds.

### Design Tree & Frontier Rounds

First, present the **Default Workflow** that the skills use out of the box:

1. **Entry point**: use `orchestrate-worker` (no spec) or `implement-spec-worker` (with spec/tickets).
2. **Balanced ticket sizing**: split work into focused, balanced slices — avoid micro-ticket sprawl and avoid oversized tickets that overwhelm the local Worker (`workflow.ticket_sizing: "balanced"`).
3. **Autonomous silent queue**: queue all tickets automatically (`worker-runner queue`, `workflow.max_concurrency: 1`, `workflow.auto_start_queue: true`, `workflow.notify_policy: "final-or-error"`) — the Orchestrator launches the queue in one command and notifies you only at final completion or on a blocking error (zero per-ticket status updates or "still running" check-ins) to minimize Orchestrator token usage.
4. **Thorough mandatory code review**: after all tickets merge, run a deep review (`Standards` + `Spec` + behavioral/edge-case scrutiny, plus UI/layout and live rendered overflow/responsiveness checks whenever UI files change) on `git diff <base_branch>...HEAD` (`workflow.mandatory_code_review: true`).
5. **Worker-owned finding fixes**: delegate `[BLOCKER]`, `[IMPORTANT]`, and real-risk findings to the local Worker and re-verify the fixes (including visual re-check for UI findings); the Orchestrator edits code only as an explicit fallback after retries are exhausted (`workflow.fix_findings_via_worker: true`).
6. **Closure**: worktree cleanup + `push-pr` (respecting `workflow.completion_mode`).

Adjust branches dynamically if Step 1 already narrowed an option (or if re-running setup with an existing `.ai/worker.config.json`).

#### Round 1 — Core Choices & Default Workflow (independent roots)

0. **Default workflow** *(the 6-step summary above)*:
   - Keep this default workflow as-is *(Recommended — balanced sizing, autonomous silent queue with `max_concurrency: 1` and `final-or-error` notifications, thorough `Standards`+`Spec`+UI review, Worker-owned fixes, cleanup + `push-pr`)*
   - Customize workflow defaults *(specify which items to change — e.g., concurrency, ticket sizing, auto-start/notifications, review mode, fix ownership, or completion mode — and confirm in Rounds 2–3)*
1. **Worker coding-agent CLI** *(annotate each with `[installed]` or `[not found]`)*:
   - `qwen` — Qwen Code
   - `opencode` — OpenCode
   - `pi` — Pi Coding Agent
   - `claude` — Claude Code
   - `codex` — Codex CLI
   - `aider` — Aider
   - Custom CLI *(free-text)*
2. **Ticket source**:
   - Detected tracker from `docs/agents/issue-tracker.md` / GitHub Issues via `gh` *(Recommended when present)*
   - Local Markdown (`TASKS.md`, `.scratch/<feature>/issues/`, or decomposed from a spec)
   - Custom
3. **Local runner script format** (generated in `.ai/scripts/`):
   - Auto for current OS (`.sh` on Linux/macOS/WSL, `.ps1` on Windows) *(Recommended)*
   - Cross-platform Node.js `.mjs` (zero-dependency)
   - Cross-platform Python `.py` (zero-dependency)

#### Between Round 1 and Round 2 — Silent Model Discovery on the Chosen Harness

As soon as Round 1 settles the **Worker coding-agent CLI**, silently poll the models available/configured on that harness **before** asking Round 2 so Question 4 presents real selectable models instead of a blank prompt.

Inspect in order (never print API keys, tokens, auth headers, or secret values):

1. **CLI model-listing command** *(verify via `<cli> --help` first)*:
   - `opencode`: `opencode models`
   - `pi`: `pi --list-models`
   - `aider`: `aider --list-models ""`
   - Other/custom CLIs: run any `models` / `--list-models` subcommand or flag confirmed by `<cli> --help`.
2. **Harness config files (extract model IDs, provider labels, and current default only — strip all credentials)**:
   - `qwen`: `~/.qwen/settings.json` and project `.qwen/settings.json` (`modelProviders`, active `model.name`, provider/auth label only).
   - `opencode`: `~/.config/opencode/opencode.json` and project `opencode.json` (configured providers/models and default `model`).
   - `pi`: `~/.pi/agent/settings.json` and `~/.pi/agent/models.json` (`defaultProvider`, `defaultModel`, configured models).
   - `codex`: `~/.codex/config.toml` (`model`, `model_provider`, `[profiles.*]`).
   - `claude`: `~/.claude/settings.json` (configured `model` plus standard aliases if no list is exposed).
   - `aider`: `~/.aider.conf.yml` and `.aider.conf.yml` (`model`).
3. **Local server supplement (optional)**: if the harness config references a local Ollama endpoint (or `ollama` is installed locally alongside a local provider), also check `ollama list` to surface locally pulled model tags.

Normalize the discovered entries into a clean list (marking the harness's current default model when detected). If more than ~8 models are returned, prioritize the active default, explicitly configured/custom models, and local models first, and summarize or group the rest.

#### Round 2 — Worker & Delivery Details *(depends on Round 1 + harness model discovery; skip workflow items already accepted via the default workflow unless customizing)*

4. **Worker model & provider** *(populated from the models discovered on the chosen CLI)*:
   - Pin detected harness default explicitly: `<detected-default-model>` *(Recommended when a default is detected — passes the model flag explicitly so later changes to the harness's global default never silently swap this project's Worker)*
   - `<discovered-model-1>` *(each discovered/configured model on the harness listed as a concrete choice, annotated with provider/local tag when known)*
   - `<discovered-model-2>` *(…up to the top relevant models; if many exist, show configured/local ones and allow free-text)*
   - Follow the CLI's global default dynamically *(do not pin a model flag — `model_override: null`)*
   - Custom provider / model / base URL / API key env var name *(free-text)*
5. **Worker capability profile (`worker.profile`)** *(tunes discovery, prompt density, ticket size, and timeout retries; default recommendation adapts to the selected model)*:
   - `standard` — Cloud or large coding models (`ticket_sizing: "balanced"`, shell-first recon with optional `--readonly` Worker mapping on huge repos, start-ready prompts) *(Recommended for large/cloud models)*
   - `local-small` — Small or local models such as Mistral Nano, Qwen 7B–32B, or Ollama/LM Studio/vLLM endpoints (`ticket_sizing: "fine"` targeting 1–3 files per ticket, strictly shell-first recon with Worker `map-codebase` disabled, self-contained start-ready prompts with direct-edit guardrails, narrow per-ticket `--verify`, fresh session on `timeout`; pairs with `max_concurrency: 1`) *(Recommended when the selected model is small/local, e.g., `nano`/`mini`/`small`/≤32B/Ollama/LM Studio/localhost)*
6. **Worker concurrency (`max_concurrency`)** *(default `1` from the default workflow)*:
   - `1` — Sequential *(Recommended for local GPUs, `local-small` models, token-saving orchestration, or strict/free-tier APIs such as NVIDIA NIM, Groq, or OpenRouter free)*
   - `2` — Parallel across independent frontier tickets
   - `3` — Higher parallelism
7. **API rate-limit profile** *(protects against HTTP 429 / exponential-backoff storms)*:
   - `standard` — Generous/paid APIs or local GPUs (`min_dispatch_interval_sec: 0`, `base_backoff_sec: 30`, `max_backoff_sec: 120`, `max_cooldown_wait_sec: 180`, `max_retries: 2`) *(Recommended for local or paid endpoints)*
   - `strict` — Low-RPM / free-tier APIs like NVIDIA NIM, Groq, or OpenRouter free (`min_dispatch_interval_sec: 15`, `base_backoff_sec: 60`, `max_backoff_sec: 300`, `max_cooldown_wait_sec: 300`, `max_retries: 2`; pairs with `max_concurrency: 1`)
   - `custom` — Override pacing, backoff, and cooldown cap values
8. **Completion / Pull Request mode** *(default `push-pr` from the default workflow when `gh` + GitHub remote are available)*:
   - `push-pr` — Push integration branch + open PR with `gh` *(Recommended when `gh` and GitHub remote are available)*
   - `push-only` — Push integration branch only
   - `local-only` — Keep work locally on the integration branch
8b. **Worker commit co-author trailer (`worker.co_author`)** *(default from detected repo history, else matched to CLI if desired)*:
   - Use detected trailer from git history (e.g., `Qwen-Coder <qwen-coder@alibabacloud.com>`) *(Recommended when present in repo history)*
   - Custom `Name <email>` *(free-text)*
   - None (`null`)

#### Round 3 — Verification & Quality Gates *(depends on project stack & Worker)*

9. **Verification commands**: confirm, edit, or skip the detected chain (`test`, `lint`, `typecheck`, `build`).
10. **TDD enforcement on Worker**:
    - Only if the `tdd` skill is present *(Recommended)*
    - Always enforce red → green vertical slices
    - Never
11. **Review strategy** *(mandatory thorough final review — `Standards` + `Spec` + deep behavioral/test audit + UI/layout & rendered visual checks whenever UI files change — and Worker-owned fixes are enabled by default)*:
    - Mechanical micro-gate per ticket (automatic inside `worker-runner queue`) + mandatory thorough final code review (`final-only`) *(Recommended — lowest Orchestrator token usage)*
    - Light diff review after each ticket + mandatory thorough final code review (`per-ticket-light`)
12. **Max Worker retries before Orchestrator fallback**:
    - `2` *(Recommended)*
    - `1`
    - `3`
13. **Default Worker timeout** *(stored as seconds in `workflow.default_timeout_sec`)*:
    - `15 min` (`900` s) *(Recommended)*
    - `30 min` (`1800` s)
    - `1 hour` (`60 min` / `3600` s)
    - Custom value in minutes *(free-text, convert to seconds)*

When the frontier is empty, print a compact summary of all settled decisions and confirm before proceeding to Step 3 (unless the user already confirmed defaults or asked to proceed straight away).

---

## Step 3: Dynamic Worker Inspection & Credential Check

### 3.1 Verify required binaries

Confirm the chosen `<worker-cli>`, `git`, the chosen script runtime (`node` for `.mjs`, `python3`/`python` for `.py`), and `gh` (if `push-pr` or GitHub Issues was selected) are executable. If a required binary is missing, stop and give the exact install command or prerequisite.

### 3.2 Inspect real CLI flags dynamically

Run `<worker-cli> --help` (and its headless subcommand `--help` when applicable, such as `opencode run --help` or `codex exec --help`). Extract the **actual flags supported by the installed version** for these nine capabilities:

1. **Headless / non-interactive prompt delivery**: positional argument, `-p`/`--prompt`/`--print`, subcommand (`run`/`exec`), stdin, or message file flag.
2. **Non-interactive permissions / auto-approve**: e.g., `--approval-mode yolo`, `--auto`, `--permission-mode bypassPermissions`, `--full-auto`, `--yes-always`.
3. **Read-only / safe inspection mode** (used by `--readonly` and smoke test): e.g., `--approval-mode plan`, `--tools read,grep,find,ls` / `--no-tools`, `--permission-mode plan`, or sandbox read-only flag.
4. **Structured output**: `json` or `stream-json` flag (if available) to make `session_id` extraction and error classification deterministic.
5. **Model / provider override**: flag syntax (e.g., `-m`, `--model`, `--provider`, `--openai-base-url`).
6. **Session resume**: resume/session ID flag (e.g., `-r`, `--resume`, `-s`, `--session`, `--session-id`) — or record `supported: false` if absent.
7. **Retry / backoff control**: any flag (or documented env var) that caps or disables the CLI's internal HTTP retries so internal retries never multiply with runner/Orchestrator retries. Record in `worker.flags.extra` **only** when confirmed by live `--help` output.
8. **Tool / subagent / turn scoping (especially for `local-small`)**: any real flag that limits tool sprawl, disables exploration subagents, or caps runaway turns while keeping file editing and shell verification enabled (e.g., `--tools read,edit,write,bash` on `pi`, or a turn-cap / direct-agent flag if exposed). Record in `worker.flags.extra` **only** when confirmed by live `--help` output.
9. **Reasoning / thinking effort**: any real flag or config override that controls reasoning/thinking effort (e.g., `--effort`, `--thinking`, `--reasoning-effort`, `--variant`, or `-c model_reasoning_effort=<level>`), **and** the exact levels supported by the installed CLI and selected model (from `--help`, model-listing output, or harness config — e.g., `low`, `medium`, `high`, `xhigh`, `max`). If the CLI or selected model does not expose configurable effort levels, record `worker.flags.effort_flag: null` and `worker.reasoning_effort.supported: false`.

Use the preset reference below **only as starting hints** — live `--help` output is always the source of truth:

| Preset CLI | Typical headless form | Typical auto-approve | Typical read-only / safe | Typical JSON output | Typical model flag | Typical session resume |
| --- | --- | --- | --- | --- | --- | --- |
| `qwen` | `qwen "<prompt>"` (or stdin) | `--approval-mode yolo` | `--approval-mode plan` | `-o json` / `-o stream-json` | `-m <model>` | `-r <id>` / `--session-id <id>` |
| `opencode` | `opencode run "<prompt>"` | `--auto` | prompt constraint / `--agent` | `--format json` | `-m <provider/model>` | `-s <id>` (`--archived` for CI) |
| `pi` | `pi -p "<prompt>"` | default in `-p` | `--tools read,grep,find,ls` or `--no-tools` | `--mode json` | `--model <provider/id>` (`--provider`) | `--session <id>` / `--session-id <id>` (`--no-session` ephemeral) |
| `claude` | `claude -p "<prompt>"` | `--permission-mode bypassPermissions` | `--permission-mode plan` | `--output-format json` | `--model <model>` | `--resume <id>` (`--no-session-persistence`) |
| `codex` | `codex exec "<prompt>"` | `--full-auto` (verify via `--help`) | `--sandbox read-only` (verify via `--help`) | `--json` (verify via `--help`) | `-m <model>` | `codex exec resume` (verify via `--help`) |
| `aider` | `aider --message-file <file>` | `--yes-always` | `--dry-run` / `--chat-mode ask` | plain text | `--model <model>` | N/A (`supported: false`) |

*(Reasoning effort hints to verify via `--help`: `claude` `--effort`, `pi` `--thinking`, `opencode` `--variant`, `codex` `-c model_reasoning_effort=<level>`; `qwen` / `aider` / custom: check live `--help`.)*

If the user chose a custom CLI or flags are ambiguous, show the proposed command template and confirm it with the user before writing files.

### 3.3 Check credentials (never expose secrets)

Check whether the Worker's config directory or expected API key environment variable is present and non-empty (check existence/length only — **never print token or key values**). If missing, show the exact environment variable export or login command needed and pause until confirmed.

### 3.4 Exclude `.ai/` locally

Ensure `.ai/` is listed in `.git/info/exclude` (create the file if missing; append `.ai/` only if not already present). Never modify the tracked `.gitignore`.

---

## Step 4: Generate Local Files & Run Smoke Test

All files created in this step stay strictly local to this repository inside the git-excluded `.ai/` directory (never modify global system services, system configs, or the tracked `.gitignore`). Create directories `.ai/scripts/`, `.ai/logs/`, `.ai/prompts/`, and `.ai/worktrees/` as needed.

### 4.1 Write `.ai/worker.config.json`

Write a clean JSON configuration capturing all choices and dynamically verified CLI flags:

```json
{
  "schema_version": 1,
  "os": "<linux|macos|windows|wsl>",
  "base_branch": "<main|master|...>",
  "runner": {
    "format": "<sh|ps1|mjs|py>",
    "script": ".ai/scripts/worker-runner.<ext>",
    "invoke": "<e.g. bash .ai/scripts/worker-runner.sh | pwsh/powershell -File ... | node ... | python3 ...>"
  },
  "worker": {
    "cli": "<binary>",
    "version": "<detected version>",
    "profile": "<standard|local-small>",
    "headless_subcommand": [],
    "flags": {
      "prompt_mode": "<positional|flag|stdin|file>",
      "prompt_flag": "<e.g. -p or null>",
      "auto_approve": [],
      "readonly": [],
      "output_json": [],
      "model": [],
      "resume_flag": "<e.g. --resume or null>",
      "effort_flag": "<e.g. --effort, --thinking, or null>",
      "extra": []
    },
    "model_override": "<model id or null>",
    "provider_override": "<provider or null>",
    "reasoning_effort": {
      "supported": false,
      "default": "<low|lowest-supported|null>",
      "available_levels": []
    },
    "co_author": "<Name <email> or null>",
    "env_vars_required": [],
    "supports_resume": true
  },
  "ticket_source": {
    "mode": "<tracker-doc|github-issues|gitlab-issues|local-markdown|custom>",
    "tracker_doc": "<docs/agents/issue-tracker.md or null>",
    "local_path": "<TASKS.md or .scratch/ or null>",
    "notes": ""
  },
  "verification": {
    "commands": {
      "test": "<cmd or null>",
      "lint": "<cmd or null>",
      "typecheck": "<cmd or null>",
      "build": "<cmd or null>"
    },
    "default_command": "<combined verify command or empty string>"
  },
  "workflow": {
    "ticket_sizing": "<balanced|fine|coarse>",
    "max_concurrency": 1,
    "auto_start_queue": true,
    "notify_policy": "<final-or-error|verbose>",
    "tdd_mode": "<if-skill-present|always|never>",
    "review_strategy": "<final-only|per-ticket-light>",
    "mandatory_code_review": true,
    "fix_findings_via_worker": true,
    "max_retries": 2,
    "default_timeout_sec": 900,
    "completion_mode": "<push-pr|push-only|local-only>"
  },
  "rate_limit": {
    "profile": "<standard|strict|custom>",
    "min_dispatch_interval_sec": 0,
    "base_backoff_sec": 30,
    "max_backoff_sec": 120,
    "max_cooldown_wait_sec": 180,
    "max_retries": 2,
    "jitter_ratio": 0.2,
    "state_file": ".ai/rate-limit.json"
  }
}
```

When a concrete model was selected in Round 2 (including pinning the harness's detected default), store it in `worker.model_override` (and `worker.provider_override` when required by the CLI) and populate `worker.flags.model` with the verified CLI model flag(s) so `worker-runner` always passes it explicitly and stays unaffected if the harness's global default changes later. Leave `worker.model_override: null` and `worker.flags.model: []` only when the user explicitly chose to follow the harness's global default dynamically.

For `worker.reasoning_effort`, set `supported: true` and populate `available_levels` only with levels actually confirmed for the installed CLI and selected model. Set `default` to `"low"` whenever `"low"` is in `available_levels` (especially for local models / `worker.profile: "local-small"`), or the lowest supported level otherwise, so routine tickets stay fast and economical while the Orchestrator can escalate per ticket.

When re-running setup and changing `worker.cli`, `model_override`, or `provider_override`, remove `.ai/rate-limit.json` before the smoke test so the new endpoint starts with a clean cooldown state.

### 4.2 Generate `.ai/scripts/worker-runner.<sh|ps1|mjs|py>`

Generate a self-contained, zero-dependency runner script tailored to the chosen format and verified Worker CLI flags (`chmod +x` on Unix). Pass prompt content safely from the `--prompt <file>` path (prefer stdin or direct file reading over raw shell string interpolation so multi-line prompts, quotes, and Windows command-line length limits never break).

The runner **must** implement exactly four standard subcommands with a uniform JSON stdout contract:

#### 1. `run`

Arguments:
- `--ticket <id>` *(required)* — sanitized slug used for branch (`worker/<id>`), worktree (`.ai/worktrees/<id>`), and log filenames.
- `--base <branch>` *(required unless `--readonly`)* — base branch to branch/reset the worktree from.
- `--prompt <file>` *(required)* — path to the prompt Markdown file.
- `--verify "<cmd>"` *(optional)* — overrides `verification.default_command` from `.ai/worker.config.json`. Pass `""` or `"none"` to skip verification.
- `--session <id>` *(optional)* — passes the Worker's verified resume flag when `supports_resume` is true.
- `--effort <level>` *(optional)* — passes `worker.flags.effort_flag` with `<level>` when `worker.reasoning_effort.supported` is true and `<level>` is in `available_levels`; defaults to `worker.reasoning_effort.default` when omitted (ignored cleanly if unsupported).
- `--timeout <sec>` *(optional)* — wall-clock timeout (defaults to `workflow.default_timeout_sec`).
- `--readonly` *(optional flag)* — runs directly in the repository root without creating a worktree or branch, uses `worker.flags.readonly` (instead of `auto_approve`), and skips verification.

Behavior:
1. **Pre-launch rate-limit & spacing gate**: read `rate_limit` from `.ai/worker.config.json` (fall back to `standard` defaults if missing) and read `rate_limit.state_file` (default `.ai/rate-limit.json`, storing integer Unix epoch seconds for `last_launch_at_epoch` and `cooldown_until_epoch` so shell math stays portable across Linux/macOS/Windows, plus `consecutive_429s`, `last_failure_kind`, and `last_retry_after_sec`; treat missing/corrupt state as clean).
   - Compute `remaining_cooldown = max(0, cooldown_until_epoch - now)` and `remaining_spacing = max(0, last_launch_at_epoch + min_dispatch_interval_sec - now)`; let `wait_sec = max(remaining_cooldown, remaining_spacing)`.
   - If `wait_sec > max_cooldown_wait_sec`: skip launching the Worker and **do not** increment `consecutive_429s`. Emit the compact JSON report immediately with `worker_exit_code: -1`, `verify_exit_code: 0`, `failure_kind: "rate_limit"`, `skipped_during_cooldown: true`, `retry_after_sec: wait_sec`, `consecutive_429s`, and `cooldown_until` (ISO-8601 UTC or `null`).
   - Otherwise, if `wait_sec > 0`: sleep `wait_sec` **before** starting the Worker `--timeout` clock. Re-check `.ai/rate-limit.json` after waking so a sibling worker's newly recorded 429 or launch pushes the wait forward (cap total waited seconds at `max_cooldown_wait_sec`, returning `skipped_during_cooldown: true` if exceeded).
   - Just before launching the Worker, atomically record `last_launch_at_epoch = now` (post-sleep; write temp file + replace, guarded by a simple lockfile with stale-lock expiry when `max_concurrency > 1`).
2. Unless `--readonly`, create or reuse git worktree `.ai/worktrees/<id>` on branch `worker/<id>` starting at `<base>` (if the worktree already exists on a retry, keep its current uncommitted/committed progress instead of wiping it; when creating fresh, use `git worktree add -b worker/<id> .ai/worktrees/<id> <base>` and refuse to force-reset an existing unmerged `worker/<id>` branch).
3. Execute the Worker CLI inside the worktree (or repo root for `--readonly`) using the verified flags from `.ai/worker.config.json`, enforcing `--timeout`, capturing **only this attempt's** stdout and stderr into a temporary per-attempt log (e.g., `.ai/logs/<id>.attempt.log`), appending it to `.ai/logs/<id>.log` with a clear attempt separator, and deleting the temp file after classification.
4. If `supports_resume` is true, extract `session_id` from the current attempt's JSON/stream-json log (or `null` if unavailable).
5. Compute `changed_files` (array of modified + untracked repo-relative paths in the worktree compared to `<base>`, plus any committed changes on `worker/<id>`) and `diff_stat` (single-line `git diff --shortstat`). If `--readonly`, return `[]` and `""`.
6. **Classify `failure_kind` on the current-attempt slice only** (never scan `.ai/logs/<id>-verify.log`, and never scan previous attempts). Prefer structured JSON error fields/status lines when available. Match in strict order:
   - `quota_exhausted` (fail fast, no retry): `insufficient_quota`, `quota exhausted`, `billing_not_active`, `billing hard limit`, `credit balance is too low`, `out of credits`, `free tier limit`, `daily limit reached`, `monthly limit exceeded`, `account suspended`.
   - `auth` (fail fast, no retry): `invalid_api_key`, `invalid api key`, `authentication failed`, `unauthorized`, HTTP `401`/`403` error lines.
   - `rate_limit`: HTTP `429` in API/HTTP/error context (`HTTP/\d\.\d 429`, `status[:= ]*429`, `"code":\s*429`, `error.*429`), `too many requests`, `rate_limit_exceeded`, `rate limit exceeded`, `rate limited`, `ratelimiterror`, `rpm limit`, `tpm limit`, `tokens per min`, `requests per min`, `overloaded_error`, `service overloaded`, HTTP `529`, `resource_exhausted` (when not accompanied by billing/quota terms). On a **wall-clock timeout**, also classify as `rate_limit` if the attempt slice contains those markers or repeated SDK retry/backoff messages (`retrying request`, `backoff`, `retry-after`).
   - `timeout`: wall-clock timeout without rate-limit markers.
   - `worker_error`: any other non-zero `worker_exit_code`.
   - Guard against false positives: when `worker_exit_code == 0`, set `failure_kind = "none"` if `--readonly` returned non-error content or if `changed_files` is non-empty (only scan `worker_exit_code == 0` when output is empty/error-only and matches `quota_exhausted`, `auth`, or `rate_limit`).
7. **Update `.ai/rate-limit.json` atomically** (using the same lock helper):
   - When `failure_kind == "rate_limit"`: increment `consecutive_429s`, parse `retry_after_sec` from the current-attempt slice if present (e.g., `Retry-After: <sec>` or `retry (again )?in <m>m<s>s`, ceil to integer, else `null`), compute `computed = min(max_backoff_sec, base_backoff_sec * 2^(consecutive_429s - 1))`, set `base_delay = max(retry_after_sec || 0, computed)`, and apply **positive-only jitter** `delay = ceil(base_delay * (1 + rand(0, jitter_ratio)))` so the runner never retries earlier than `Retry-After`. Set `cooldown_until_epoch = now + delay`.
   - When `failure_kind == "none"` (the API call succeeded, even if verification fails next): reset `consecutive_429s = 0`, `cooldown_until_epoch = null`, `last_retry_after_sec = null`.
   - When `failure_kind` is `quota_exhausted`, `auth`, `timeout`, or `worker_error`: update `last_failure_kind` without clearing an active `cooldown_until_epoch` set by a sibling worker.
8. Unless `--readonly`, verification command is empty, or `failure_kind` is `rate_limit`, `quota_exhausted`, `auth`, or `timeout`: run the verification command inside the worktree, redirecting stdout and stderr to `.ai/logs/<id>-verify.log`, and capture `verify_exit_code`. If `worker_exit_code == 0` and `verify_exit_code != 0`, set `failure_kind = "verify_error"`.
9. Print **strictly one compact JSON object** (≤ 20 lines) to stdout and nothing else:

```json
{
  "ticket": "<id>",
  "worker_exit_code": 0,
  "verify_exit_code": 0,
  "failure_kind": "none",
  "retry_after_sec": null,
  "consecutive_429s": 0,
  "cooldown_until": null,
  "skipped_during_cooldown": false,
  "effort": "<level-or-null>",
  "session_id": "<id-or-null>",
  "worktree": ".ai/worktrees/<id>",
  "branch": "worker/<id>",
  "changed_files": ["src/example.ts"],
  "diff_stat": "1 file changed, 12 insertions(+), 2 deletions(-)",
  "verify_tail": "",
  "log_file": ".ai/logs/<id>.log"
}
```

- Set `verify_tail` to the **last 25 lines** of `.ai/logs/<id>-verify.log` **only when `verify_exit_code != 0`**; otherwise set `verify_tail` to `""`.
- When `--readonly` is set, set `verify_exit_code` to `0`, `worktree` to `"."`, and `branch` to `""`.
- Ensure the runner exits with `0` whenever it successfully emits the JSON report (so the Orchestrator parses `failure_kind`, `worker_exit_code`, and `verify_exit_code` cleanly), and exits non-zero only on runner invocation/argument/infrastructure errors (still emitting JSON with an `error` field if possible).

#### 2. `queue`

Runs an entire dependency-ordered ticket DAG unattended in a single command (zero Orchestrator turns between tickets), automatically verifying, scope-checking, and merging each passing ticket before starting the next.

Arguments:
- `--manifest <file>` *(required)* — path to the queue manifest (e.g., `.ai/queue.json`):
  ```json
  {
    "base": "<integration-branch>",
    "max_concurrency": 1,
    "tickets": [
      {
        "id": "<slug>",
        "prompt": ".ai/prompts/<slug>.md",
        "depends_on": [],
        "verify": "<cmd or null for default>",
        "effort": "<level or null for default>",
        "timeout": 900,
        "allowed_paths": ["src/example/", "tests/example.test.ts"]
      }
    ]
  }
  ```
- `--base <branch>` *(optional)* — overrides `base` in the manifest.
- `--max-concurrency <N>` *(optional)* — overrides `max_concurrency` in the manifest / `workflow.max_concurrency`.
- `--resume` *(optional flag)* — loads `.ai/queue-state.json`, skips tickets already recorded as `merged`, and continues from the remaining unblocked tickets.

Behavior:
1. Validate the manifest upfront (every prompt file exists, every `depends_on` target exists, and the graph is acyclic). On validation error, emit compact JSON `{"status":"failed","error":"..."}` and exit non-zero before launching any Worker.
2. Initialize (or load with `--resume`) `.ai/queue-state.json` tracking per-ticket status (`pending`, `running`, `merged`, `failed`), commit SHA, `failure_kind`, and `log_file`.
3. Loop until no `pending` tickets remain:
   - Select unblocked `pending` tickets (all `depends_on` are `merged`) up to effective concurrency (drop concurrency to `1` after any `rate_limit` until a clean call closes the circuit).
   - Execute each ticket through the `run` pipeline (rate-limit/spacing gate, isolated worktree, Worker execution, failure classification, verification).
   - **Transient `rate_limit`**: if `skipped_during_cooldown` is `false`, `consecutive_429s < rate_limit.max_retries`, and remaining cooldown ≤ `rate_limit.max_cooldown_wait_sec`, drop concurrency to `1`, increment `rate_limit_events`, and retry the same ticket automatically inside `queue` (sleeping out cooldown via the pre-launch gate). Otherwise stop the queue and report the failure.
   - **Hard stops (`quota_exhausted`, `auth`)** or **code/verify/timeout failures (`verify_error`, `worker_error`, `timeout`)**: mark the ticket `failed`, keep its worktree intact for Orchestrator inspection/retry, stop dispatching new tickets, save `.ai/queue-state.json`, and emit the summary JSON.
   - **Passing ticket (`worker_exit_code == 0`, `verify_exit_code == 0`, `failure_kind == "none"`)**:
     - If `allowed_paths` is non-empty, verify every path in `changed_files` matches an exact file or directory prefix in `allowed_paths`; if any path is out of scope, mark the ticket `failed` with `failure_kind: "scope_violation"` and `out_of_scope_files`, keep the worktree intact (do not merge), save `.ai/queue-state.json`, and stop the queue.
     - Otherwise run the `merge` pipeline onto `<base>`. If `merge` succeeds, mark the ticket `merged` with its commit SHA in `.ai/queue-state.json` and immediately advance to the next unblocked ticket. If `merge` returns `conflict`, mark the ticket `failed` with `failure_kind: "merge_conflict"` and `conflicts`, keep the worktree intact, save `.ai/queue-state.json`, and stop the queue.
4. Print **strictly one compact JSON object** (≤ 30 lines) to stdout at completion and nothing else (never print per-ticket progress lines to stdout):

```json
{
  "status": "ok",
  "base": "<integration-branch>",
  "total": 4,
  "merged": ["t1", "t2", "t3", "t4"],
  "pending": [],
  "failed": null,
  "rate_limit_events": 0,
  "state_file": ".ai/queue-state.json"
}
```

When `status == "failed"`, populate `failed` with the compact failure report (`ticket`, `failure_kind`, `worker_exit_code`, `verify_exit_code`, `session_id`, `worktree`, `changed_files`, `out_of_scope_files`, `conflicts`, `retry_after_sec`, `consecutive_429s`, `cooldown_until`, `verify_tail`, `log_file`). Exit `0` whenever the JSON summary is emitted cleanly.

#### 3. `merge`

Arguments: `--ticket <id>`, `--base <branch>`.

Behavior:
1. Inside `.ai/worktrees/<id>`, if there are uncommitted changes left by the Worker, stage and commit them on `worker/<id>` with message `feat(<id>): implement ticket <id>` (or skip if already committed). If `worker.co_author` is non-null in `.ai/worker.config.json`, include the trailer as a second `-m` argument: `-m "Co-authored-by: <worker.co_author>"`.
2. Rebase `worker/<id>` onto `<base>` (or fast-forward / clean merge into `<base>`).
3. If rebase/merge succeeds cleanly: advance `<base>` to the resulting commit, remove the worktree `.ai/worktrees/<id>`, delete the temporary branch `worker/<id>`, update `.ai/queue-state.json` to mark `<id>` as `merged` with its commit SHA if that file tracks `<id>` (so `queue --resume` advances cleanly), and print compact JSON:
   `{"ticket":"<id>","status":"ok","base":"<branch>","commit":"<sha>","conflicts":[]}`
4. If conflicts occur: abort the in-progress rebase/merge so the repo stays clean, keep the worktree intact for conflict resolution, and print compact JSON:
   `{"ticket":"<id>","status":"conflict","base":"<branch>","commit":null,"conflicts":["path/a","path/b"]}`

#### 4. `cleanup`

Behavior:
1. For each worktree under `.ai/worktrees/`, check for uncommitted or untracked changes (`git -C <wt> status --porcelain`) and check whether its `worker/<id>` branch has unmerged commits relative to `<base>`.
   - **Never force-remove (`--force`) and never discard uncommitted progress.** Skip any dirty worktree (and any worktree whose branch is unmerged), keep it intact for user inspection/recovery, and record it in `skipped_dirty_worktrees`.
   - Remove only clean worktrees whose branch is already merged (or has no unique commits).
2. Run `git worktree prune`.
3. Delete only merged temporary `worker/*` branches (report any unmerged `worker/*` branches without force-deleting them).
4. Remove temporary prompt files in `.ai/prompts/` — plus `.ai/queue.json` and `.ai/queue-state.json` when no unmerged worktrees were skipped (preserve `.ai/rate-limit.json` so any active cooldown survives cleanup).
5. Print compact JSON: `{"status":"ok","removed_worktrees":[...],"skipped_dirty_worktrees":[...],"removed_branches":[...],"unmerged_branches":[...],"cleaned_prompts":true}`.

### 4.3 Run End-to-End Smoke Test

1. Write a minimal prompt to `.ai/prompts/smoke-test.md`:
   `Respond with only OK without using any tools.`
2. Invoke the generated runner:
   `<runner.invoke> run --ticket smoke-test --prompt .ai/prompts/smoke-test.md --readonly --timeout 90`
3. Verify:
   - Runner printed valid compact JSON matching the schema (including `failure_kind`).
   - `worker_exit_code` is `0` and `failure_kind` is `"none"`.
   - `.ai/logs/smoke-test.log` exists and contains an `OK` response (check only the tail if needed).
   - No interactive prompt hung or blocked execution.
4. Remove `.ai/prompts/smoke-test.md` and `.ai/logs/smoke-test.log` after verification (or keep the log if troubleshooting a failure).
5. Handle smoke-test failures by `failure_kind`:
   - `rate_limit`: do **not** edit CLI flags and do **not** re-run immediately. Mark smoke test `WARN` with `retry_after_sec` / `cooldown_until` and tell the user to retry once the cooldown expires (or switch to a less restricted model/provider).
   - `quota_exhausted` or `auth`: do **not** retry. Mark smoke test `FAIL`, report the error class (without printing secrets), and stop.
   - `worker_error` or `timeout`: inspect `.ai/logs/smoke-test.log` (last 40 lines), fix the flag/config mismatch in `.ai/worker.config.json` and the runner script, and re-run once.

### 4.4 Report Summary

End with a concise status table and configuration summary:

| Check | Status | Details |
| --- | --- | --- |
| Worker CLI & flags | OK / WARN / FAIL | `<cli> <version>`, model: `<pinned-model or dynamic-default>`, profile: `<standard|local-small>`, effort: `<default> (<levels> \| unsupported)`, resume supported: yes/no |
| Credentials / Auth | OK / WARN / FAIL | Verified without printing secrets |
| Default workflow | OK / WARN / FAIL | sizing `<ticket_sizing>`, `max_concurrency: <N>`, `auto_start_queue: <true/false>`, notify: `<notify_policy>`, thorough review (`Standards`+`Spec`+UI): `<true/false>`, Worker-owned fixes: `<true/false>`, cleanup + `<completion_mode>` |
| Rate-limit config | OK / WARN / FAIL | `<profile>`, interval `<N>`s, max retries `<M>`, max wait `<W>`s |
| `.git/info/exclude` | OK / WARN / FAIL | `.ai/` excluded |
| Runner script | OK / WARN / FAIL | `.ai/scripts/worker-runner.<ext>` |
| Smoke test (`--readonly`) | OK / WARN / FAIL | Exit code, `failure_kind`, & JSON schema check |

Remind the user they can edit `.ai/worker.config.json` directly or re-run `setup-spec-worker` anytime, and that the project is now ready for `orchestrate-worker` (no spec) or `implement-spec-worker` (with spec/tickets).
