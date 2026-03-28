# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Purpose

This repository (`cc-insight`) is a knowledge base and tooling project for understanding and documenting Claude Code features. It is not an application — it contains documentation and Claude Code skills.

## Structure

- `docs/claude-code-features.md` — comprehensive reference covering all Claude Code features
- `docs/features/` — individual feature deep-dives (generated via the `/explain-feature` skill)
- `docs/question/` — general Q&A documents (generated via the `/ask` skill)
- `.claude/skills/explain-feature/` — skill that researches and documents a specific Claude Code feature
- `.claude/skills/ask/` — skill that answers general questions and saves them as documents

## Custom Skills

- `/explain-feature [feature-name]` — generates or updates a detailed markdown document about a Claude Code feature into `docs/features/`. Supported categories include: tools, skills, hooks, mcp, memory, permissions, agents, plans, tasks, context, git, settings, keybindings, ide, slash-commands, worktrees, crons, models.
- `/ask [question]` — answers any general question and saves it as a numbered document into `docs/question/`. Use for non-feature topics: concepts, terminology, how-things-work, comparisons, etc.

## Skill Selection Guide

- Question is about a **Claude Code feature** → use `/explain-feature`
- Question is **general** (concepts, terminology, comparisons, how-things-work) → use `/ask`
