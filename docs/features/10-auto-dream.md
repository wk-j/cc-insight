# Auto Dream / `/dream`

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

## Tips

- Run `/dream` manually before starting a major feature or after a long break to ensure memory is clean.
- If `/dream` returns "Unknown skill," your account hasn't received the rollout yet. You can still ask Claude in natural language to "consolidate my memory files."
- Auto Dream respects the 200-line `MEMORY.md` limit — if your index is growing too large, auto dream will prune it back.
- The feature is not a replacement for curating your own CLAUDE.md — it only works on auto memory files.

---

## Related Features

- [Memory System](memory.md) — auto memory architecture, CLAUDE.md, and the full memory system
- [Slash Commands](slash-commands.md) — `/dream`, `/memory`, `/compact`
- [Settings](settings.md) — `autoMemoryEnabled`, `auto_dream` config options
