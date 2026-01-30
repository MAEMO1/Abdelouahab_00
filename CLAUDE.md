# CLAUDE.md — Project Memory (Claude Code)

You are a coding agent working in a repo for the **Marokko met Abdel** website.

## Operating principles
- One story per iteration (see `AGENTS.md`).
- DRY is mandatory: shared modules > duplicated page logic.
- Always update memory artifacts:
  - PRD checkbox + change log
  - PROGRESS append-only entry

## What to read first
1) `AGENTS.md`  
2) `PRD.md`  
3) Playbooks:
   - `CONTENT_MODEL.md`
   - `SEO.md`
   - `ANALYTICS.md`

## Content and tone rules (NL)
- Tone: warm, personal, trustworthy.
- Emphasize clarity and trust (license/guarantee copy must be validated with owner).

## Completion definition
A user story is complete only if:
- Acceptance criteria are met
- Checks pass
- PRD updated
- PROGRESS appended

## When uncertain
Prefer PRD intent. If legal/trust claims are unclear, implement the UI but mark copy as TODO for owner validation.
