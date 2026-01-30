# Marokko met Abdel — Growth Website Repo (Docs)

This repository is the documentation + agent workflow for building the **Marokko met Abdel** website.

The workflow is inspired by the **Ralph** “fresh context” loop:
- Start a new agent session with minimal context
- Complete **one** user story
- Persist durable memory in git + `PROGRESS.md` + PRD checkboxes

## What you get
- `PRD.md` — product requirements + backlog (agent-executable)
- `AGENTS.md` — agent operating model (one story per iteration) + auto-update rules
- `CLAUDE.md` — Claude Code project memory
- `prompt.md` — reusable session prompt template
- `PROGRESS.md` — append-only learnings
- Shared playbooks:
  - `CONTENT_MODEL.md`
  - `SEO.md`
  - `ANALYTICS.md`
  - `RALPH_LOOP.md`

## DRY principle
Even though this repo is for a single brand, DRY is mandatory:
- Shared UI/components live in one place (e.g., `packages/ui`)
- Content schemas are centralized (see `CONTENT_MODEL.md`)
- One canonical implementation for SEO + forms + analytics

## Status
See `PRD.md` and `PROGRESS.md`.
