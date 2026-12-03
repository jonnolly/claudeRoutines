# Delivery log

## 2026-12-03 — run 1 (setup + first tip)
- **Tip sent: T01** — give unattended work a pass/fail check before adding agents.
- **Also flagged:** Atlassian MCP connector is broken (v1 SSE transport deprecated → repoint to
  `https://mcp.atlassian.com/v2/mcp`, re-auth). Part of T06.
- **Questions asked:** Q1 (where Claude runs), Q2 (money work + bottleneck), Q3 (what gets redone).
- **Built this run:** `ai-coach/` — README, PROFILE, QUESTIONS, TIP-BANK (18 tips), LOG.
- **Profile basis:** observed TickTick projects, Gmail label stats, connector list, empty repo.
  No Claude conversation history available — cloud routines start in a fresh container, so
  usage patterns had to be inferred or asked. Hence Q1–Q3.
- **Research:** official Claude Code best-practices doc (primary), METR RCT + 2026 follow-up,
  DORA 2025 survey + the cancelled 2026 report, third-party worktree/subagent guides (mostly
  discarded as derivative).
- **Not done, deliberately:** created no TickTick tasks and no routines — the user schedules those.
