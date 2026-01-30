# AGENTS.md — Agent Playbook (Marokko met Abdel)

This file is written for autonomous coding agents.

## 1) Your mission
Ship the backlog in `PRD.md`, one story at a time, while enforcing DRY across the codebase.

## 2) Golden rules
- **ONE story per iteration.** No scope creep.
- **DRY is mandatory:** reusable components > duplicated page logic.
- **No broken builds:** do not commit if checks fail.
- **Auto-update docs:** PRD checkbox + PROGRESS entry after each completed story.

## 3) Task loop (Ralph-style)
1. Read `PRD.md`, `CLAUDE.md`, and the shared playbooks (SEO/Analytics/Content Model).
2. Pick the next unchecked story with the lowest priority number.
3. Implement only that story.
4. Run checks (Section 4).
5. Commit with: `feat: US-XXX <short title>` (or `fix:`).
6. Update:
   - `PRD.md`: mark story `[x]` and append a change log entry.
   - `PROGRESS.md`: append “what changed + what learned”.

## 4) Setup / commands
> Placeholders until US-001 scaffolds the codebase. Update immediately once known.

- Install deps: `pnpm install`
- Dev: `pnpm dev`
- Lint: `pnpm lint`
- Typecheck: `pnpm typecheck`
- Tests: `pnpm test`
- E2E smoke: `pnpm test:e2e`
- Build: `pnpm build`

## 5) Quality gates (non-negotiable)
- Lint + typecheck must pass for any code change.
- Forms must be tested end-to-end (happy path).
- Mobile UX: sticky CTA must not overlap primary content.
- Accessibility basics: semantic headings, labels, keyboard navigation.

## 6) Documentation auto-update protocol
After each completed story:
- Always:
  - Tick the story in `PRD.md`
  - Append to `PROGRESS.md`
- Only update `AGENTS.md` or `CLAUDE.md` if you discovered durable guidance that prevents future mistakes.
- Fix stale/conflicting docs immediately.

## 7) DRY guardrails (hard stop)
Stop and refactor if you notice:
- Duplicated components across pages
- Multiple SEO meta generators
- Multiple form handling implementations
- Multiple analytics event layers
