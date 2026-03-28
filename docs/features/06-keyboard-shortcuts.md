# Claude Code Keyboard Shortcuts

> Complete reference for all keyboard shortcuts, including scrolling, navigation, editing, and customization.

---

## Scrolling

**Claude Code has no built-in scroll shortcuts.** Use your terminal emulator's native scrollback:

| Terminal | Scroll Up | Scroll Down |
|----------|----------|-------------|
| **macOS Terminal** | `Fn+Up` / `Cmd+Up` | `Fn+Down` / `Cmd+Down` |
| **iTerm2** | `Cmd+Up` / `Page Up` | `Cmd+Down` / `Page Down` |
| **WezTerm** | `Shift+Page Up` | `Shift+Page Down` |
| **Ghostty** | `Shift+Page Up` | `Shift+Page Down` |
| **Kitty** | `Ctrl+Shift+Up` | `Ctrl+Shift+Down` |
| **tmux** | `Ctrl+B [` then arrows | Same |
| **Windows Terminal** | `Ctrl+Shift+Up` | `Ctrl+Shift+Down` |
| **Mouse** | Scroll wheel | Scroll wheel |

---

## General Controls

| Shortcut | Action |
|----------|--------|
| `Enter` | Submit prompt |
| `Ctrl+C` | Cancel current input or generation |
| `Ctrl+D` | Exit Claude Code |
| `Ctrl+F` | Kill all background agents (press twice within 3s to confirm) |
| `Ctrl+G` | Open prompt in default text editor |
| `Ctrl+L` | Clear terminal screen (keeps conversation) |
| `Ctrl+O` | Toggle verbose output |
| `Ctrl+R` | Reverse search command history |
| `Ctrl+T` | Toggle task list visibility |
| `Ctrl+B` | Background running tasks (tmux: press twice) |
| `Esc` + `Esc` | Rewind / summarize to previous point |
| `Shift+Tab` / `Alt+M` | Cycle permission modes |
| `Option+P` / `Alt+P` | Switch models without clearing prompt |
| `Option+T` / `Alt+T` | Toggle extended thinking mode |
| `?` | Show available shortcuts |

---

## Text Editing

| Shortcut | Action |
|----------|--------|
| `Ctrl+K` | Delete to end of line |
| `Ctrl+U` | Delete entire line |
| `Ctrl+Y` | Paste deleted text |
| `Alt+Y` | Cycle paste history (after Ctrl+Y) |
| `Alt+B` | Move cursor back one word |
| `Alt+F` | Move cursor forward one word |
| `Up/Down` | Navigate command history |

**Note**: macOS users must configure Option as Meta in terminal settings for Alt shortcuts.

---

## Multiline Input

| Method | Shortcut |
|--------|----------|
| Quick escape | `\ + Enter` |
| macOS | `Option+Enter` |
| iTerm2/WezTerm/Ghostty/Kitty | `Shift+Enter` |
| Line feed | `Ctrl+J` |
| Paste | Paste directly |

---

## Images & Files

| Shortcut | Action |
|----------|--------|
| `Ctrl+V` / `Cmd+V` | Paste image from clipboard |
| `@` | File path mention (autocomplete) |
| `!` (at start) | Bash mode (run command directly) |
| `/` (at start) | Skill/command menu |

---

## History Search

| Shortcut | Action |
|----------|--------|
| `Up/Down` | Navigate history |
| `Ctrl+R` | Start reverse search |
| `Ctrl+R` (in search) | Cycle through older matches |
| `Tab` / `Esc` (in search) | Accept match, keep editing |
| `Enter` (in search) | Accept and execute |
| `Ctrl+C` (in search) | Cancel search |

---

## Voice Input

| Shortcut | Action |
|----------|--------|
| Hold `Space` | Push-to-talk dictation (when enabled) |

---

## Vim Mode

Enable with `/vim`. Standard vim motions:

| Shortcut | Action |
|----------|--------|
| `Esc` | Enter NORMAL mode |
| `i` / `a` / `o` / `O` | Insert modes |
| `h` / `j` / `k` / `l` | Navigation |
| `dd` / `dw` / `x` | Delete |
| `yy` / `yw` | Yank/copy |

Ctrl shortcuts bypass vim mode and go to keybindings.

---

## Custom Keybindings

Customize via `~/.claude/keybindings.json` or run `/keybindings`:

```json
{
  "bindings": [
    {
      "context": "Chat",
      "bindings": {
        "ctrl+e": "chat:externalEditor",
        "ctrl+u": null
      }
    }
  ]
}
```

### Available Contexts

Chat, Global, Autocomplete, Settings, Confirmation, Tabs, Help, Transcript, HistorySearch, Task, ThemePicker, Attachments, Footer, MessageSelector, DiffDialog, ModelPicker, Select, Plugin

### Common Actions

- `chat:submit` — send message
- `chat:cancel` — cancel input
- `chat:cycleMode` — cycle permission modes
- `chat:undo` — undo last action
- `chat:externalEditor` — open editor
- `chat:stash` — stash current prompt

### Reserved (cannot rebind)

- `Ctrl+C` — interrupt/cancel
- `Ctrl+D` — exit
- `Ctrl+M` — identical to Enter

### Validation

Run `/doctor` to check for keybinding conflicts.

---

## Related Features

- [Tracking Prompts](./tracking-prompts.md) — verbose mode and debug output
- [Status Line](./status-line.md) — always-visible session info
