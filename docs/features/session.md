# Session Identification

**Detect, name, list, and manage Claude Code sessions.**

---

## Overview

Every Claude Code conversation runs inside a **session** — an isolated context with its own conversation history, identified by a UUID. Sessions can be named for easy reference, resumed later, forked, and listed. Understanding session management is key when running multiple instances or automating workflows.

---

## Detecting the Current Session

### No Built-in Environment Variable

Claude Code does **not** expose a `CLAUDE_SESSION_ID` environment variable during interactive sessions. However, there are several ways to identify and work with sessions:

### Within Skills

Skills support the `${CLAUDE_SESSION_ID}` substitution variable in their SKILL.md content:

```markdown
Current session: ${CLAUDE_SESSION_ID}
```

This is expanded before Claude sees the skill content.

### Other Available Substitutions in Skills

| Variable | Value |
|----------|-------|
| `${CLAUDE_SESSION_ID}` | Current session UUID |
| `${CLAUDE_MODEL}` | Current model name |
| `${CLAUDE_PROJECT_ROOT}` | Project root directory |
| `${CLAUDE_USERNAME}` | Current OS user |
| `${CLAUDE_SKILL_DIR}` | Directory containing the SKILL.md |

### On Disk

Session data is stored at:

```
~/.claude/projects/{project-path-hash}/{session-uuid}.jsonl
```

You can inspect sessions by listing this directory:

```bash
ls -lt ~/.claude/projects/-Users-wk-Source-my-project/
```

---

## Naming Sessions

Name a session at startup or during use:

```bash
# At startup
claude -n "auth-refactor"
claude --name "feature-payment"

# During a session
/rename auth-refactor
```

Named sessions are easier to find in the resume picker and distinguish when running multiple instances.

---

## Listing Sessions

### Interactive Picker

```bash
claude --resume          # Opens picker for current directory
claude -r                # Short form
/resume                  # From inside a session
```

**Picker controls:**

| Key | Action |
|-----|--------|
| `↑` / `↓` | Navigate sessions |
| `Enter` | Select and resume |
| `P` | Preview session content |
| `R` | Rename session |
| `/` | Search/filter |
| `A` | Toggle current directory vs. all projects |
| `B` | Filter to current git branch |
| `Esc` | Exit |

The picker shows: session name, time elapsed, message count, and git branch.

### Programmatically

There is no `claude sessions list` command. To enumerate sessions on disk:

```bash
ls -lt ~/.claude/projects/-Users-wk-Source-my-project/*.jsonl
```

---

## Resuming Sessions

```bash
claude --continue                    # Resume most recent session
claude -c                            # Short form

claude --resume auth-refactor        # Resume by name
claude -r auth-refactor              # Short form

claude --session-id <uuid>           # Resume by exact UUID
```

### Forking Sessions

To branch off from an existing session without corrupting it:

```bash
claude --continue --fork-session     # New session ID, preserves history to fork point
```

This is essential when you want to explore a different direction without losing the original session's state. **Never resume the same session in two terminals** — use fork instead.

---

## Session Storage

### Directory Structure

```
~/.claude/
├── projects/
│   └── {project-path-hash}/
│       ├── {session-uuid}.jsonl           # Conversation history (JSON Lines)
│       └── {session-uuid}/
│           └── subagents/
│               └── agent-*.jsonl          # Subagent conversations
├── file-history/
│   └── {uuid}/                            # Checkpoint snapshots for undo/rewind
└── tasks/                                 # Shared task list state
```

Session files use **JSON Lines format** (`.jsonl`) — each line is a JSON object representing a message or tool interaction.

---

## CLI Flags Reference

| Flag | Purpose |
|------|---------|
| `-n, --name <name>` | Name a new session |
| `-c, --continue` | Resume most recent session |
| `-r, --resume [name]` | Resume by name or open picker |
| `--session-id <uuid>` | Use a specific session UUID |
| `--fork-session` | Fork from existing session history |
| `--from-pr <number>` | Resume sessions linked to a GitHub PR |
| `--no-session-persistence` | Don't save session (print mode only) |

---

## Status Bar

The session name (if set) appears in the terminal status bar. Customize what's displayed with `/statusline` or configure in settings:

```json
{
  "statusLine": {
    "type": "command",
    "command": "bash ~/.claude/statusline-command.sh"
  }
}
```

---

## Tips and Best Practices

1. **Always name sessions** when running multiple instances: `claude -n "feature-x"`.
2. **Use `--fork-session`** instead of resuming in a second terminal.
3. **Session data is local** — it doesn't sync across machines.
4. **Sessions auto-clean** after 30 days by default.
5. **Use worktrees** (`--worktree`) when you need both session isolation and file isolation.
6. **In hooks**, you can capture session context by inspecting the `.claude/projects/` directory or parsing process metadata.

---

## Related Features

- [Multiple Sessions](multiple-sessions.md) — Running parallel sessions in the same project
- [Worktrees](worktrees.md) — Git worktree isolation for parallel work
- [Skills](../claude-code-features.md#skills) — Using `${CLAUDE_SESSION_ID}` in skill templates
