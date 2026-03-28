# Claude Code Features Reference

A comprehensive guide to Claude Code's features and capabilities.

## Table of Contents

- [Core Tools](#core-tools)
- [Skills](#skills)
- [Hooks](#hooks)
- [MCP Servers](#mcp-servers)
- [Memory System](#memory-system)
- [Agents & Subagents](#agents--subagents)
- [Plans & Tasks](#plans--tasks)
- [Permissions](#permissions)
- [Settings & Configuration](#settings--configuration)
- [Git Integration](#git-integration)
- [IDE Integrations](#ide-integrations)
- [Slash Commands](#slash-commands)
- [Models](#models)
- [Multiple Sessions](#multiple-sessions)
- [Session Management](#session-management)

---

## Core Tools

Claude Code provides built-in tools that the AI uses to interact with your codebase:

| Tool | Purpose |
|------|---------|
| **Read** | Read file contents with line numbers |
| **Edit** | Make precise string replacements in files |
| **Write** | Create new files or completely rewrite existing ones |
| **Bash** | Execute shell commands |
| **Grep** | Search file contents using regex (powered by ripgrep) |
| **Glob** | Find files by name pattern |
| **Agent** | Launch specialized subagents for complex tasks |
| **WebSearch** | Search the web for information |
| **WebFetch** | Fetch content from URLs |
| **LSP** | Language Server Protocol queries (go-to-definition, references) |
| **NotebookEdit** | Edit Jupyter notebook cells |

### Tool Selection Guidelines

- Use **Read** instead of `cat`, `head`, `tail`
- Use **Edit** instead of `sed`, `awk`
- Use **Write** instead of `echo >` or heredocs
- Use **Grep** instead of `grep` or `rg`
- Use **Glob** instead of `find` or `ls`
- Reserve **Bash** for system commands that need actual shell execution

---

## Skills

Skills are reusable, shareable prompt templates that extend Claude Code's capabilities.

### Location Hierarchy (highest priority first)

1. **Enterprise** — managed settings (organization-wide)
2. **Personal** — `~/.claude/skills/<skill-name>/SKILL.md`
3. **Project** — `.claude/skills/<skill-name>/SKILL.md`
4. **Plugin** — `<plugin>/skills/<skill-name>/SKILL.md`

### Skill File Structure

```
.claude/skills/
└── my-skill/
    ├── SKILL.md          # Required: main instructions
    ├── reference.md      # Optional: detailed docs
    └── examples.md       # Optional: usage examples
```

### SKILL.md Frontmatter

```yaml
---
name: my-skill                    # Display name, used as /my-skill
description: What this skill does # Crucial for auto-invocation matching
argument-hint: [arg1] [arg2]      # Shown during autocomplete
disable-model-invocation: false   # true = only user can invoke
user-invocable: true              # false = hidden from / menu
allowed-tools: Read, Grep, Glob   # Tools allowed without permission prompt
model: sonnet                     # Override session model
effort: high                      # low | medium | high | max
context: fork                     # Run in isolated subagent context
agent: Explore                    # Subagent type when context: fork
---
```

### Invocation

- **User**: Type `/skill-name [arguments]`
- **Auto**: Claude matches your request to the skill's `description`

### Variables

| Variable | Description |
|----------|-------------|
| `$ARGUMENTS` | All arguments passed |
| `$ARGUMENTS[N]` / `$N` | Specific argument by index (0-based) |
| `${CLAUDE_SESSION_ID}` | Current session ID |
| `${CLAUDE_SKILL_DIR}` | Directory containing the SKILL.md |
| `` !`command` `` | Dynamic context injection (runs before Claude sees content) |

---

## Hooks

Hooks are shell commands that execute in response to Claude Code events.

### Event Types

| Hook | When It Fires |
|------|---------------|
| `PreToolUse` | Before a tool is executed |
| `PostToolUse` | After a tool completes |
| `Notification` | When Claude sends a notification |
| `Stop` | When Claude finishes a response |
| `SubagentStop` | When a subagent completes |

### Configuration

Hooks are configured in `settings.json`:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": ["echo 'About to run a bash command'"]
      }
    ]
  }
}
```

### Use Cases

- Enforce coding standards before file writes
- Run linters/formatters after edits
- Send notifications on completion
- Block dangerous commands
- Auto-run tests after code changes

---

## MCP Servers

Model Context Protocol (MCP) servers extend Claude Code with external integrations.

### Configuration

In `settings.json` or `.claude/settings.json`:

```json
{
  "mcpServers": {
    "server-name": {
      "command": "npx",
      "args": ["-y", "@some/mcp-server"],
      "env": {
        "API_KEY": "..."
      }
    }
  }
}
```

### What MCP Provides

- **Tools**: New capabilities (e.g., database queries, API calls)
- **Resources**: Data sources Claude can read
- **Prompts**: Reusable prompt templates

---

## Memory System

Claude Code has two complementary memory mechanisms that persist across conversations. See [Memory System deep-dive](features/memory.md) for full details.

### Auto Memory

Claude autonomously writes and recalls learned patterns, preferences, and context.

- **Location:** `~/.claude/projects/<project-path>/memory/`
- **Index:** `MEMORY.md` — loaded every session (first 200 lines / 25KB)
- **Machine-local:** not synced to cloud or other machines
- **Toggle:** `/memory` slash command, or `autoMemoryEnabled: false` in settings

### Memory Types

| Type | Purpose |
|------|---------|
| **user** | User's role, preferences, expertise |
| **feedback** | Guidance on approach (do this, don't do that) |
| **project** | Ongoing work, goals, deadlines |
| **reference** | Pointers to external resources |

### Memory File Format

```markdown
---
name: memory-name
description: One-line description for relevance matching
type: user | feedback | project | reference
---

Memory content here.
**Why:** reason
**How to apply:** when this kicks in
```

### MEMORY.md

An index file listing all memory files with one-line summaries. Always loaded at session start. Keep under 200 lines.

### CLAUDE.md

Human-authored instruction files loaded at every session. Hierarchy (most specific wins):

- `~/.claude/CLAUDE.md` — user-level, all projects
- `./CLAUDE.md` or `./.claude/CLAUDE.md` — project-level, shared via source control
- `./.claude/rules/` — topic-specific rule files

Use `/init` to generate an initial CLAUDE.md. Use `/memory` to view all active instruction files.

---

## Agents & Subagents

Claude Code can spawn specialized subagents for parallel or complex work.

### Built-in Agent Types

| Agent | Purpose | Tools Available |
|-------|---------|-----------------|
| **general-purpose** | Multi-step research and tasks | All tools |
| **Explore** | Fast codebase exploration | All except Edit, Write, Agent |
| **Plan** | Architecture and implementation planning | All except Edit, Write, Agent |

### Custom Agents

Place custom agent definitions in `.claude/agents/`:

```
.claude/agents/
└── my-agent.md
```

### Usage

```
Agent(subagent_type="Explore", prompt="Find all API endpoints")
```

### Key Features

- Run in foreground (blocking) or background
- Can use git worktree isolation
- Support for parallel execution
- Full context preservation for continued conversations via SendMessage

---

## Plans & Tasks

### Plans

Plan mode designs implementation strategies before coding:

- Enter with `/plan` or `EnterPlanMode`
- Claude analyzes, identifies files, considers trade-offs
- Returns step-by-step implementation plans
- Exit with `ExitPlanMode` to begin implementation

### Tasks

Tasks break work into trackable steps:

- **TaskCreate**: Create a new task with description
- **TaskUpdate**: Mark tasks as in-progress, completed, or failed
- **TaskList**: View all tasks and their status
- **TaskOutput**: Record output/results for a task

---

## Permissions

### Permission Modes

| Mode | Behavior |
|------|----------|
| **default** | Prompts for potentially dangerous operations |
| **acceptEdits** | Auto-approves file edits, prompts for other operations |
| **bypassPermissions** | Auto-approves everything (use with caution) |
| **plan** | Requires plan approval before implementation |
| **auto** | Autonomous mode with smart defaults |

### Tool-Level Permissions

Configure in `settings.json`:

```json
{
  "permissions": {
    "allow": ["Read", "Grep", "Glob", "Bash(git *)"],
    "deny": ["Bash(rm -rf *)"]
  }
}
```

Pattern matching supports wildcards for Bash commands.

---

## Settings & Configuration

### Settings Files (priority order)

1. **Enterprise** — managed by organization
2. **User** — `~/.claude/settings.json`
3. **User Local** — `~/.claude/settings.local.json`
4. **Project** — `.claude/settings.json` (committed)
5. **Project Local** — `.claude/settings.local.json` (gitignored)

### CLAUDE.md

Project-level instructions loaded into every conversation:

- `CLAUDE.md` in project root — main instructions
- `.claude/CLAUDE.md` — additional instructions
- Parent directories' `CLAUDE.md` — inherited

### Key Settings

- `permissions` — allow/deny tool patterns
- `hooks` — event-driven shell commands
- `mcpServers` — MCP server configurations
- `model` — default model selection
- `theme` — light/dark theme

---

## Git Integration

Claude Code deeply integrates with Git:

- **Status awareness**: Knows current branch, staged changes, recent commits
- **Commit creation**: Drafts messages, stages files, creates commits
- **PR workflow**: Creates PRs with `gh`, writes summaries
- **Branch management**: Creates branches, handles merges
- **Diff analysis**: Understands changes for code review

### Safety Protocols

- Never force-pushes without explicit permission
- Creates new commits rather than amending by default
- Warns about destructive operations
- Respects pre-commit hooks

---

## IDE Integrations

### VS Code

- Claude Code extension available in marketplace
- Inline chat and code suggestions
- Terminal integration

### JetBrains

- Plugin for IntelliJ-based IDEs
- Integrated terminal access

### Web

- Available at claude.ai/code

### Desktop

- Native Mac and Windows applications

---

## Slash Commands

| Command | Description |
|---------|-------------|
| `/help` | Get help with Claude Code |
| `/clear` | Clear conversation history |
| `/compact` | Compress conversation context |
| `/fast` | Toggle fast mode (same model, faster output) |
| `/plan` | Enter plan mode |
| `/review` | Review code changes |
| `/commit` | Create a git commit |
| `/<skill>` | Invoke a custom skill |

---

## Models

### Available Models

| Model | ID | Best For |
|-------|----|----------|
| **Opus 4.6** | `claude-opus-4-6` | Most capable, complex reasoning |
| **Sonnet 4.6** | `claude-sonnet-4-6` | Balanced speed and capability |
| **Haiku 4.5** | `claude-haiku-4-5-20251001` | Fastest, simple tasks |

### Configuration

- Set default in settings: `"model": "sonnet"`
- Override per-skill: `model: haiku` in SKILL.md frontmatter
- Override per-agent: `model` parameter in Agent tool
- Toggle fast mode: `/fast` (uses same model with faster output)

### Effort Levels (Opus 4.6 only)

- `low` — minimal reasoning
- `medium` — balanced
- `high` — thorough
- `max` — exhaustive analysis

---

## Multiple Sessions

You can run multiple Claude Code sessions in the same project simultaneously. Each session is independent with its own context window, but shares the filesystem, git state, and project settings.

### Approaches

| Approach | Isolation Level | Best For |
|----------|----------------|----------|
| **Multiple terminals** | None (shared files) | Quick, low-risk tasks |
| **Git worktrees** (`--worktree`) | Full (separate file tree + branch) | Parallel feature development |
| **Subagents** (Agent tool) | Context only (shared files) | Related parallel tasks in one session |
| **Agent teams** (experimental) | Context only (shared files) | Coordinated multi-agent work |
| **Headless** (`-p`) | Context only (shared files) | One-shot non-interactive tasks |

### Key CLI Flags

- `--worktree <name>` / `-w` — create isolated git worktree
- `--continue` — resume most recent session
- `--resume <name>` — resume named session
- `--fork-session` — fork from existing session (avoids interleaving)
- `-n <name>` — name a session for later resumption
- `-p` / `--print` — headless mode

### Important Notes

- **No file locking**: concurrent sessions editing the same file = last write wins
- **Never resume the same session in two terminals** — use `--fork-session`
- **Worktrees are the safest** pattern for parallel development
- See [detailed guide](features/multiple-sessions.md) for full documentation

---

## Session Management

Every Claude Code conversation runs inside a session identified by a UUID. Sessions can be named, resumed, and forked.

### Key Commands

| Command | Purpose |
|---------|---------|
| `claude -n "name"` | Start a named session |
| `claude --continue` / `-c` | Resume most recent session |
| `claude --resume` / `-r` | Open session picker or resume by name |
| `claude --session-id <uuid>` | Resume by exact UUID |
| `claude --fork-session` | Fork from existing session (use with `--continue`) |
| `/rename name` | Rename current session |
| `/resume` | Open session picker from within a session |

### Session Detection

- **No `CLAUDE_SESSION_ID` env var** is exposed during interactive sessions
- Skills can use `${CLAUDE_SESSION_ID}` substitution in SKILL.md content
- Session data stored at `~/.claude/projects/{project-hash}/{uuid}.jsonl`
- The `/resume` picker shows names, timestamps, message counts, and branches

### Session Picker Controls

`↑`/`↓` navigate, `Enter` select, `P` preview, `R` rename, `/` search, `A` toggle all projects, `B` filter by branch

See [detailed guide](features/session.md) for full documentation
