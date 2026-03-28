# Tracking What Data Is Sent to Claude's Server

> Multiple ways to inspect the actual prompts, tool calls, and responses flowing between Claude Code and the API.

---

## Quick Reference

| Method | What You See | When to Use |
|--------|-------------|-------------|
| `--verbose` / `Ctrl+O` | Full turn-by-turn output, tool details | Quick inspection during a session |
| `--debug "api"` | Internal API operations | Deep debugging |
| `/debug` | AI-analyzed session log | Something feels wrong mid-session |
| Session transcripts (`.jsonl`) | Complete conversation history | Post-session review |
| `/context` | What's in the context window | Context usage investigation |
| `/export` | Full conversation as plain text | Sharing or archiving |
| `/cost` | Token usage stats | Cost tracking |
| OpenTelemetry | Structured logs/metrics | Monitoring at scale |

---

## 1. Verbose Mode

### Start with verbose

```bash
claude --verbose
```

### Toggle during session

Press **`Ctrl+O`** to turn verbose output on/off without restarting.

Shows:
- Detailed tool usage and execution traces
- Expanded MCP read/search calls (normally collapsed)
- Full turn-by-turn output

---

## 2. Debug Mode

```bash
claude --debug "api,hooks"
```

- Enables debug logging with optional category filtering
- Categories: `api`, `hooks`, `mcp`, `file`, `statsig`, etc.
- Exclude categories with `!`: `--debug "!statsig,!file"`
- Shows internal harness operations and API interactions

---

## 3. Session Transcripts

Every session is saved as a JSONL file containing the complete conversation.

### Location

```
~/.claude/projects/<encoded-cwd>/<session-id>.jsonl
```

The path encoding replaces non-alphanumeric characters with hyphens:
`/Users/wk/Source/cc-insight` → `-Users-wk-Source-cc-insight`

### What's inside

- User prompts
- Claude's responses
- System messages
- Tool calls and results
- File edits and contents
- Command execution results
- Session metadata

### Reading transcripts

```bash
# List sessions for this project
ls ~/.claude/projects/-Users-wk-Source-cc-insight/

# Pretty-print a session
cat ~/.claude/projects/-Users-wk-Source-cc-insight/<session-id>.jsonl | jq .

# Search across all sessions
grep "search term" ~/.claude/projects/*/*.jsonl
```

### Global history index

```
~/.claude/history.jsonl
```

Contains every prompt across all projects with timestamps, project paths, and session IDs.

### Tools for reading transcripts

- **[claude-code-log](https://github.com/daaain/claude-code-log)** — converts JSONL to readable HTML
- **[claude-code-transcripts](https://github.com/simonw/claude-code-transcripts)** — publish transcripts to GitHub

---

## 4. Built-in Commands

| Command | What It Shows |
|---------|--------------|
| `/debug [description]` | AI analyzes your session's debug log to find issues |
| `/context` | Visualizes context window usage with optimization tips |
| `/cost` | Token usage statistics for the session |
| `/export` | Exports full conversation as plain text |
| `/diff` | Interactive diff viewer showing per-turn changes |
| `Esc` + `Esc` | Rewind menu — inspect conversation state at any point |

---

## 5. OpenTelemetry (Structured Monitoring)

For comprehensive, structured logging:

```bash
# Enable telemetry
export CLAUDE_CODE_ENABLE_TELEMETRY=1

# Log to console (quick debugging)
export OTEL_METRICS_EXPORTER=console
export OTEL_LOGS_EXPORTER=console

# Or send to OTLP backend (Datadog, New Relic, Honeycomb, etc.)
export OTEL_EXPORTER_OTLP_PROTOCOL=grpc
export OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4317

# Enable prompt content logging (disabled by default for security)
export OTEL_LOG_USER_PROMPTS=1

# Log tool/MCP server names
export OTEL_LOG_TOOL_DETAILS=1

# Export intervals
export OTEL_METRIC_EXPORT_INTERVAL=10000   # 10 seconds
export OTEL_LOGS_EXPORT_INTERVAL=5000      # 5 seconds
```

**Key variables:**
- `OTEL_LOG_USER_PROMPTS=1` — logs actual user prompt text (off by default)
- `OTEL_LOG_TOOL_DETAILS=1` — logs MCP server/tool names and skill names

---

## 6. Hooks for Custom Logging

Set up hooks in `settings.json` to intercept events and log them:

```json
{
  "hooks": {
    "UserPromptSubmit": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "echo \"$(date): prompt submitted\" >> ~/claude-log.txt"
          }
        ]
      }
    ],
    "PreToolUse": [
      {
        "hooks": [
          {
            "type": "http",
            "url": "http://localhost:8080/log"
          }
        ]
      }
    ]
  }
}
```

Hook types: `command` (shell), `http` (webhook)

---

## Recommended Workflow

1. **During a session**: Press `Ctrl+O` for verbose, use `/context` and `/cost`
2. **Something wrong?**: Run `/debug the model keeps ignoring X`
3. **After a session**: Read the `.jsonl` transcript file
4. **At scale**: Set up OpenTelemetry with `OTEL_LOG_USER_PROMPTS=1`

All session data stays local on your machine unless you configure OTel exporters to send it elsewhere.

---

## Related Features

- [Status Line](./status-line.md) — real-time session info display
- [Plugins](./plugins.md) — hooks and MCP servers for monitoring
