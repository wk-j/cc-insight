# Claude Code Plugins

> Shareable, self-contained packages that extend Claude Code with skills, agents, hooks, MCP servers, and more.

---

## What is a Plugin?

A **plugin** is a directory that bundles multiple Claude Code components into a single distributable package. Think of it as a portable extension pack — instead of manually copying skills, hooks, and settings across projects, you package them into a plugin that anyone can install.

**Key feature**: Plugins use **namespacing** to prevent conflicts. A skill `hello` in plugin `my-plugin` becomes `/my-plugin:hello`.

---

## Plugin vs Standalone Configuration

| Approach | Skill invocation | Best for |
|----------|-----------------|----------|
| **Standalone** (`.claude/skills/`) | `/hello` | Personal workflows, project-specific, quick experiments |
| **Plugin** | `/my-plugin:hello` | Team sharing, cross-project reuse, community distribution |

---

## What Can a Plugin Contain?

A plugin can bundle any combination of:

| Component | Location | Purpose |
|-----------|----------|---------|
| **Skills** | `skills/<name>/SKILL.md` | Reusable prompt templates |
| **Agents** | `agents/<name>.md` | Specialized subagent definitions |
| **Hooks** | `hooks/hooks.json` | Event-driven automation |
| **MCP Servers** | `.mcp.json` | External tool integrations |
| **LSP Servers** | `.lsp.json` | Code intelligence (diagnostics, go-to-def) |
| **Settings** | `settings.json` | Default configuration (e.g., activate an agent) |
| **Manifest** | `.claude-plugin/plugin.json` | Plugin metadata (optional, auto-discovered) |

---

## Directory Structure

```
my-plugin/
├── .claude-plugin/              # Metadata (optional)
│   └── plugin.json                # Name, version, description, author
├── skills/                      # Skills
│   ├── code-review/
│   │   └── SKILL.md
│   └── deploy/
│       ├── SKILL.md
│       └── scripts/
├── agents/                      # Custom agents
│   └── security-reviewer.md
├── hooks/                       # Event handlers
│   └── hooks.json
├── scripts/                     # Utility scripts used by hooks
│   └── format-code.sh
├── .mcp.json                    # MCP server definitions
├── .lsp.json                    # LSP server configurations
├── settings.json                # Default settings
└── README.md
```

**Important**: Only `plugin.json` goes inside `.claude-plugin/`. Everything else lives at the plugin root.

---

## Plugin Manifest

`.claude-plugin/plugin.json` — optional but recommended for distribution:

```json
{
  "name": "my-plugin",
  "description": "What this plugin does",
  "version": "1.0.0",
  "author": {
    "name": "Your Name"
  },
  "homepage": "https://docs.example.com",
  "repository": "https://github.com/author/plugin",
  "license": "MIT"
}
```

---

## Installation & Management

### Install

```bash
# Install to user scope (available in all projects)
claude plugin install formatter@my-marketplace

# Install to project scope (shared with team via git)
claude plugin install formatter@my-marketplace --scope project

# Install to local scope (gitignored, project-specific)
claude plugin install formatter@my-marketplace --scope local
```

### Installation Scopes

| Scope | Settings file | Shared via git? |
|-------|---------------|-----------------|
| `user` | `~/.claude/settings.json` | No |
| `project` | `.claude/settings.json` | Yes |
| `local` | `.claude/settings.local.json` | No |
| `managed` | Managed settings (read-only) | Org-controlled |

### Other Commands

```bash
claude plugin enable <plugin> --scope <scope>
claude plugin disable <plugin> --scope <scope>
claude plugin update <plugin> --scope <scope>
claude plugin uninstall <plugin> --scope <scope> [--keep-data]
claude plugin validate   # Validate plugin structure
```

### Local Development

```bash
# Test a plugin without installing
claude --plugin-dir ./my-plugin

# Load multiple plugins
claude --plugin-dir ./plugin-one --plugin-dir ./plugin-two
```

---

## Plugin Components in Detail

### Hooks in Plugins

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [
          {
            "type": "command",
            "command": "${CLAUDE_PLUGIN_ROOT}/scripts/format-code.sh"
          }
        ]
      }
    ]
  }
}
```

### MCP Servers in Plugins

```json
{
  "mcpServers": {
    "plugin-database": {
      "command": "${CLAUDE_PLUGIN_ROOT}/servers/db-server",
      "args": ["--config", "${CLAUDE_PLUGIN_ROOT}/config.json"]
    }
  }
}
```

### Environment Variables

| Variable | Description |
|----------|-------------|
| `${CLAUDE_PLUGIN_ROOT}` | Absolute path to the plugin directory |
| `${CLAUDE_PLUGIN_DATA}` | Plugin's persistent data directory |

---

## Creating a Plugin from Scratch

```bash
# 1. Create structure
mkdir -p my-plugin/.claude-plugin
mkdir -p my-plugin/skills/greet

# 2. Create manifest
cat > my-plugin/.claude-plugin/plugin.json << 'EOF'
{
  "name": "my-plugin",
  "description": "A greeting plugin",
  "version": "1.0.0",
  "author": { "name": "Your Name" }
}
EOF

# 3. Add a skill
cat > my-plugin/skills/greet/SKILL.md << 'EOF'
---
description: Greet the user warmly
---
Greet the user named "$ARGUMENTS" and ask how you can help.
EOF

# 4. Test it
claude --plugin-dir ./my-plugin
# Then type: /my-plugin:greet Alice
```

---

## Example: Security Review Plugin

```
security-reviewer/
├── .claude-plugin/
│   └── plugin.json
├── agents/
│   ├── security-reviewer.md       # Reviews code for vulnerabilities
│   └── vulnerability-scanner.md   # Scans dependencies
├── skills/
│   ├── dependency-audit/
│   │   └── SKILL.md               # /security-reviewer:dependency-audit
│   └── code-security-scan/
│       └── SKILL.md               # /security-reviewer:code-security-scan
├── hooks/
│   └── hooks.json                 # Auto-scan on code changes
└── settings.json                  # Activate security-reviewer agent by default
```

---

## Relationship to Other Features

| Feature | Standalone | In a Plugin |
|---------|-----------|-------------|
| **Skills** | `.claude/skills/` → `/skill-name` | `plugin/skills/` → `/plugin:skill-name` |
| **Agents** | `.claude/agents/` | `plugin/agents/` |
| **Hooks** | `settings.json` → `hooks` | `plugin/hooks/hooks.json` |
| **MCP** | `settings.json` → `mcpServers` | `plugin/.mcp.json` |
| **LSP** | `settings.json` → `lspServers` | `plugin/.lsp.json` |

Plugins **package** these features together — they don't replace them. You can mix standalone config with installed plugins.

---

## Related Features

- [Skills](./agents-vs-skills.md) — the most common plugin component
- [Agents & Subagents](../claude-code-features.md#agents--subagents)
- [Hooks](../claude-code-features.md#hooks)
- [MCP Servers](../claude-code-features.md#mcp-servers)
