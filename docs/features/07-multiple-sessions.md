# Multiple Sessions

**Run multiple Claude Code instances in the same project for parallel workflows.**

---

## Overview

You can run multiple Claude Code sessions in the same project directory simultaneously. Each session is independent — it has its own conversation context and history. However, all sessions share the same filesystem, git state, and project configuration, which creates both opportunities and risks.

---

## How Sessions Work

### Session Independence

- Each `claude` invocation creates a new, independent session with a fresh context window.
- Conversation history is stored per-session in `~/.claude/projects/{project}/{sessionId}/`.
- Two concurrent sessions in the same directory do **not** see each other's conversation state.

### Shared State Across Sessions

All sessions in the same directory share:

| Shared Resource | Details |
|----------------|---------|
| **CLAUDE.md** | Project instructions, loaded at session start |
| **Auto memory** | First 200 lines of `MEMORY.md`, loaded automatically |
| **Git state** | Current branch, staged/unstaged changes, commit history |
| **Settings** | `settings.json`, `settings.local.json`, `.mcp.json` |
| **MCP servers** | Loaded from config at session start |
| **Skills** | Available in all sessions, invoked on demand |

### What Does NOT Persist Across Sessions

- Conversation history (each session starts fresh)
- Session-scoped permission approvals
- In-flight subagent state

---

## Ways to Run Multiple Sessions

### 1. Multiple Terminal Tabs (Simple)

Open multiple terminals in the same directory and run `claude` in each:

```bash
# Terminal 1
cd my-project && claude

# Terminal 2
cd my-project && claude
```

**Risk**: Both sessions edit the same files — last write wins. No file locking.

### 2. Git Worktrees (Recommended for Parallel Development)

Each worktree gets its own isolated copy of the repository with a separate branch:

```bash
claude --worktree feature-auth      # Creates worktree + branch worktree-feature-auth
claude --worktree bugfix-123        # Another isolated worktree
claude --worktree                   # Auto-generated worktree name
```

Worktrees are created at `<repo>/.claude/worktrees/<name>`. This is the **safest** pattern for parallel work because each session has its own file tree.

### 3. Subagents (Within a Single Session)

Spawn parallel workers inside one session using the Agent tool:

```
Agent(subagent_type="Explore", prompt="Find all API endpoints")
Agent(subagent_type="general-purpose", prompt="Research authentication patterns")
```

- Each subagent gets its own context window
- Can run in foreground (blocking) or background
- Can optionally use `isolation: "worktree"` for file isolation
- Results report back to the parent session

### 4. Agent Teams (Experimental)

Multiple independent Claude instances coordinated through a shared task list:

```bash
# Requires environment variable
CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1 claude
```

Teammates can communicate via direct messaging and share a task list, but must plan carefully to avoid editing the same files.

### 5. Headless Mode (Non-Interactive)

Run a one-shot prompt alongside an interactive session:

```bash
# Headless — runs prompt and exits
claude -p "Run the test suite and report results"

# Interactive — unaffected by the headless invocation
claude
```

Use `--bare` to skip config auto-discovery for fully isolated headless runs.

---

## Session Management CLI Flags

| Flag | Purpose |
|------|---------|
| `--worktree`, `-w` | Create isolated git worktree |
| `--continue` | Resume most recent session in current directory |
| `--resume` | Resume a specific session by name or ID |
| `--fork-session` | Create new session from existing history (avoids interleaving) |
| `-n, --name` | Name a session for later resumption |
| `-p, --print` | Headless / non-interactive mode |
| `--bare` | Skip config auto-discovery (for isolated headless runs) |
| `--agent` | Run session as a specific custom agent |

---

## Concurrency Concerns

### File Editing Conflicts

- **No built-in file locking** — if two sessions edit the same file, the last write wins.
- Worktrees fully prevent this by giving each session its own file tree.
- Agent teams document this as a known risk: "Avoid file conflicts — two teammates editing the same file leads to overwrites."

### Git Operations

- Git's own locking mechanisms prevent repository corruption from concurrent operations.
- Staged changes are shared across sessions in the same directory.
- Worktrees each have their own branch, preventing branch conflicts.

### Same Session in Multiple Terminals

**Never resume the same session ID in multiple terminals.** Messages get interleaved and the conversation becomes jumbled. Use `--fork-session` instead:

```bash
claude --continue --fork-session  # New session ID, preserves history to fork point
```

---

## Best Practices

1. **Use worktrees for independent features** — each gets isolated files and its own branch.
2. **Use subagents for related parallel tasks** — keeps coordination within one session.
3. **Name your sessions** (`-n`) so you can resume them later.
4. **Avoid editing the same files** across concurrent sessions without worktree isolation.
5. **Use headless mode** for one-shot tasks (tests, linting) that don't need interaction.
6. **Remember to set up each worktree** — you may need to run `npm install` or equivalent in new worktrees.

---

## Related Features

- [Worktrees](worktrees.md) — Git worktree isolation for parallel work
- [Agents & Subagents](agents-vs-skills.md) — Spawning parallel workers within a session
- [Settings](../claude-code-features.md#settings--configuration) — Configuration shared across sessions
- [Memory](../claude-code-features.md#memory-system) — Persistent cross-session knowledge
