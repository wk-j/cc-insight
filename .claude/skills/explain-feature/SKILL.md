---
name: explain-feature
description: Explain a specific Claude Code feature in detail. Use when the user asks to understand, learn about, or get documentation on a Claude Code feature.
argument-hint: [feature-name]
allowed-tools: Read, Grep, Glob, WebSearch, WebFetch, Agent
---

# Explain Claude Code Feature

The user wants to understand the Claude Code feature: **$ARGUMENTS**

## Instructions

1. **Identify the feature** from the argument. Match it against the known Claude Code feature categories below.
2. **Research the feature** using the Claude Code documentation and any relevant project files.
3. **Generate a detailed markdown document** saved to `docs/features/$0.md` with:
   - Feature name and one-line summary
   - What it does and why it matters
   - How to use it (syntax, commands, configuration)
   - Practical examples
   - Tips and best practices
   - Related features

## Known Feature Categories

- **tools**: Built-in tools (Read, Edit, Write, Bash, Grep, Glob, Agent, etc.)
- **skills**: Custom skills in `.claude/skills/` — creation, invocation, frontmatter
- **hooks**: Event-driven shell commands (PreToolUse, PostToolUse, Notification, etc.)
- **mcp**: Model Context Protocol servers — configuration and usage
- **memory**: Persistent memory system in `.claude/projects/`
- **permissions**: Permission modes (default, acceptEdits, bypassPermissions, plan, auto)
- **agents**: Subagent system (Explore, Plan, general-purpose, custom agents)
- **plans**: Plan mode for designing implementation strategies
- **tasks**: Task management (TaskCreate, TaskUpdate, TaskList)
- **context**: Context management, compression, and window optimization
- **git**: Git integration (commits, PRs, branches, status)
- **settings**: Configuration via settings.json, settings.local.json, CLAUDE.md
- **keybindings**: Keyboard shortcut customization
- **ide**: IDE integrations (VS Code, JetBrains)
- **slash-commands**: Built-in slash commands (/help, /clear, /compact, /fast, etc.)
- **worktrees**: Git worktree isolation for parallel work
- **crons**: Scheduled remote agents / triggers
- **models**: Model selection and configuration (Opus, Sonnet, Haiku)

## Output Format

Write the explanation as a well-structured markdown file at `docs/features/$0.md`.

After writing the file, provide a brief summary to the user with the key points.
