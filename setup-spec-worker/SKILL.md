---
name: setup-spec-worker
description: Guided one-time setup for the Orchestrator + External Worker architecture. Interviews the user, detects OS, project verification commands, and real flags of the chosen coding-agent CLI via --help, generates tailored .ai/worker.config.json and .ai/scripts/worker-runner.<ext>, excludes .ai/ in .git/info/exclude, and runs an end-to-end smoke test. Use before running implement-spec-worker or when switching worker CLI, model, or verification commands.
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
   - Existing `.ai/worker.config.json` (if re-running, load current values as defaults).
6. **Compatible local skills & trackers**:
   - Check for `docs/agents/issue-tracker.md` (and `AGENTS.md` / `CLAUDE.md` `## Agent skills` section), `.scratch/`, `TASKS.md`, `GLOSSARY.md`, `docs/adr/`.
   - Check whether `implement-spec`, `tdd`, and `code-review` skills are available in the current environment.

---

## Step 2: Interactive Configuration Interview

Present a compact summary of Step 1 findings (OS, detected Worker CLIs, detected verification commands, detected tracker/skills), then run the 7 configuration questions below.

- Use the Orchestrator's interactive multiple-choice question tool if available; otherwise present clean numbered lists.
- Mark the detected default on every question with **(Recommended)** or **(Default)**.
- **Always include an `Other (specify)` option** on every question.
- Tell the user they may answer in shorthand (e.g., *"use all defaults except worker=opencode and concurrency=2"*) to speed through setup.

### Questions

1. **Worker coding-agent CLI** *(annotate each preset with `[installed]` or `[not found]`)*:
   - `qwen` — Qwen Code
   - `opencode` — OpenCode
   - `pi` — Pi Coding Agent
   - `claude` — Claude Code
   - `codex` — Codex CLI
   - `aider` — Aider
   - Other (specify command/CLI)

2. **Worker model & provider**:
   - Use the CLI's existing saved default configuration *(Recommended)*
   - Specify provider / model ID / base URL / API key env var name (e.g., NVIDIA NIM, OpenRouter, local OpenAI-compatible server) — freeform input
   - Other (specify)

3. **Ticket source**:
   - Detected issue tracker from `docs/agents/issue-tracker.md` (if found) / GitHub Issues via `gh` *(Recommended when present)*
   - Local Markdown (`TASKS.md`, `.scratch/<feature>/issues/`, or decomposed from a Markdown spec)
   - Other (specify)

4. **Worker concurrency (`max_concurrency`)**:
   - `1` — Sequential *(Recommended for local GPUs or tight API rate limits)*
   - `2` or `3` — Parallel across independent frontier tickets
   - Other (specify positive integer)

5. **Verification, TDD, Review strategy & Retry limit**:
   - **Verification commands**: show the detected chain (e.g., `test`, `lint`, `typecheck`, `build`) and ask the user to confirm, edit, or skip.
   - **TDD enforcement on Worker**:
     - Only if the `tdd` skill is present *(Recommended)*
     - Always enforce red → green vertical slices
     - No
     - Other (specify)
   - **Review strategy**:
     - Mechanical micro-gate per ticket + full final code review *(Recommended — lowest Orchestrator token usage)*
     - Light diff review after each ticket + full final code review
     - Other (specify)
   - **Max Worker retries before Orchestrator fallback**: `2` *(Default)* / `1` / `3` / Other (specify)

6. **Completion / Pull Request mode**:
   - `push-pr` — Push integration branch + open PR with `gh` *(Recommended when `gh` and GitHub remote are available)*
   - `push-only` — Push integration branch only (open PR manually)
   - `local-only` — Keep work locally on the integration branch
   - Other (specify)

7. **Local runner script format (generated in `.ai/scripts/`)**:
   - Auto for current OS (`.sh` on Linux/macOS/WSL, `.ps1` on Windows) *(Recommended)*
   - Zero-dependency Node.js `.mjs` (cross-platform; ideal for shared multi-OS repos or WSL)
   - Zero-dependency Python `.py` (cross-platform)
   - Other (specify)

Wait for the user's answers before moving to Step 3.

---

## Step 3: Dynamic Worker Inspection & Credential Check

### 3.1 Verify required binaries

Confirm the chosen `<worker-cli>`, `git`, the chosen script runtime (`node` for `.mjs`, `python3`/`python` for `.py`), and `gh` (if `push-pr` or GitHub Issues was selected) are executable. If a required binary is missing, stop and give the exact install command or prerequisite.

### 3.2 Inspect real CLI flags dynamically

Run `<worker-cli> --help` (and its headless subcommand `--help` when applicable, such as `opencode run --help` or `codex exec --help`). Extract the **actual flags supported by the installed version** for these six capabilities:

1. **Headless / non-interactive prompt delivery**: positional argument, `-p`/`--prompt`/`--print`, subcommand (`run`/`exec`), stdin, or message file flag.
2. **Non-interactive permissions / auto-approve**: e.g., `--approval-mode yolo`, `--auto`, `--permission-mode bypassPermissions`, `--full-auto`, `--yes-always`.
3. **Read-only / safe inspection mode** (used by `--readonly` and smoke test): e.g., `--approval-mode plan`, `--tools read,grep,find,ls` / `--no-tools`, `--permission-mode plan`, or sandbox read-only flag.
4. **Structured output**: `json` or `stream-json` flag (if available) to make `session_id` extraction deterministic.
5. **Model / provider override**: flag syntax (e.g., `-m`, `--model`, `--provider`, `--openai-base-url`).
6. **Session resume**: resume/session ID flag (e.g., `-r`, `--resume`, `-s`, `--session`, `--session-id`) — or record `supported: false` if absent.

Use the preset reference below **only as starting hints** — live `--help` output is always the source of truth:

| Preset CLI | Typical headless form | Typical auto-approve | Typical read-only / safe | Typical JSON output | Typical model flag | Typical session resume |
| --- | --- | --- | --- | --- | --- | --- |
| `qwen` | `qwen "<prompt>"` (or stdin) | `--approval-mode yolo` | `--approval-mode plan` | `-o json` / `-o stream-json` | `-m <model>` | `-r <id>` / `--session-id <id>` |
| `opencode` | `opencode run "<prompt>"` | `--auto` | prompt constraint / `--agent` | `--format json` | `-m <provider/model>` | `-s <id>` (`--archived` for CI) |
| `pi` | `pi -p "<prompt>"` | default in `-p` | `--tools read,grep,find,ls` or `--no-tools` | `--mode json` | `--model <provider/id>` (`--provider`) | `--session <id>` / `--session-id <id>` (`--no-session` ephemeral) |
| `claude` | `claude -p "<prompt>"` | `--permission-mode bypassPermissions` | `--permission-mode plan` | `--output-format json` | `--model <model>` | `--resume <id>` (`--no-session-persistence`) |
| `codex` | `codex exec "<prompt>"` | `--full-auto` (verify via `--help`) | `--sandbox read-only` (verify via `--help`) | `--json` (verify via `--help`) | `-m <model>` | `codex exec resume` (verify via `--help`) |
| `aider` | `aider --message-file <file>` | `--yes-always` | `--dry-run` / `--chat-mode ask` | plain text | `--model <model>` | N/A (`supported: false`) |

If the user chose a custom CLI or flags are ambiguous, show the proposed command template and confirm it with the user before writing files.

### 3.3 Check credentials (never expose secrets)

Check whether the Worker's config directory or expected API key environment variable is present and non-empty (check existence/length only — **never print token or key values**). If missing, show the exact environment variable export or login command needed and pause until confirmed.

### 3.4 Exclude `.ai/` locally

Ensure `.ai/` is listed in `.git/info/exclude` (create the file if missing; append `.ai/` only if not already present). Never modify the tracked `.gitignore`.

---

## Step 4: Generate Local Files & Run Smoke Test

Create directories `.ai/scripts/`, `.ai/logs/`, `.ai/prompts/`, and `.ai/worktrees/` as needed.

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
    "headless_subcommand": [],
    "flags": {
      "prompt_mode": "<positional|flag|stdin|file>",
      "prompt_flag": "<e.g. -p or null>",
      "auto_approve": [],
      "readonly": [],
      "output_json": [],
      "model": [],
      "resume_flag": "<e.g. --resume or null>",
      "extra": []
    },
    "model_override": "<model id or null>",
    "provider_override": "<provider or null>",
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
    "max_concurrency": 1,
    "tdd_mode": "<if-skill-present|always|never>",
    "review_strategy": "<final-only|per-ticket-light>",
    "max_retries": 2,
    "default_timeout_sec": 900,
    "completion_mode": "<push-pr|push-only|local-only>"
  }
}
```

### 4.2 Generate `.ai/scripts/worker-runner.<sh|ps1|mjs|py>`

Generate a self-contained, zero-dependency runner script tailored to the chosen format and verified Worker CLI flags (`chmod +x` on Unix). Pass prompt content safely from the `--prompt <file>` path (prefer stdin or direct file reading over raw shell string interpolation so multi-line prompts, quotes, and Windows command-line length limits never break).

The runner **must** implement exactly three standard subcommands with a uniform JSON stdout contract:

#### 1. `run`

Arguments:
- `--ticket <id>` *(required)* — sanitized slug used for branch (`worker/<id>`), worktree (`.ai/worktrees/<id>`), and log filenames.
- `--base <branch>` *(required unless `--readonly`)* — base branch to branch/reset the worktree from.
- `--prompt <file>` *(required)* — path to the prompt Markdown file.
- `--verify "<cmd>"` *(optional)* — overrides `verification.default_command` from `.ai/worker.config.json`. Pass `""` or `"none"` to skip verification.
- `--session <id>` *(optional)* — passes the Worker's verified resume flag when `supports_resume` is true.
- `--timeout <sec>` *(optional)* — wall-clock timeout (defaults to `workflow.default_timeout_sec`).
- `--readonly` *(optional flag)* — runs directly in the repository root without creating a worktree or branch, uses `worker.flags.readonly` (instead of `auto_approve`), and skips verification.

Behavior:
1. Unless `--readonly`, create or realign git worktree `.ai/worktrees/<id>` on branch `worker/<id>` starting at `<base>` (if the worktree already exists on a retry, keep its current uncommitted/committed progress instead of wiping it unless `--base` was reset explicitly; when creating fresh, use `git worktree add -B worker/<id> .ai/worktrees/<id> <base>`).
2. Execute the Worker CLI inside the worktree (or repo root for `--readonly`) using the verified flags from `.ai/worker.config.json`, enforcing the timeout, and redirecting **all** Worker stdout and stderr to `.ai/logs/<id>.log` (append on retries with a clear separator, or write per-attempt log referenced in `log_file`).
3. If `supports_resume` is true, extract `session_id` from the Worker's JSON/stream-json log (or `null` if unavailable).
4. Unless `--readonly` or verification command is empty: run the verification command inside the worktree, redirecting stdout and stderr to `.ai/logs/<id>-verify.log`, and capture `verify_exit_code`.
5. Compute `changed_files` (array of modified + untracked repo-relative paths in the worktree compared to `<base>`, plus any committed changes on `worker/<id>`) and `diff_stat` (single-line `git diff --shortstat`). If `--readonly`, return `[]` and `""`.
6. Print **strictly one compact JSON object** (≤ 20 lines) to stdout and nothing else:

```json
{
  "ticket": "<id>",
  "worker_exit_code": 0,
  "verify_exit_code": 0,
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
- Ensure the runner exits with `0` whenever it successfully emits the JSON report (so the Orchestrator parses `worker_exit_code` and `verify_exit_code` cleanly), and exits non-zero only on runner invocation/argument/infrastructure errors (still emitting JSON with an `error` field if possible).

#### 2. `merge`

Arguments: `--ticket <id>`, `--base <branch>`.

Behavior:
1. Inside `.ai/worktrees/<id>`, if there are uncommitted changes left by the Worker, stage and commit them on `worker/<id>` with message `feat(<id>): implement ticket <id>` (or skip if already committed).
2. Rebase `worker/<id>` onto `<base>` (or fast-forward / clean merge into `<base>`).
3. If rebase/merge succeeds cleanly: advance `<base>` to the resulting commit, remove the worktree `.ai/worktrees/<id>`, delete the temporary branch `worker/<id>`, and print compact JSON:
   `{"ticket":"<id>","status":"ok","base":"<branch>","commit":"<sha>","conflicts":[]}`
4. If conflicts occur: abort the in-progress rebase/merge so the repo stays clean, keep the worktree intact for conflict resolution, and print compact JSON:
   `{"ticket":"<id>","status":"conflict","base":"<branch>","commit":null,"conflicts":["path/a","path/b"]}`

#### 3. `cleanup`

Behavior:
1. Remove all worktrees under `.ai/worktrees/`.
2. Run `git worktree prune`.
3. Delete merged temporary `worker/*` branches (report any unmerged `worker/*` branches without force-deleting them).
4. Remove temporary prompt files in `.ai/prompts/`.
5. Print compact JSON: `{"status":"ok","removed_worktrees":[...],"removed_branches":[...],"unmerged_branches":[...],"cleaned_prompts":true}`.

### 4.3 Run End-to-End Smoke Test

1. Write a minimal prompt to `.ai/prompts/smoke-test.md`:
   `Respond with only OK without using any tools.`
2. Invoke the generated runner:
   `<runner.invoke> run --ticket smoke-test --prompt .ai/prompts/smoke-test.md --readonly --timeout 90`
3. Verify:
   - Runner printed valid compact JSON matching the schema.
   - `worker_exit_code` is `0`.
   - `.ai/logs/smoke-test.log` exists and contains an `OK` response (check only the tail if needed).
   - No interactive prompt hung or blocked execution.
4. Remove `.ai/prompts/smoke-test.md` and `.ai/logs/smoke-test.log` after verification (or keep the log if troubleshooting a failure).
5. If the smoke test fails, inspect `.ai/logs/smoke-test.log` (last 40 lines), fix the flag/config mismatch in `.ai/worker.config.json` and the runner script, and re-run once.

### 4.4 Report Summary

End with a concise status table and configuration summary:

| Check | Status | Details |
| --- | --- | --- |
| Worker CLI & flags | OK / WARN / FAIL | `<cli> <version>`, resume supported: yes/no |
| Credentials / Auth | OK / WARN / FAIL | Verified without printing secrets |
| `.git/info/exclude` | OK / WARN / FAIL | `.ai/` excluded |
| Runner script | OK / WARN / FAIL | `.ai/scripts/worker-runner.<ext>` |
| Smoke test (`--readonly`) | OK / WARN / FAIL | Exit code & JSON schema check |

Remind the user they can edit `.ai/worker.config.json` directly or re-run `setup-spec-worker` anytime, and that the project is now ready for `implement-spec-worker`.
