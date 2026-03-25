# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Purpose

This repository (`cc-insight`) is a knowledge base and tooling project for understanding and documenting Claude Code features. It is not an application — it contains documentation and Claude Code skills.

## Structure

- `docs/claude-code-features.md` — comprehensive reference covering all Claude Code features
- `docs/features/` — individual feature deep-dives (generated via the `/explain-feature` skill)
- `.claude/skills/explain-feature/` — skill that researches and documents a specific Claude Code feature

## Custom Skills

- `/explain-feature [feature-name]` — generates a detailed markdown document about a Claude Code feature into `docs/features/`. Supported categories include: tools, skills, hooks, mcp, memory, permissions, agents, plans, tasks, context, git, settings, keybindings, ide, slash-commands, worktrees, crons, models.
