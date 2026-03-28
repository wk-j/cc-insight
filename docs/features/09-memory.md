# Memory System

**One-line summary:** Claude Code's persistent, file-based memory system that retains context across conversations.

---

## What It Does and Why It Matters

Claude Code has two complementary memory mechanisms that survive across sessions:

1. **Auto Memory** — Claude autonomously writes and recalls information it learns from your corrections, preferences, and patterns.
2. **CLAUDE.md** — Human-authored instruction files that define rules, architecture, and workflows Claude should follow.

Without memory, every session starts from scratch. With it, Claude remembers that you prefer `pnpm` over `npm`, how your project's CI works, or that you want concise responses — without you having to repeat yourself.

---

## Auto Memory

### Storage Location

```
~/.claude/projects/<project-path>/memory/
├── MEMORY.md          # Index, loaded every session (first 200 lines / 25KB)
├── user_role.md       # Who the user is
├── feedback_testing.md
└── project_auth.md
```

- The path is derived from the working directory's git root.
- All worktrees in the same repo share one memory directory.
- Machine-local only — not synced to cloud or other machines.
- Can be customized via the `autoMemoryDirectory` setting (user or local settings only, not project settings).

### How It Works

- **Reading:** `MEMORY.md` is loaded at every session start (up to 200 lines / 25KB). Individual topic files are loaded on-demand.
- **Writing:** Claude decides what's worth saving based on future usefulness. You'll see "Writing memory" or "Recalled memory" messages during a session.
- **Indexing:** `MEMORY.md` is a concise index — one line per memory file. Detailed content lives in separate topic files.
- **Survives `/compact`:** Auto memory files are on disk, not in conversation context, so compaction doesn't erase them.

### Memory File Format

Each memory file uses frontmatter:

```markdown
---
name: feedback-testing
description: User wants real DB integration tests, not mocks — avoids mock/prod drift
type: feedback
---

Do not mock the database in tests.

**Why:** A prior incident where mock tests passed but a prod migration failed.
**How to apply:** Use real DB connections in all test scenarios, even unit-style tests.
```

### Memory Types

| Type | Purpose | When Claude Saves |
|------|---------|------------------|
| **user** | Role, expertise, preferences | When user describes themselves or their background |
| **feedback** | Approach guidance (do/don't) | After corrections OR confirmed non-obvious choices |
| **project** | Goals, deadlines, decisions | When work context, motivations, or timelines are shared |
| **reference** | Pointers to external systems | When user names an external resource (Jira board, Grafana URL, etc.) |

### Enabling / Disabling

- Auto memory is **on by default** (requires Claude Code v2.1.59+).
- Toggle with `/memory` slash command.
- Disable via `autoMemoryEnabled: false` in `settings.json`.
- Disable via environment variable: `CLAUDE_CODE_DISABLE_AUTO_MEMORY=1`.

---

## The `/memory` Slash Command

`/memory` opens a memory management interface that lets you:

- **List** all CLAUDE.md files and rules files currently loaded in the session.
- **Toggle** auto memory on or off.
- **Open** the auto memory folder directly.
- **Edit** any memory file by selecting it.

Use `/memory` to audit what Claude knows about your project, remove stale memories, or verify what instructions are in scope.

---

## CLAUDE.md Files

CLAUDE.md is a human-authored markdown file that provides persistent instructions. Unlike auto memory, you write it — and it's loaded in full every session.

### Locations (in precedence order, most specific wins)

| Scope | Location | Shared Via |
|-------|----------|------------|
| Organization | `/Library/Application Support/ClaudeCode/CLAUDE.md` (macOS) | System-wide |
| User | `~/.claude/CLAUDE.md` | Personal, all projects |
| Project | `./CLAUDE.md` or `./.claude/CLAUDE.md` | Source control |
| Subdirectory | `./src/CLAUDE.md` | Source control (lazy-loaded) |

- CLAUDE.md files **walk up the directory tree** — all parent CLAUDE.md files load, from root down to working directory.
- Subdirectory CLAUDE.md files load lazily when Claude reads files in those directories.
- Use `/init` to generate an initial CLAUDE.md from your codebase.

### `.claude/rules/` Directory

Split large CLAUDE.md files into topic-specific rule files:

```
.claude/rules/
├── testing.md
├── api-conventions.md
└── security.md
```

Rules files are loaded via `/memory` and support symlinks for sharing across projects.

---

## Auto Memory vs. CLAUDE.md

| Aspect | Auto Memory | CLAUDE.md |
|--------|-------------|-----------|
| **Author** | Claude | You |
| **Content** | Learned patterns, preferences | Explicit instructions and rules |
| **Load at startup** | First 200 lines / 25KB of MEMORY.md | Full content |
| **Survives `/compact`** | Yes (on disk) | Yes (re-read from disk) |
| **Shared with team** | No (machine-local) | Yes (if checked into source control) |
| **Managed via** | `/memory` | Edit the file directly or via `/memory` |

**Rule of thumb:** CLAUDE.md for project standards and workflows you'd put in a README. Auto memory for the things Claude learns from working with *you specifically*.

---

## Practical Tips

- Keep `MEMORY.md` under 200 lines — content beyond that won't load.
- Keep individual CLAUDE.md files concise (target <200 lines) for better adherence.
- Use `@path/to/file` imports in CLAUDE.md to pull in external content without bloating the file.
- When reviewing a new project, check `/memory` to see what instructions are active.
- Auto memory stores facts, not code. Don't ask Claude to "remember this function" — it won't save code snippets.
- If Claude saves something incorrect, tell it to forget. It will update or remove the memory file.

---

## Related Features

- [Auto Dream](auto-dream.md) — automatic memory consolidation between sessions (`/dream`)
- [Settings](settings.md) — `autoMemoryEnabled`, `autoMemoryDirectory` config options
- [Slash Commands](slash-commands.md) — `/memory`, `/init`, `/compact`, `/dream`
- [Hooks](hooks.md) — `InstructionsLoaded` hook to observe which files load at startup
- [Context](context.md) — How memory files interact with the context window
