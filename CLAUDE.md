# CLAUDE.md — Claude Code Repository Guide

This file provides AI assistants with the context needed to understand, navigate, and contribute to this repository effectively.

---

## Project Overview

This is **Anthropic's official Claude Code plugin and configuration repository**. It is **not** a compiled application — the `claude` CLI is distributed separately via installation scripts (curl, Homebrew, Windows PowerShell, or npm). This repository contains:

- **Official plugins** that extend Claude Code's capabilities
- **Example configurations** for hooks and settings
- **GitHub automation** workflows and scripts for issue/PR lifecycle management
- **Custom slash commands** used by the Claude Code GitHub Action

**Current version:** 2.1.79 (tracked in `CHANGELOG.md`)

**Runtimes used:**
- Node.js 20+ (devcontainer base)
- TypeScript via [Bun](https://bun.sh/) runtime for scripts
- Python 3 for hooks
- Bash for utility scripts

---

## Repository Structure

```
.
├── .claude/                    # Claude Code custom commands for this repo
│   └── commands/               # Slash command definitions (.md files)
├── .claude-plugin/             # Plugin marketplace metadata
│   └── marketplace.json        # Registry of all 13 official plugins
├── .devcontainer/              # VS Code devcontainer configuration
│   ├── Dockerfile              # Node.js 20 base + dev tools (zsh, gh, jq, fzf)
│   └── devcontainer.json       # Extensions, settings, volume mounts
├── .github/
│   ├── ISSUE_TEMPLATE/         # Issue templates (bug, feature, docs, model behavior)
│   └── workflows/              # 12 GitHub Actions CI/CD workflows
├── .vscode/
│   └── extensions.json         # Recommended extensions (ESLint, Prettier, GitLens)
├── examples/
│   ├── hooks/                  # Example hook scripts (Python)
│   └── settings/               # Example settings.json files (lax, strict, sandbox)
├── plugins/                    # 13 official Claude Code plugins (see below)
├── scripts/                    # Issue management automation (TypeScript + Bash)
├── CHANGELOG.md                # Detailed release history
├── LICENSE.md                  # Anthropic PBC commercial terms
├── README.md                   # Product overview and installation instructions
└── SECURITY.md                 # HackerOne vulnerability disclosure policy
```

---

## Plugin Architecture

Each plugin is self-contained under `plugins/<plugin-name>/` and follows this standard layout:

```
plugins/<plugin-name>/
├── .claude-plugin/
│   └── plugin.json             # Metadata: name, description, version, author, tags
├── commands/
│   └── <command-name>.md       # Slash command definitions
├── agents/
│   └── <agent-name>.md         # Agent definitions
├── skills/                     # Reference docs for agent skill modules
├── hooks/
│   ├── hooks.json              # Hook event bindings
│   └── *.py                    # Python hook handler scripts
├── .mcp.json                   # Optional: MCP server configuration
└── README.md                   # Plugin documentation
```

All plugins are registered in `.claude-plugin/marketplace.json`.

### Official Plugins (13 total)

| Plugin | Purpose |
|--------|---------|
| `feature-dev` | 7-phase guided feature development workflow with code-explorer, code-architect, code-reviewer agents |
| `plugin-dev` | Comprehensive toolkit for building Claude Code plugins with 7 expert skills |
| `pr-review-toolkit` | 6 specialized PR review agents (comments, tests, errors, types, quality, simplification) |
| `hookify` | Rule-based behavior prevention system with Python rule engine |
| `code-review` | Automated PR review using 5 parallel Sonnet agents |
| `agent-sdk-dev` | Tools for developing with the Claude Agent SDK |
| `commit-commands` | Git workflow automation (`/commit`, `/commit-push-pr`, `/clean_gone`) |
| `ralph-wiggum` | Self-referential AI loop iteration framework |
| `learning-output-style` | Educational output mode mimicking a deprecated response style |
| `explanatory-output-style` | Injects explanatory context into responses |
| `frontend-design` | Production-grade UI design guidance |
| `security-guidance` | Security pattern warnings triggered on file edits |
| `claude-opus-4-5-migration` | Model migration assistant |

---

## Command File Conventions

Command files live in `.claude/commands/` (repo-level) or `plugins/*/commands/` (plugin-level).

**File format:**
```markdown
---
allowed-tools: Bash(git status:*), Bash(git add:*), Read, Edit
description: Brief one-line description of the command
---

## Context
- Current branch: `!`git branch --show-current``
- Any other dynamic context

## Your task
1. Step one
2. Step two
3. ...
```

**Key conventions:**
- Use YAML frontmatter with `allowed-tools` to restrict tool access
- Scope `Bash` tool with `Bash(specific-command:*)` patterns, never allow bare `Bash`
- `## Context` provides situational information (can use backtick shell commands for dynamic data)
- `## Your task` uses numbered steps with clear deliverables
- Commands aim to complete the full task in a single invocation

---

## Agent File Conventions

Agent files live in `plugins/*/agents/`.

**File format:**
```markdown
---
name: agent-name
description: >
  Comprehensive description used for agent selection. Be specific about
  when to use this agent and what it produces.
tools: Glob, Grep, Read, WebFetch, TodoWrite, WebSearch
model: sonnet
color: yellow
---

## Core Mission
[Single sentence stating the agent's primary responsibility]

## Core Process
[Detailed numbered methodology — how the agent approaches its task]

## Output Guidance
[Specific formatting requirements, including file:line reference requirements]
```

**Key conventions:**
- `description` is used by orchestrators to select the right agent — be explicit
- `tools` lists only what the agent needs (principle of least privilege)
- `model` is typically `sonnet`; use `opus` only for complex reasoning tasks
- `color` options: `yellow`, `blue`, `green`, `red`, `purple`, `orange` (for UI distinction)
- Output must include `file:line` references for any code-related findings
- Agents should be focused and opinionated — avoid "multiple options" hedging

---

## Hook System

Hooks enable programmatic control over Claude Code's tool execution lifecycle.

### Hook Configuration (`hooks/hooks.json`)
```json
{
  "hooks": {
    "PreToolUse": [
      {
        "type": "command",
        "command": "python3 ${CLAUDE_PLUGIN_ROOT}/hooks/handler.py",
        "timeout": 10
      }
    ]
  }
}
```

**Event types:**
| Event | When it fires |
|-------|--------------|
| `PreToolUse` | Before a tool is executed |
| `PostToolUse` | After a tool completes |
| `Stop` | When the session ends |
| `UserPromptSubmit` | When the user submits a prompt |

### Hook Script Pattern (Python 3)
```python
import json, sys

hook_data = json.load(sys.stdin)
tool_name = hook_data.get("tool_name")
tool_input = hook_data.get("tool_input", {})

# Decision logic here

# Exit codes:
# 0 — allow the tool to proceed
# 1 — show a user-visible error message (print to stdout first)
# 2 — block the tool silently
sys.exit(0)
```

**Key conventions:**
- Always parse JSON from stdin; write feedback to stdout before non-zero exit
- Use `${CLAUDE_PLUGIN_ROOT}` in `hooks.json` paths (not hardcoded paths)
- Keep hook scripts fast — they block tool execution
- Exit `0` by default; only exit non-zero when action is needed

### Example: Bash Command Validator
See `examples/hooks/bash_command_validator_example.py` — demonstrates converting `grep` to `rg`, validating `find` usage, with proper exit code semantics.

---

## Settings File Conventions

Settings files live in `examples/settings/` and follow Claude Code's `settings.json` schema.

| File | Purpose |
|------|---------|
| `settings-lax.json` | Permissive — allows broad tool access |
| `settings-strict.json` | Restrictive — minimal tool permissions |
| `settings-bash-sandbox.json` | Sandboxed bash execution environment |

See `examples/settings/README.md` for guidance on choosing appropriate security levels.

---

## Scripts

Automation scripts in `scripts/` manage GitHub issue and PR lifecycle.

**TypeScript scripts** (run with Bun: `#!/usr/bin/env bun`):
| Script | Purpose |
|--------|---------|
| `sweep.ts` | Issue lifecycle management — sweeps issues and applies state transitions |
| `auto-close-duplicates.ts` | Automatically closes confirmed duplicate issues |
| `backfill-duplicate-comments.ts` | Migrates historical duplicate comments |
| `issue-lifecycle.ts` | Defines issue state machine transitions |
| `lifecycle-comment.ts` | Posts automated lifecycle comments on issues |

**Bash scripts:**
| Script | Purpose |
|--------|---------|
| `gh.sh` | GitHub CLI wrapper with input validation |
| `comment-on-duplicates.sh` | Comments on issues identified as duplicates |
| `edit-issue-labels.sh` | Batch label editing utility |

**Required environment variable:** `GITHUB_TOKEN`

---

## GitHub Actions Workflows

Workflows are in `.github/workflows/`. All are triggered by repository events.

| Workflow | Trigger | Purpose |
|----------|---------|---------|
| `claude.yml` | `@claude` mention in issues/PRs | Main AI integration using `anthropics/claude-code-action@v1` |
| `claude-dedupe-issues.yml` | Issue events | Detects duplicate issues |
| `claude-issue-triage.yml` | Issue opened | Categorizes and labels new issues |
| `auto-close-duplicates.yml` | Schedule/label | Auto-closes confirmed duplicates |
| `backfill-duplicate-comments.yml` | Manual | Historical comment migration |
| `issue-lifecycle-comment.yml` | Issue events | Posts lifecycle transition comments |
| `lock-closed-issues.yml` | Schedule | Locks issues closed for 3+ months |
| `log-issue-events.yml` | Issue events | Event audit logging |
| `non-write-users-check.yml` | PR events | Validates contributor permissions |
| `remove-autoclose-label.yml` | Issue events | Cleans up autoclose labels |
| `sweep.yml` | Schedule | Runs issue sweep automation |
| `issue-opened-dispatch.yml` | Issue opened | Dispatches events for new issues |

**`claude.yml` key settings:**
- Model: `claude-sonnet-4-5-20250929`
- Action: `anthropics/claude-code-action@v1`
- Permissions: `contents: read`, `pull-requests: read`, `issues: read`, `id-token: write`
- Triggered by: `@claude` mentions in issue comments, PR comments, PR reviews

---

## Development Conventions

### No Root Package.json
There is no `package.json` at the repo root. This is not an npm package. Do not create one.

### Formatting & Linting
- **Prettier** — enforced via devcontainer (format on save)
- **ESLint** — enforced via devcontainer (auto-fix on save)
- No root-level config files exist; configs are expected in individual plugin directories

### Markdown
- Use GitHub-flavored Markdown (GFM)
- Use YAML frontmatter for command/agent metadata
- Prefer `##` for major sections, `###` for subsections
- Use backtick code fences with language specifiers
- Include `file:line` references when pointing to code locations

### Commit Style
Write clear, descriptive commit messages in past tense. Example:
```
Add hookify plugin with rule-based behavior prevention engine
Update feature-dev workflow to include 7th summary phase
Fix duplicate issue detection in auto-close workflow
```

### Branch Naming
Claude-driven branches follow the pattern: `claude/<description>-<session-id>`

### No Formal Test Framework
Testing is example/config-based:
- Hook behavior validated via `plugins/hookify/examples/*.local.md` rule files
- Settings validated via `examples/settings/` configuration files
- No `jest`, `vitest`, or other test runner is used

---

## Key Files Quick Reference

| File | Purpose |
|------|---------|
| `README.md` | Product overview, installation methods, plugin info |
| `CHANGELOG.md` | Full version history with release notes |
| `SECURITY.md` | HackerOne vulnerability disclosure policy |
| `.claude-plugin/marketplace.json` | Central plugin registry |
| `.devcontainer/Dockerfile` | Development environment definition |
| `.github/workflows/claude.yml` | Main Claude Code GitHub Action |
| `examples/hooks/bash_command_validator_example.py` | Reference hook implementation |
| `plugins/hookify/` | Reference plugin for hook system patterns |
| `plugins/feature-dev/` | Reference plugin for multi-agent workflows |

---

## Common Tasks

### Adding a New Plugin
1. Create `plugins/<plugin-name>/` directory
2. Add `.claude-plugin/plugin.json` with metadata (name, description, version, author, tags)
3. Add `commands/`, `agents/`, `hooks/` as needed following conventions above
4. Add a `README.md` documenting the plugin
5. Register the plugin in `.claude-plugin/marketplace.json`

### Adding a New Slash Command (repo-level)
1. Create `.claude/commands/<command-name>.md`
2. Add YAML frontmatter with `allowed-tools` and `description`
3. Write `## Context` and `## Your task` sections

### Adding a New Hook
1. Create or update `plugins/<plugin-name>/hooks/hooks.json`
2. Create the Python handler script in `plugins/<plugin-name>/hooks/`
3. Use `${CLAUDE_PLUGIN_ROOT}` for paths in `hooks.json`
4. Test with exit codes: `0` (allow), `1` (error), `2` (block)

### Running Issue Management Scripts
```bash
# Requires GITHUB_TOKEN in environment
GITHUB_TOKEN=<token> bun scripts/sweep.ts
GITHUB_TOKEN=<token> bun scripts/auto-close-duplicates.ts
```
