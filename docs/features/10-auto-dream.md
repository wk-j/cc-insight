# Auto Dream / `/dream`

**Version:** 1.1
**Date:** 2026-03-28
**Updated:** 2026-03-28
**One-line summary:** A memory consolidation system that periodically reviews, deduplicates, and reorganizes Claude Code's auto memory files — analogous to REM sleep.

---

## What It Does and Why It Matters

Over many sessions, auto memory accumulates noise: duplicate entries, contradicted facts, stale file references, and relative dates that become meaningless over time. Auto Dream runs a consolidation pass over your memory files to:

- Merge overlapping entries
- Remove contradicted or outdated facts
- Delete references to files that no longer exist
- Convert relative dates to absolute timestamps
- Keep `MEMORY.md` under the 200-line session startup limit

Without consolidation, memory degrades. Auto Dream is Anthropic's solution to memory drift in long-running projects.

> **Rollout status (March 2026):** Auto Dream is in gradual rollout, controlled by a server-side feature flag (`tengu_onyx_plover`). It may not be available on all accounts yet. The `/dream` slash command may return "Unknown skill" if your account hasn't received it.

---

## Two Modes

### Auto Dream (automatic)
Runs between sessions when a dual-gate trigger condition is met:

- **24 hours** have passed since the last consolidation, AND
- **5 or more sessions** have accumulated since the last consolidation

Both conditions must be true. This prevents consolidation before enough signal has built up, and prevents over-consolidation in rapid-fire sessions.

### `/dream` (manual)
Runs the same consolidation process on demand. Useful before starting intensive work when you want memory to be clean and accurate.

```
/dream
```

You can also invoke it naturally: "consolidate my memory files" or "dream."

---

## The Four Phases

**Phase 1 — Orient**
Reads the current memory directory. Opens `MEMORY.md`, scans topic file list, builds a map of what exists and how it's organized.

**Phase 2 — Gather Signal**
Searches through session transcripts (JSONL files) for: user corrections, explicit memory saves, recurring themes, and important decisions. Reads narrowly — not exhaustively.

**Phase 3 — Consolidate**
- Merges overlapping entries
- Converts relative dates (`"yesterday"`) to absolute timestamps
- Removes contradicted facts
- Removes stale references (deleted files, old debugging solutions)
- Deduplicates

**Phase 4 — Prune and Index**
Updates `MEMORY.md` to accurately reflect the current topic files. Removes stale pointers, adds new ones. Keeps the index under 200 lines so it fits within the session startup load.

---

## What It Can (and Cannot) Modify

| Target | Can Modify? |
|--------|------------|
| `MEMORY.md` and topic files in `memory/` | Yes |
| Session JSONL transcripts | No (read-only) |
| Source code files | No |

Auto Dream only touches memory files. It will never edit your application code.

---

## Configuration

**Toggle via `/memory`**
The `/memory` command includes an "Auto-dream" toggle alongside the Auto Memory toggle.

**Settings file**
```json
{
  "autoMemoryEnabled": true,
  "auto_dream": true
}
```

**Disable auto memory entirely**
```
CLAUDE_CODE_DISABLE_AUTO_MEMORY=1
```
This also disables auto dream.

---

## How to Tell If It Has Run

Auto Dream runs silently — no console notification. Signs it has run:

- `MEMORY.md` becomes shorter and more organized (e.g., 280 lines → 142 lines)
- Relative dates in memory files are now absolute
- Duplicate or contradicted entries are gone
- Stale file references are removed

Check the `memory/` directory modification timestamps to see when the last consolidation occurred.

---

## Practical Use Cases

### Use Case 1: Cleaning Up Before a Major Feature

**Scenario:** You're about to start a large refactor. You've had 20+ sessions on this project and suspect your memory has stale entries from an old auth approach that was removed months ago.

**What you do:**
```
/dream
```

**What happens:**
Auto Dream runs all four phases. In Phase 3 it finds:
- A `project_auth.md` referencing a JWT library that was removed
- Two feedback entries that contradict each other ("use snake_case" vs "use camelCase for API fields")
- A project deadline that was relative ("by end of Q1") now converted to `2026-03-31`

After consolidation, `MEMORY.md` shrinks from 240 lines to 130 lines, the contradictions are resolved (it keeps the more recent one), and the stale auth reference is removed.

Your next session starts with accurate, clean context.

---

### Use Case 2: Returning After a Long Break

**Scenario:** You haven't worked on a project for 6 weeks. Auto Dream hasn't run because the 5-session threshold wasn't met, but the memory has some outdated project-state entries.

**What you do:**
Run `/dream` manually when you return to trigger immediate consolidation before diving back in.

**What happens:**
Phase 2 scans the last few session transcripts. Phase 3 removes entries referencing the old `v1-api` branch (since merged and deleted) and updates project-state memories to reflect the current state. You start the session with accurate context instead of being misled by stale notes.

---

### Use Case 3: Auto Dream Running Between Sessions

**Scenario:** You've been working on a project daily for two weeks — well past the 5-session threshold. Auto Dream fires automatically overnight.

**Before consolidation — `MEMORY.md` (excerpt):**
```
- [project-deadline](project-deadline.md) — release by end of next week
- [project-deadline-2](project-deadline-2.md) — release pushed to end of month
- [feedback-testing](feedback-testing.md) — use real DB in tests
- [feedback-testing-old](feedback-testing-old.md) — mocking is OK for unit tests
```

**After auto dream:**
```
- [project-deadline](project-deadline.md) — release deadline: 2026-04-15 (updated)
- [feedback-testing](feedback-testing.md) — always use real DB; no mocks (consolidated)
```

Duplicates merged, contradiction resolved in favor of the more recent entry, relative date converted to absolute.

---

### Use Case 4: Verifying Auto Dream Ran

**Scenario:** You want to confirm auto dream cleaned up memory after an overnight session gap.

**What you do:**
```bash
ls -la ~/.claude/projects/<project>/memory/
```

**What happens:**
You see recently modified timestamps on `MEMORY.md` and topic files. The line count of `MEMORY.md` is lower than before. Stale topic files are gone from the directory.

---

## Tips

- Run `/dream` manually before starting a major feature or after a long break to ensure memory is clean.
- If `/dream` returns "Unknown skill," your account hasn't received the rollout yet. You can still ask Claude in natural language to "consolidate my memory files."
- Auto Dream respects the 200-line `MEMORY.md` limit — if your index is growing too large, auto dream will prune it back.
- The feature is not a replacement for curating your own CLAUDE.md — it only works on auto memory files.

---

## Related Features

- [Memory System](09-memory.md) — auto memory architecture, CLAUDE.md, and the full memory system
- [Slash Commands](slash-commands.md) — `/dream`, `/memory`, `/compact`
- [Settings](settings.md) — `autoMemoryEnabled`, `auto_dream` config options

---

## Sources

- [Claude Code Dreams: Anthropic's New Memory Feature](https://claudefa.st/blog/guide/mechanics/auto-dream) — mechanics and phase breakdown
- [Claude Code Dream & Auto Dream: Automatic Memory Consolidation](https://institute.sfeir.com/en/articles/claude-code-dream-auto-dream-memory-consolidation/) — SFEIR Institute deep-dive
- [Anthropic tests 'auto dream' to clean up Claude Code's memory](https://tessl.io/blog/anthropic-tests-auto-dream-to-clean-up-claudes-memory/) — rollout and feature flag details
- [Does Claude Code Need Sleep? Inside the Unreleased Auto-dream Feature](https://dev.to/akari_iku/does-claude-code-need-sleep-inside-the-unreleased-auto-dream-feature-2n7m) — DEV Community analysis
- [How I'm Using Claude Code /dream & Auto Dream](https://medium.com/@joe.njenga/how-im-using-new-claude-code-dream-auto-dream-to-never-lose-memory-again-ba0575f2881a) — practical usage walkthrough
- [A Hidden /dream Command and the Tools That Make Persistence Invisible](https://claudescorner.substack.com/p/a-hidden-dream-command-and-the-tools) — community discovery write-up
