# Memory System

**Version:** 1.1
**Date:** 2026-03-28
**Updated:** 2026-03-28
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

## Practical Use Cases

### Use Case 1: Teaching Claude Your Toolchain Preferences

**Scenario:** You always use `pnpm` instead of `npm`, but Claude keeps suggesting `npm install`.

**What you do:**
Tell Claude: "Always use pnpm, not npm — we don't use npm in this project."

**What happens:**
Claude saves a feedback memory automatically:
```markdown
---
name: feedback-package-manager
description: Use pnpm not npm for package management
type: feedback
---
Always use pnpm, not npm.
**Why:** Project convention — npm is not used.
**How to apply:** Any time package installation or script running is needed.
```

In every future session, Claude reaches for `pnpm` without being reminded.

---

### Use Case 2: Onboarding Claude to Your Project's External Systems

**Scenario:** Your team tracks bugs in a Linear project called "INFRA" and monitors uptime via a Grafana board. You want Claude to know where to look.

**What you do:**
Tell Claude: "Infrastructure bugs are tracked in Linear project INFRA. The latency dashboard is at grafana.internal/d/api-latency."

**What happens:**
Claude saves two reference memories:
```markdown
---
name: reference-linear-infra
description: Infrastructure bugs tracked in Linear project INFRA
type: reference
---
Infrastructure bugs are tracked in Linear project "INFRA".
```
```markdown
---
name: reference-grafana-latency
description: Latency dashboard at grafana.internal/d/api-latency
type: reference
---
Oncall latency dashboard: grafana.internal/d/api-latency
**How to apply:** Check when editing request-path code.
```

Now when you say "check if this change would affect latency," Claude knows where to look.

---

### Use Case 3: Enforcing Team Standards via CLAUDE.md

**Scenario:** Your team requires all PRs to have tests, use a specific commit message format, and never push directly to `main`.

**What you do:**
Create `.claude/CLAUDE.md` in the repo:
```markdown
## Git Workflow
- Never push directly to `main` — always create a PR
- Commit messages must follow: `type(scope): description` (e.g., `fix(auth): handle expired tokens`)
- Every code change must include a corresponding test

## Testing
- Run `pnpm test` before marking any task complete
- Integration tests use a real database — do not mock it
```

**What happens:**
Every session in this repo — for every team member — Claude follows these rules automatically. No per-session setup needed.

---

### Use Case 4: Auditing Active Instructions with `/memory`

**Scenario:** Claude is behaving unexpectedly and you want to see what instructions it's operating under.

**What you do:**
Type `/memory` in the session.

**What happens:**
A list appears showing every CLAUDE.md and rules file currently loaded — from organization level down to project subdirectory — plus the auto memory folder path. You can click any file to open and edit it, or toggle auto memory on/off.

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

- [Auto Dream](10-auto-dream.md) — automatic memory consolidation between sessions (`/dream`)
- [Settings](settings.md) — `autoMemoryEnabled`, `autoMemoryDirectory` config options
- [Slash Commands](slash-commands.md) — `/memory`, `/init`, `/compact`, `/dream`
- [Hooks](hooks.md) — `InstructionsLoaded` hook to observe which files load at startup
- [Context](context.md) — How memory files interact with the context window

---

## Sources

- [Claude Code Memory Docs](https://code.claude.com/docs/en/memory) — official memory system documentation
- [Stop Repeating Yourself: Give Claude Code a Memory](https://www.producttalk.org/give-claude-code-a-memory/) — practical usage guide
- [Claude Code Memory — Teaching Claude Your Project's DNA](https://medium.com/@luongnv89/claude-code-memory-teaching-claude-your-projects-dna-45c4beca6121) — deep-dive on CLAUDE.md patterns
- [The CLAUDE.md Memory System](https://institute.sfeir.com/en/claude-code/claude-code-memory-system-claude-md/faq/) — SFEIR Institute FAQ
- [Claude Code Project Memory: .claude Files Explained](https://markaicode.com/claude-code-project-memory-claude-files-explained/) — file hierarchy and loading behavior
