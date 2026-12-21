# Spec Worker Skills

A pair of **pure-Markdown** [Agent Skills](https://agentskills.io/) for an **Orchestrator + External Worker** coding workflow:

- [`setup-spec-worker/SKILL.md`](setup-spec-worker/SKILL.md) — Guided one-time interview that detects your OS, project verification commands, and real CLI flags (`--help`), generates tailored `.ai/` configuration + runner script, and runs an end-to-end smoke test.
- [`implement-spec-worker/SKILL.md`](implement-spec-worker/SKILL.md) — Spec-to-PR workflow that keeps planning, frontier scheduling, and final code review in the **Orchestrator** while delegating implementation to your chosen external **Worker** CLI inside isolated git worktrees.

No pre-baked bash/PowerShell/Python scripts live in this repository. Everything platform- and CLI-specific is generated locally in `.ai/` (excluded via `.git/info/exclude`) during setup.

---

## Why Orchestrator + External Worker?

When a frontier agent plans, writes every line of code, debugs noisy test runs, and reviews its own work in one context window, it burns quota rapidly on raw tool output and repetitive file edits.

Splitting responsibilities cuts Orchestrator token consumption dramatically without sacrificing quality:

```mermaid
flowchart LR
    U[Spec + Tickets] --> O[Orchestrator Agent<br/>Plan · Frontier · Review]
    O -->|≤40-line pointer prompt| R[Local Runner Script<br/>.ai/scripts/worker-runner]
    R -->|Isolated git worktree<br/>Headless CLI| W[External Worker CLI<br/>Code · Tests · Fixes]
    W -->|All stdout/stderr -> .ai/logs/| R
    R -->|Compact JSON ≤20 lines| O
    O -->|Final diff-only review| PR[Integration Branch / PR]
```

- **Orchestrator stays lean**: reads specs, builds `.ai/PLAN.md`, writes ≤ 40-line pointer prompts, checks a ≤ 20-line JSON status report per ticket, and reviews only `git diff <base>...HEAD` at the end.
- **Worker does the heavy lifting**: runs headlessly in an isolated `.ai/worktrees/<id>` worktree, edits code, runs tests/linters, and absorbs noisy build/test loops in `.ai/logs/`.
- **Deterministic fallback**: after `max_retries` failed attempts, the Orchestrator steps in directly on the minimal diff or asks you to resolve a spec ambiguity.

---

## Compatibility

### Orchestrators

Both skills follow the open Agent Skills (`SKILL.md`) format and contain zero vendor- or IDE-specific assumptions. Any agent that reads `SKILL.md` can act as the **Orchestrator**, including:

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

Clone this repository and copy both skill folders (`setup-spec-worker/` and `implement-spec-worker/`) into your Orchestrator's skills directory:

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
cp -r /tmp/spec-worker-skills/setup-spec-worker /tmp/spec-worker-skills/implement-spec-worker ~/.agents/skills/
```

Example (Windows PowerShell):

```powershell
git clone https://github.com/itsmrma/qwen-worker-skills.git "$env:TEMP\spec-worker-skills"
New-Item -ItemType Directory -Force "$env:USERPROFILE\.agents\skills" | Out-Null
Copy-Item -Recurse -Force "$env:TEMP\spec-worker-skills\setup-spec-worker", "$env:TEMP\spec-worker-skills\implement-spec-worker" "$env:USERPROFILE\.agents\skills\"
```

---

## Quickstart (2 Steps)

### 1. Run `setup-spec-worker` (once per project)

In your target repository, ask your Orchestrator to run `setup-spec-worker` (or invoke `/setup-spec-worker`).

It will:
1. Silently detect your OS, installed worker CLIs, project test/lint/build commands, git base branch, and any existing tracker/skills.
2. Walk you through a round-by-round `grill-me`-style setup interview using the harness's built-in interactive question tool when available (supporting shorthand like *"use all defaults except worker=pi and concurrency=2"*).
3. Inspect `<worker-cli> --help` live to capture the real flags supported by your installed CLI version and verify credentials without printing secrets.
4. Generate `.ai/worker.config.json` and `.ai/scripts/worker-runner.<sh|ps1|mjs|py>`, exclude `.ai/` via `.git/info/exclude`, and run a live `--readonly` smoke test.

### 2. Run `implement-spec-worker`

Provide a spec (Markdown file, issue number, or tracker link) and ask your Orchestrator to run `implement-spec-worker` (or invoke `/implement-spec-worker`):

1. **Plan**: reads the spec + ticket graph, optionally runs a read-only codebase map via the Worker, writes `.ai/PLAN.md`, and creates an integration branch.
2. **Execute**: dispatches unblocked frontier tickets via `worker-runner run` (respecting `max_concurrency`), enforces mechanical micro-gates, merges via `worker-runner merge`, and retries failures with minimal error context before falling back to the Orchestrator.
3. **Review**: reviews `git diff <base>...HEAD`, writes `.ai/REVIEW.md` (`[BLOCKER]`, `[IMPORTANT]`, `[NIT]`), and dispatches one `review-fixes` pass if any blockers or important issues exist.
4. **Close**: runs `worker-runner cleanup`, updates tickets, and pushes / opens a PR according to your configured completion mode.

---

## Local `.ai/` Layout (Generated at Setup Time)

All runtime artifacts stay untracked via `.git/info/exclude`:

```text
.ai/
├── worker.config.json          # Interview answers, verified CLI flags, verify commands
├── PLAN.md                     # Orchestrator's ticket DAG, contracts, and file scopes
├── MAP.md                      # Optional read-only codebase map for large repos
├── REVIEW.md                   # Final [BLOCKER] / [IMPORTANT] / [NIT] review findings
├── scripts/
│   └── worker-runner.<ext>     # Tailored runner (.sh, .ps1, .mjs, or .py) with run/merge/cleanup
├── prompts/                    # Ephemeral ≤40-line pointer prompts (cleaned on completion)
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
└── implement-spec-worker/
    └── SKILL.md
```
