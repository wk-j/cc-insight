# Agents vs Skills in Claude Code

> Understanding the two key extensibility mechanisms in Claude Code and when to use each.

---

## What is a Skill?

A **skill** is a reusable prompt template — a markdown file with instructions that Claude follows when invoked.

### Key Characteristics

- Lives in `.claude/skills/<name>/SKILL.md`
- Defined by a **SKILL.md** file with YAML frontmatter
- Invoked by the user (`/skill-name args`) or auto-triggered when Claude matches your request to the skill's `description`
- Runs **inline** within the current conversation context (unless `context: fork` is set)
- Supports **variable substitution**: `$ARGUMENTS`, `$0`, `$1`, `${CLAUDE_SKILL_DIR}`
- Supports **dynamic context injection**: `` !`shell-command` `` runs before Claude sees the content
- Configurable via frontmatter: `allowed-tools`, `model`, `effort`, `disable-model-invocation`, `user-invocable`

### Skill Example

```yaml
---
name: review-api
description: Review API endpoint code for best practices
argument-hint: [file-path]
allowed-tools: Read, Grep, Glob
---

Review the API endpoint at `$0` for:
1. Proper error handling
2. Input validation
3. Authentication checks
```

Invoked as: `/review-api src/routes/users.ts`

---

## What is an Agent?

An **agent** is a separate Claude subprocess spawned to handle a task independently.

### Key Characteristics

- Created on-the-fly via the `Agent` tool — no file definition required (though custom agents can be defined in `.claude/agents/`)
- Runs in its own **isolated context** (separate from your main conversation)
- Has a specific **type** that determines available tools:
  - `general-purpose` — all tools
  - `Explore` — read-only (no Edit, Write, Agent)
  - `Plan` — planning only (no Edit, Write, Agent)
  - Custom agents from `.claude/agents/`
- Returns a **single result message** back to the parent conversation
- Can run in **foreground** (blocking) or **background** (non-blocking)
- Supports **worktree isolation** (`isolation: "worktree"`) for a separate git copy
- Multiple agents can run **in parallel**

### Agent Example

```
Agent(
  subagent_type="Explore",
  prompt="Find all files that define REST API endpoints",
  run_in_background=true
)
```

---

## Side-by-Side Comparison

| Aspect | Skill | Agent |
|--------|-------|-------|
| **Definition** | Prompt template (SKILL.md file) | Subprocess (spawned on demand) |
| **Invocation** | User (`/name`) or Claude auto-match | Claude (via Agent tool) |
| **Context** | Shares main conversation | Isolated — own context window |
| **Parallelism** | No (runs inline, one at a time) | Yes (multiple agents simultaneously) |
| **Persistence** | Defined in files, always discoverable | Ephemeral, created per-task |
| **Configuration** | Rich frontmatter (model, effort, tools) | Parameters at spawn time |
| **Tool access** | Controlled by `allowed-tools` frontmatter | Determined by agent type |
| **User visibility** | Appears in `/` autocomplete menu | Transparent — user sees results only |
| **Reusability** | High — shared across conversations | Low — prompt is per-invocation |
| **File location** | `.claude/skills/<name>/SKILL.md` | `.claude/agents/<name>.md` (optional) |

---

## How They Work Together

Skills and agents are complementary. A skill can **become** an agent by setting frontmatter:

```yaml
---
name: deep-search
description: Deep search across the entire codebase
context: fork        # Run in isolated subagent context
agent: Explore       # Use the Explore agent type
---

Search the codebase for all usages of $0 and report findings.
```

This gives you the **reusability** of a skill with the **isolation** of an agent.

### Common Patterns

| Pattern | How |
|---------|-----|
| Reusable prompt, inline execution | Skill (default) |
| Reusable prompt, isolated execution | Skill with `context: fork` |
| One-off complex task, parallel | Agent (foreground or background) |
| Reusable prompt, specific agent type | Skill with `context: fork` + `agent: <type>` |
| Custom agent with persistent definition | `.claude/agents/<name>.md` + Agent tool |

---

## When to Use Which

### Use a Skill when:

- You have a **repeatable workflow** (deploy, review, explain, generate docs)
- You want **user-invocable** commands (`/deploy staging`)
- You need **variable substitution** and **dynamic context**
- The task should run **within the current conversation** context
- You want Claude to **auto-trigger** based on matching requests

### Use an Agent when:

- The task is **complex and multi-step** (research, exploration)
- You need **parallel execution** (multiple searches at once)
- You want **context isolation** (don't pollute the main conversation)
- The task is **one-off** and doesn't need a reusable template
- You need **worktree isolation** for safe file modifications

---

## Related Features

- [Skills documentation](../claude-code-features.md#skills)
- [Agents & Subagents](../claude-code-features.md#agents--subagents)
- [Custom agents](../claude-code-features.md#agents--subagents) in `.claude/agents/`
