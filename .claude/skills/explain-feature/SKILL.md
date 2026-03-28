---
name: explain-feature
description: Explain a specific Claude Code feature in detail. Use when the user asks any question about Claude Code features, capabilities, or how things work — even in casual conversation. Always generate documentation.
argument-hint: [feature-name]
allowed-tools: Read, Write, Grep, Glob, WebSearch, WebFetch, Agent
---

# Explain Claude Code Feature

The user wants to understand the Claude Code feature: **$ARGUMENTS**

## Instructions

1. **Identify the feature** from the argument or from the user's question. Match it against the known Claude Code feature categories below. If the user asked a general question (e.g., "how do hooks work?"), derive the feature name from the topic.
2. **Research the feature** using the Claude Code documentation and any relevant project files.
3. **Always generate a detailed markdown document** saved to `docs/features/<index>-$0.md` (see Output Format for index numbering) with:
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

**IMPORTANT**: You MUST always write the explanation as a markdown file in `docs/features/`, even if the user asked a casual question. Every Claude Code question should result in a saved document.

### File Naming

Documents are numbered to track creation order. Before writing:

1. Use `Glob("docs/features/*.md")` to list existing files.
2. Find the highest existing index prefix (e.g., if `10-auto-dream.md` exists, next index is `11`).
3. Name the new file `<index>-$0.md` (zero-padded to 2 digits, e.g., `11-hooks.md`).

### Steps

1. Determine the next index as described above.
2. Write the detailed markdown document to `docs/features/<index>-$0.md`.
3. Update `docs/claude-code-features.md` if the topic adds new information not already covered.
4. Provide a brief summary to the user with the key points.

This ensures the knowledge base grows in order and is easy to navigate.
