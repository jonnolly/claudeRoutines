# Profile: how the user works and uses Claude / AI
_Last updated: 2026-12-21. Items marked (inferred) were deduced from connected tools, not confirmed._
_Deliberately anonymised: no employer, colleague, customer or product names. Identifying detail stays
in the live session / connected tools, not in this repo. Future runs: keep it that way._

## Work context
- Senior/lead software engineer at a company building electric drivetrains and battery systems for
  heavy machinery. (role inferred)
- Domain: embedded / BMS / CAN bus work — DBC files, cell-guard logging, isolation tests, pack
  precharge faults, gateway frame counters, firmware release trains. (inferred)
- Gets assigned issues, is invited to review meetings, receives release notifications; daily
  stand-up mid-morning CET. Several parallel product lines plus a CI project and a long-term
  software roadmap board.
- Also handles field-issue threads with an OEM partner (service escalations on delivered machines).

## Toolchain (observed)
- **Jira** — multiple projects, incl. CI and a long-term roadmap board. Partly migrating away.
- **Self-hosted Forgejo** — issues + PRs; increasingly the centre of gravity instead of Jira.
- **Jenkins** CI — image builds, firmware artifacts.
- **Outline** (self-hosted) for docs; a newer project-tracking tool recently introduced alongside.
- **TickTick** — heavy GTD user, ~30 projects spanning work, music study, house, relationship,
  career, gratitude journal. Keeps a dedicated "Claude questions" project.
- **Gmail** + Google Meet. Reads TLDR / TLDR Dev newsletters daily.

## AI usage already in place (observed)
- **Claude routines** (scheduled tasks): a morning email review, plus this one.
- **An agent account that opens PRs** on one of the repos, each with a per-PR preview deployment and
  role-based preview logins. Agentic PR authoring is already running in production — this is the
  single most important fact for tailoring, and more advanced than most users.
- Claude Code cloud sessions with Gmail / TickTick / Jira / Git MCP access.

## Constraints & preferences (stated)
- **Hard cap: 15 minutes/day** on workflow improvement. Output that earns money beats process polish.
- Wants ONE tip per day, delivered with the morning email review.
- Wants to be ahead of the curve, not merely current.
- Specifically interested in: multiple agents, assigning roles, continuously-running agents.
- **Creates his own TickTick tasks / Claude routines** from these talks — do NOT create them for him.
  Suggest only, and let him schedule them so they don't collide with value-adding work.
- Personal-development areas worth occasionally touching: music study at a conservatory
  (jazz/piano/theory), Dutch vocabulary, life goals and goal reviews.

## Gaps to confirm (unanswered)
- Which Claude surface is actually used day to day — terminal Claude Code, web/desktop app, or these
  cloud sessions? On which machine? Is there a CLAUDE.md in the main repos, and who owns it?
- Is the PR-opening agent his build or a colleague's, and what triggers it?
- What is the single biggest non-shipping time sink in a typical week?
