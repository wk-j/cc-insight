# Claude Code Status Line

> A customizable bar at the bottom of Claude Code that displays real-time session information.

---

## How It Works

1. Claude Code runs your script
2. Pipes **JSON session data** to stdin
3. Displays whatever your script prints to stdout

Updates happen on every API call, user input, context window change, and rate limit update.

---

## Configuration

### Quick Setup

```
/statusline show model name and context percentage with a progress bar
```

### Manual Setup

In `~/.claude/settings.json`:

```json
{
  "statusLine": {
    "type": "command",
    "command": "bash /path/to/statusline.sh"
  }
}
```

Or inline with jq:

```json
{
  "statusLine": {
    "type": "command",
    "command": "jq -r '[\\(.model.display_name)] \\(.context_window.used_percentage // 0)% context'"
  }
}
```

### Disable

Run `/statusline delete` or remove the `statusLine` field from settings.

---

## Available Data Fields

The full JSON object piped to your script via stdin:

### Model Information

| Field | Description | Example |
|-------|-------------|---------|
| `model.id` | Model identifier | `"claude-opus-4-6"` |
| `model.display_name` | Display name | `"Opus"` |

### Working Directory

| Field | Description |
|-------|-------------|
| `cwd` | Current working directory |
| `workspace.current_dir` | Current working directory (preferred) |
| `workspace.project_dir` | Directory where Claude Code was launched |

### Cost & Duration

| Field | Description |
|-------|-------------|
| `cost.total_cost_usd` | Total session cost in USD |
| `cost.total_duration_ms` | Total elapsed time (ms) |
| `cost.total_api_duration_ms` | Time waiting for API responses (ms) |
| `cost.total_lines_added` | Lines of code added |
| `cost.total_lines_removed` | Lines of code removed |

### Context Window

| Field | Description |
|-------|-------------|
| `context_window.total_input_tokens` | Cumulative input tokens across session |
| `context_window.total_output_tokens` | Cumulative output tokens across session |
| `context_window.context_window_size` | Max context size (200k default, 1M for extended) |
| `context_window.used_percentage` | Pre-calculated % of context used |
| `context_window.remaining_percentage` | Pre-calculated % of context remaining |
| `context_window.current_usage` | Token counts from most recent API call (null before first call) |
| `exceeds_200k_tokens` | Whether tokens exceed 200k |

#### Current Usage (nested under `context_window.current_usage`)

| Field | Description |
|-------|-------------|
| `input_tokens` | Input tokens in current context |
| `output_tokens` | Output tokens generated |
| `cache_creation_input_tokens` | Tokens written to cache |
| `cache_read_input_tokens` | Tokens read from cache |

**Note**: `used_percentage` is calculated from input tokens only: `input_tokens + cache_creation_input_tokens + cache_read_input_tokens`. It does **not** include `output_tokens`.

### Rate Limits

| Field | Description |
|-------|-------------|
| `rate_limits.five_hour.used_percentage` | % of 5-hour rate limit consumed (0-100) |
| `rate_limits.seven_day.used_percentage` | % of 7-day rate limit consumed (0-100) |
| `rate_limits.five_hour.resets_at` | Unix epoch when 5-hour limit resets |
| `rate_limits.seven_day.resets_at` | Unix epoch when 7-day limit resets |

### Session

| Field | Description |
|-------|-------------|
| `session_id` | Unique session identifier |
| `transcript_path` | Path to session transcript (JSONL format) |

---

## Example Scripts

### Basic: Model + Context %

```bash
#!/bin/bash
jq -r '["\(.model.display_name)] \(.context_window.used_percentage // 0)% context'
```

### Progress Bar

```bash
#!/bin/bash
read -r INPUT
MODEL=$(echo "$INPUT" | jq -r '.model.display_name // "?"')
PCT=$(echo "$INPUT" | jq -r '.context_window.used_percentage // 0' | cut -d. -f1)
FILLED=$((PCT / 10))
EMPTY=$((10 - FILLED))
BAR=$(printf '█%.0s' $(seq 1 $FILLED 2>/dev/null))$(printf '░%.0s' $(seq 1 $EMPTY 2>/dev/null))
echo "[$MODEL] $BAR $PCT%"
```

### Cost + Duration

```bash
#!/bin/bash
read -r INPUT
COST=$(echo "$INPUT" | jq -r '.cost.total_cost_usd // 0')
DURATION_MS=$(echo "$INPUT" | jq -r '.cost.total_duration_ms // 0')
MINS=$((DURATION_MS / 60000))
SECS=$(( (DURATION_MS % 60000) / 1000 ))
printf "\$%.4f | %dm%ds" "$COST" "$MINS" "$SECS"
```

### Multi-line (Model + Context + Cost)

```bash
#!/bin/bash
read -r INPUT
MODEL=$(echo "$INPUT" | jq -r '.model.display_name // "?"')
PCT=$(echo "$INPUT" | jq -r '.context_window.used_percentage // 0' | cut -d. -f1)
COST=$(echo "$INPUT" | jq -r '.cost.total_cost_usd // 0')
echo "[$MODEL] Context: $PCT%"
printf "Cost: \$%.4f" "$COST"
```

---

## Animation

**Yes, you can animate the status line.** Since the command re-executes on every event (API response, user input, mode change), you can maintain state between invocations to cycle through animation frames.

### How It Works

- Updates are **event-driven**, not timer-based — the command runs whenever Claude acts or the user types
- Updates are **debounced at 300ms** — rapid changes batch together
- If a new update triggers while the script is still running, the in-flight execution is **cancelled**
- The status line **hides** during autocomplete, help menu, and permission prompts

### Spinner Example

```bash
#!/bin/bash
input=$(cat)

# Maintain frame state in a file
STATE_FILE="/tmp/claude-statusline-frame"
FRAME=$(cat "$STATE_FILE" 2>/dev/null || echo "0")
FRAME=$(( (FRAME + 1) % 4 ))
echo "$FRAME" > "$STATE_FILE"

# Cycle through spinner frames
FRAMES=("⠋" "⠙" "⠹" "⠸")
SPINNER="${FRAMES[$FRAME]}"

MODEL=$(echo "$input" | jq -r '.model.display_name // "?"')
PCT=$(echo "$input" | jq -r '.context_window.used_percentage // 0' | cut -d. -f1)
echo "$SPINNER [$MODEL] $PCT% context"
```

### Cycling Status Messages

```bash
#!/bin/bash
input=$(cat)

STATE_FILE="/tmp/claude-statusline-cycle"
CYCLE=$(cat "$STATE_FILE" 2>/dev/null || echo "0")
CYCLE=$(( (CYCLE + 1) % 3 ))
echo "$CYCLE" > "$STATE_FILE"

MODEL=$(echo "$input" | jq -r '.model.display_name // "?"')
PCT=$(echo "$input" | jq -r '.context_window.used_percentage // 0' | cut -d. -f1)
COST=$(echo "$input" | jq -r '.cost.total_cost_usd // 0')

case $CYCLE in
    0) echo "[$MODEL] Context: $PCT%" ;;
    1) printf "[$MODEL] Cost: \$%.4f\n" "$COST" ;;
    2) echo "[$MODEL] $(date +%H:%M:%S)" ;;
esac
```

### Limitations

- **Not true real-time animation** — only updates on Claude events, not on a timer
- **No continuous spinner** during idle periods — the command won't re-execute until the next event
- **Keep scripts fast** — slow scripts get cancelled if a new update arrives within 300ms
- Animation is most visible during active conversations when events fire frequently

---

## Tips

- **Test with mock input**: `echo '{"model":{"display_name":"Opus"},"context_window":{"used_percentage":25}}' | ./statusline.sh`
- **Keep output short** — the bar has limited width
- **Cache slow operations** — the script runs frequently; expensive commands like `git status` can cause lag
- **Handle nulls** — use `// 0` in jq for fallback defaults; `current_usage` is null before the first API call
- **ANSI colors supported** — use `\033[32m` etc. for colored output
- **OSC 8 hyperlinks** — clickable links work in iTerm2, Kitty, WezTerm (not Terminal.app)
- **Emoji supported** — feel free to use emoji in output

---

## Related Features

- [Settings & Configuration](../claude-code-features.md#settings--configuration)
- [Models](../claude-code-features.md#models)
