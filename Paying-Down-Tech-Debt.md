# Paying Down Tech Debt

The repo has a Claude Code skill for this (`.claude/skills/tech-debt/SKILL.md`). Type `/tech-debt`, or `/tech-debt python` (or `ui`, `plugin`, `ci`) for one area.

## What it does

1. Runs the checks to record where things stand: ruff, mypy, tests with coverage, the app page's checks, the plug-in's tests.
2. Audits with the tools the project already has:
   - **Python**: complexity, broad excepts, suppressed warnings, coverage gaps, big modules, duplication, dead code
   - **App page**: type holes, big components, requests that skip `api.ts`, untested components
   - **Plug-in**: code written twice for Mac and Windows, ignored errors, what the engine and plug-in must agree on
   - **CI**: failing or stuck jobs, outdated dependencies, repeated steps
3. Shows one ranked table: where, what's wrong, what it costs, the fix, size and risk.
4. You pick which items to fix. Nothing changes before that.
5. Fixes them on a `tech-debt/<date>` branch, one commit each, with the checks run after every one.

## Ground rules

- What the program does stays the same. A fix that would change behaviour or R3V's format is its own decision, not a cleanup.
- No check is weakened to clear an item: no new `noqa`, no lower coverage floor, no skipped tests.
- `upstream/` (the R3V Go submodule) is never touched.

Findings aren't kept anywhere: each run audits from scratch.
