# Can Plugins Create UI in Claude Code?

> Short answer: **No custom UI elements.** Plugins are text-based and tool-oriented. The only visual customization is the status line.

---

## What IS Possible

### Status Line (only UI customization)

The status line at the bottom of Claude Code is the **only built-in UI** plugins can influence:

- Runs a shell script that prints text to stdout
- Supports **ANSI escape codes** for colors
- Supports **OSC 8 hyperlinks** (clickable text in supported terminals)
- Supports **multi-line output**
- Receives JSON session data (model, context, cost, rate limits)

```bash
# Example: colored output
echo -e "\033[32m● Online\033[0m | \033[33mContext: 45%\033[0m"
```

### Skills & Commands (text output)

- Plugin skills print text responses via Claude
- Invoked as `/plugin-name:skill-name`
- Output is plain text — no rich formatting

### Hook-Based Events

- Plugins can respond to events (`PreToolUse`, `PostToolUse`, `Notification`, `Stop`)
- Can trigger external scripts, send notifications to other systems
- Cannot create in-app UI elements

---

## What ISN'T Possible

| Feature | Supported? |
|---------|-----------|
| Custom buttons or forms | No |
| Interactive dialogs or prompts | No |
| Panels or sidebars | No |
| Custom widgets | No |
| Rich text / HTML / markdown rendering | No |
| Custom notification UI | No |
| Progress bars (beyond status line text) | No |
| IDE panel extensions (VS Code/JetBrains) | Not documented |

---

## Why?

Claude Code's plugin architecture is intentionally **minimal and text-based**. It's designed around:

- **Tools**: Functions Claude can call (Read, Write, Bash, etc.)
- **Skills**: Prompt templates that guide Claude's behavior
- **Hooks**: Shell commands triggered by events
- **MCP/LSP servers**: External integrations via protocol

None of these mechanisms include a rendering layer for custom UI.

---

## Alternatives for Custom UI

If you need a visual interface:

| Approach | How |
|----------|-----|
| **Separate web app** | Build a frontend that calls Claude via the Claude API |
| **VS Code extension** | Build a native VS Code extension with webview panels (separate from Claude Code plugin system) |
| **Terminal UI (TUI)** | Build a standalone TUI app (e.g., with Ink, Blessed, Textual) that orchestrates Claude Code via CLI |
| **Status line tricks** | Use ANSI colors, Unicode characters, and multi-line output for minimal visual feedback |

---

## Status Line as "UI"

The status line is the closest thing to plugin UI. Creative use of ANSI and Unicode can achieve:

```
┌─────────────────────────────────┐
│ [Opus] ████████░░ 80% | $0.42  │  ← model, context bar, cost
│ 🔀 feature/auth (+3 ~2)       │  ← git branch, file counts
└─────────────────────────────────┘
```

But this is still just styled text — no interactivity, no click handlers, no input fields.

---

## Related Features

- [Status Line](./status-line.md) — the only visual customization available
- [Plugins](./plugins.md) — what plugins can contain
- [Skills](./agents-vs-skills.md) — text-based skill output
