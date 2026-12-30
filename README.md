# Spec Worker Skills

A suite of **pure-Markdown** [Agent Skills](https://agentskills.io/) for an **Orchestrator + External Worker** coding workflow:

- [`setup-spec-worker/SKILL.md`](setup-spec-worker/SKILL.md) — Guided one-time interview that detects your OS, project verification commands, real CLI flags (`--help`), and available models on the chosen Worker harness, generates tailored `.ai/` configuration + runner script, and runs an end-to-end smoke test.
- [`implement-spec-worker/SKILL.md`](implement-spec-worker/SKILL.md) — Spec-to-PR workflow that keeps planning, frontier scheduling, and final code review in the **Orchestrator** while delegating implementation to your chosen external **Worker** CLI inside isolated git worktrees.
- [`orchestrate-worker/SKILL.md`](orchestrate-worker/SKILL.md) — Prompt-to-PR workflow (no pre-written spec required): takes a natural-language goal, settles only critical ambiguities, sizes an appropriate ticket DAG into `.ai/BRIEF.md` + `.ai/TASKS.md` + `.ai/PLAN.md`, and hands execution, final review, and PR creation off to `implement-spec-worker`.

No pre-baked bash/PowerShell/Python scripts live in this repository. Everything platform- and CLI-specific is generated locally in `.ai/` (excluded via `.git/info/exclude`) during setup.

---

## Why Orchestrator + External Worker?

When a frontier agent plans, writes every line of code, debugs noisy test runs, and reviews its own work in one context window, it burns quota rapidly on raw tool output and repetitive file edits.

Splitting responsibilities cuts Orchestrator token consumption dramatically without sacrificing quality:

```mermaid
flowchart LR
    U[Spec + Tickets] --> O[Orchestrator Agent<br/>Shell Recon · Plan · Review]
    O -->|≤55-line prompts + .ai/queue.json<br/>Map & contracts, not code| R[Local Runner Script<br/>.ai/scripts/worker-runner queue]
    R -->|Isolated git worktrees<br/>Auto-verify & merge DAG| W[External Worker CLI<br/>Code · Tests · Fixes]
    W -->|All stdout/stderr -> .ai/logs/| R
    R -->|Single compact JSON summary| O
    O -->|Thorough code & UI review| PR[Integration Branch / PR]
```

- **Orchestrator stays lean ("Map & contracts, not code")**: runs 1–2 cheap shell-first discovery commands once (`git ls-files` / `rg -n`), writes `.ai/PLAN.md`, all ≤ 55–60 line **start-ready** prompts, and `.ai/queue.json`, launches the entire DAG in a single `worker-runner queue` call, stays completely silent until completion or blocking error (`notify_policy: "final-or-error"`), and performs a thorough final review (`Standards` + `Spec` + deep behavioral/test audit, plus UI/layout & live visual overflow/responsiveness verification whenever UI files change).
- **Autonomous unattended queue (`worker-runner queue`)**: drains the dependency-ordered ticket DAG inside the local runner script (zero Orchestrator turns between passing tickets), automatically handling verification, `allowed_paths` scope checks, transient `rate_limit` cooldown retries, and merges — waking the Orchestrator only once at queue completion or on the first real failure/blocker (with `--resume` support via `.ai/queue-state.json`).
- **Worker does the heavy lifting without wandering**: skips broad repo exploration/subagents, runs sequentially by default (`max_concurrency: 1`) in an isolated `.ai/worktrees/<id>` worktree, edits code, runs targeted per-ticket verification (`--verify`), fixes review findings, and absorbs noisy build/test loops in `.ai/logs/`.
- **Small/local model profile (`worker.profile: "local-small"`)**: tunes the workflow for fast local models (e.g., Mistral Nano, Qwen 7B–32B, Ollama/LM Studio/vLLM) — disables Worker `map-codebase`, sizes focused 1–3 file tickets, uses narrow per-ticket `--verify`, checks CLI `--help` for tool/turn scoping flags, and starts fresh sessions (never resuming bloated loops) on `timeout` retries.
- **Adaptive reasoning effort (`--effort`)**: `setup-spec-worker` detects via `--help` and model metadata whether the chosen CLI/model exposes configurable reasoning/thinking levels and records them in `worker.reasoning_effort`. The Orchestrator keeps the default at `low` (especially for local models) for routine tickets and escalates to `high` or `xhigh` / highest supported level only for genuinely complex tickets or logic-bug retries.
- **Rate-limit circuit breaker**: classifies `failure_kind` (`rate_limit`, `quota_exhausted`, `auth`, `timeout`, `worker_error`, `verify_error`, `none`), shares cooldown/spacing state across runs in `.ai/rate-limit.json`, applies `Retry-After` + positive-jitter backoff, drops concurrency to `1` on 429s, and fails fast on quota/auth exhaustion.
- **Deterministic fallback**: after `workflow.max_retries` failed attempts, the Orchestrator steps in directly on the minimal diff or asks you to resolve a spec ambiguity.

## Default Workflow

During `setup-spec-worker`, you are asked to confirm or customize this 6-step default workflow:

1. **Entry point**: `orchestrate-worker` (no spec) or `implement-spec-worker` (with spec/tickets).
2. **Balanced ticket sizing**: focused, balanced slices — avoid micro-ticket sprawl and oversized tickets that overwhelm a local Worker (`workflow.ticket_sizing: "balanced"`).
3. **Autonomous silent queue**: queue all tickets automatically (`worker-runner queue`, `max_concurrency: 1`, `auto_start_queue: true`, `notify_policy: "final-or-error"`) — notifies you only at completion or on a blocking error (zero per-ticket status messages or "still running" check-ins) to minimize Orchestrator token usage.
4. **Thorough mandatory code & UI review**: after all tickets merge, run a deep review (`Standards` + `Spec` + behavioral/edge-case/test audit, plus UI/layout & live rendered overflow/responsiveness verification whenever UI files change) on `git diff <base_branch>...HEAD`.
5. **Worker-owned finding fixes**: delegate `[BLOCKER]`, `[IMPORTANT]`, and real-risk findings to the local Worker and re-verify the fixes (including visual re-check for UI findings); Orchestrator edits code only as an explicit fallback after retries are exhausted.
6. **Closure**: worktree cleanup + `push-pr` (respecting `workflow.completion_mode`).

---

## Compatibility

### Orchestrators

Both `implement-spec-worker` and `orchestrate-worker` share the same local `.ai/` runner generated by `setup-spec-worker`, and all skills follow the open Agent Skills (`SKILL.md`) format with zero vendor- or IDE-specific assumptions. Any agent that reads `SKILL.md` can act as the **Orchestrator**, including:

- Antigravity
- Claude Code
- Codex
- OpenCode
- Cursor
- Any other Agent Skills–compatible host

### External Workers

`setup-spec-worker` ships with built-in discovery hints for common coding-agent CLIs and **always inspects `<cli> --help` dynamically at runtime** so generated runner flags match the exact version installed on your machine:

| Worker CLI | Binary | Headless Mode | Session Resume | Read-Only / Safe Mode |
| --- | --- | --- | --- | --- |
| **Qwen Code** | `qwen` | Positional prompt / stdin | Yes (`-r` / `--session-id`) | `--approval-mode plan` |
| **OpenCode** | `opencode` | `opencode run` | Yes (`-s`) | Agent / prompt constraint |
| **Pi Coding Agent** | `pi` | `pi -p` | Yes (`--session` / `--session-id`) | `--tools read,grep,find,ls` / `--no-tools` |
| **Claude Code** | `claude` | `claude -p` | Yes (`--resume`) | `--permission-mode plan` |
| **Codex CLI** | `codex` | `codex exec` | Verified via `--help` | Verified via `--help` |
| **Aider** | `aider` | `--message-file` | No | `--dry-run` / `--chat-mode ask` |
| **Custom CLI** | Any | Confirmed in interview | Optional | Optional |

### Ticket Trackers & Companion Skills

Works both **standalone** and alongside existing engineering skill suites:

- **Standalone**: point `implement-spec-worker` at a Markdown spec file or `TASKS.md` (if no tickets exist yet, the Orchestrator decomposes the spec into `.ai/TASKS.md`).
- **GitHub / GitLab Issues**: uses `gh` / `glab` when configured.
- **Companion skills**: automatically interoperates with `docs/agents/issue-tracker.md` (e.g., `setup-matt-pocock-skills` GitHub, GitLab, or `.scratch/` local-markdown layouts), `tdd`, `code-review`, `GLOSSARY.md`, and `docs/adr/`.

---

## Installation

### Option 1: Install via `npx skills` (Recommended)

Interactive install — prompts you to choose **which skills** to install, **which coding agent(s)** to target (Claude Code, Cursor, OpenCode, Codex, Antigravity, Pi, etc.), and whether to install **globally** or **into the current project**:

```bash
npx skills@latest add itsmrma/qwen-worker-skills
```

Common flags:

```bash
# Install for a specific agent (e.g., claude-code, cursor, opencode, codex)
npx skills@latest add itsmrma/qwen-worker-skills -a <agent>

# Install globally (available across all projects)
npx skills@latest add itsmrma/qwen-worker-skills -g

# Install only one skill
npx skills@latest add itsmrma/qwen-worker-skills --skill setup-spec-worker

# List available skills without installing
npx skills@latest add itsmrma/qwen-worker-skills --list

# Update installed skills later
npx skills@latest update
```

*(Note: when prompted to pick skills, make sure to include `setup-spec-worker` for first-time setup.)*

### Option 2: Manual install per Orchestrator

Clone this repository and copy the skill folders (`setup-spec-worker/`, `implement-spec-worker/`, and `orchestrate-worker/`) into your Orchestrator's skills directory:

| Orchestrator | Global skills path | Project-local path |
| --- | --- | --- |
| **Universal / Antigravity / Codex** | `~/.agents/skills/` | `.agents/skills/` |
| **Claude Code** | `~/.claude/skills/` | `.claude/skills/` |
| **OpenCode** | `~/.config/opencode/skills/` (or `~/.agents/skills/`) | `.opencode/skills/` |
| **Cursor** | `~/.cursor/skills/` (or `~/.agents/skills/`) | `.cursor/skills/` |

Example (macOS / Linux / WSL):

```bash
git clone https://github.com/itsmrma/qwen-worker-skills.git /tmp/spec-worker-skills
mkdir -p ~/.agents/skills
cp -r /tmp/spec-worker-skills/setup-spec-worker /tmp/spec-worker-skills/implement-spec-worker /tmp/spec-worker-skills/orchestrate-worker ~/.agents/skills/
```

Example (Windows PowerShell):

```powershell
git clone https://github.com/itsmrma/qwen-worker-skills.git "$env:TEMP\spec-worker-skills"
New-Item -ItemType Directory -Force "$env:USERPROFILE\.agents\skills" | Out-Null
Copy-Item -Recurse -Force "$env:TEMP\spec-worker-skills\setup-spec-worker", "$env:TEMP\spec-worker-skills\implement-spec-worker", "$env:TEMP\spec-worker-skills\orchestrate-worker" "$env:USERPROFILE\.agents\skills\"
```

---

## Quickstart (2 Steps)

### 1. Run `setup-spec-worker` (once per project)

In your target repository, ask your Orchestrator to run `setup-spec-worker` (or invoke `/setup-spec-worker`).

It will:
1. Silently detect your OS, installed worker CLIs, project test/lint/build commands, git base branch, and any existing tracker/skills.
2. Walk you through a round-by-round `grill-me`-style setup interview using the harness's built-in interactive question tool when available (supporting shorthand like *"use all defaults except worker=pi and concurrency=2"*), polling the available/configured models on your chosen Worker harness between Round 1 and Round 2 so you can pick and pin a specific model (protecting your project if the harness's global default changes later).
3. Inspect `<worker-cli> --help` live to capture the real flags supported by your installed CLI version and verify credentials without printing secrets.
4. Generate `.ai/worker.config.json` and `.ai/scripts/worker-runner.<sh|ps1|mjs|py>`, exclude `.ai/` via `.git/info/exclude`, and run a live `--readonly` smoke test.

### 2. Run `implement-spec-worker` **or** `orchestrate-worker`

**Option A — Starting from a spec (`implement-spec-worker`):**
Provide a spec (Markdown file, issue number, or tracker link) and ask your Orchestrator to run `implement-spec-worker` (or invoke `/implement-spec-worker`):

1. **Plan**: reads the spec + ticket graph, runs 1–2 cheap shell-first discovery commands once (skipping Worker `map-codebase` under `local-small`), writes `.ai/PLAN.md` with exact target files/contracts, and creates an integration branch.
2. **Execute (unattended queue)**: writes all start-ready prompts + `.ai/queue.json` upfront and runs `worker-runner queue` in one call — automatically verifying, scope-checking, and merging each ticket in dependency order while staying silent until completion or blocking error (resuming with `--resume` after any targeted Phase 2.5 retry or fallback).
3. **Thorough review**: runs a deep review (`Standards` + `Spec` + behavioral/test audit + UI/layout & live rendered overflow/responsiveness checks whenever UI files change) on `git diff <base>...HEAD`, writes `.ai/REVIEW.md` (`[BLOCKER]`, `[IMPORTANT]`, `[NIT]`), delegates `review-fixes` to the Worker if needed, and re-verifies the fixes.
4. **Close**: runs `worker-runner cleanup`, updates tickets, pushes / opens a PR according to your configured completion mode, and sends one final summary.

**Option B — Starting from a raw prompt (`orchestrate-worker`):**
Just describe what you want in natural language (e.g., `/orchestrate-worker Add dark mode toggle persisted in localStorage`):

1. **Discover & clarify**: runs shell-first deterministic discovery (skipping Worker `map-codebase` under `local-small`) and asks at most one short round of questions only if critical ambiguities remain.
2. **Size, plan & auto-start**: picks the smallest sensible ticket count (1 ticket for small tasks, 2–8 vertical slices for larger goals), writes `.ai/BRIEF.md`, `.ai/TASKS.md`, and `.ai/PLAN.md`, and automatically starts the queue on the integration branch (pausing only if `auto_start_queue: false` or the task exceeds safe sizing).
3. **Execute, review & ship**: hands Phases 2–4 off to `implement-spec-worker` to drain the queue silently, run the thorough code & UI review, clean up, and report once at the end (or on error).

---

## Local `.ai/` Layout (Generated at Setup Time)

All runtime artifacts stay untracked via `.git/info/exclude`:

```text
.ai/
├── worker.config.json          # Interview answers, verified CLI flags, verify & rate-limit config
├── rate-limit.json             # Shared cooldown, spacing & consecutive 429 counter (preserved on cleanup)
├── BRIEF.md                    # Goal, acceptance criteria & non-goals (from orchestrate-worker)
├── TASKS.md                    # Generated ticket DAG (from orchestrate-worker or standalone spec)
├── PLAN.md                     # Orchestrator's ticket DAG, contracts, and file scopes
├── queue.json                  # Dependency-ordered ticket queue manifest for worker-runner queue
├── queue-state.json            # Per-ticket queue progress for --resume (cleaned on completion)
├── MAP.md                      # Optional read-only codebase map for large repos
├── REVIEW.md                   # Final [BLOCKER] / [IMPORTANT] / [NIT] review findings
├── scripts/
│   └── worker-runner.<ext>     # Tailored runner (.sh, .ps1, .mjs, or .py) with run/queue/merge/cleanup
├── prompts/                    # Ephemeral ≤55-line start-ready prompts (cleaned on completion)
├── logs/                       # Full worker & verification logs (never loaded whole into context)
└── worktrees/                  # Isolated per-ticket git worktrees (removed on merge/cleanup)
```

---

## Repository Structure

```text
.
├── README.md
├── setup-spec-worker/
│   └── SKILL.md
├── implement-spec-worker/
│   └── SKILL.md
└── orchestrate-worker/
    └── SKILL.md
```
