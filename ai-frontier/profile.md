# AI / Claude usage profile — john@newelectric.nl

> Durable state for the **AI Frontier Suggestions** routine (fires ~08:45 UTC daily).
> The session container is ephemeral — anything not committed here is lost.
> Status tags: `[inferred]` = deduced from tool data, not confirmed. `[confirmed]` = user told me.

## Context

- **Work:** New Electric (NL). Builds **internal engineering tooling with Claude Code** —
  chiefly **Trace Trimmer**, a GUI that trims CAN-bus trace/log files
  (handles "insight can converter" formats, `can_log_[ip]_[startUnix]_[endUnix]`). `[inferred]`
- **Study:** First year at Zuyd (jazz — piano, drums, theory, solfège). Heavy weekly load,
  plus a house move in progress. This is the real reason the 15-min/day cap matters. `[inferred]`
- **Systems:** TickTick as GTD hub (~30 projects, kanban + list, "Admin Power Hours",
  goal reviews), Obsidian as the note store, Gmail, Jira/Confluence available. `[inferred]`
- **Claude routines already running:** daily email review; this one. `[inferred]`

## How Claude is being used today `[inferred]`

| Signal | What it tells us |
|---|---|
| Trace Trimmer tasks are written as long, precise specs in TickTick | Good at briefing. Specs are **written in TickTick, not in the repo** — so they don't travel with the code. |
| One task reads: *"Make a rule that will definitely see whenever I start claude in this folder… Test this each time you make a change… keep trying until you do fulfill this requirement"* | Wants a **verification loop + persistent project rule**, and is hand-rolling it per-task instead of installing it once. Strong signal: CLAUDE.md / skills / hooks are not yet in play. |
| No CLAUDE.md anywhere in the environment | Project conventions and build/test commands are re-explained each session. |
| "Claude questions" TickTick project exists but holds 1 item | Wants a question backlog — hasn't had a feed for it. This routine is that feed. |
| Routines used for recurring review work | Comfortable with scheduled automation; just needs higher-leverage targets. |

## Open questions to resolve (ask one or two at a time, never a wall)

1. **Where does the money actually come from?** — New Electric salary, music/gigs, or
   Trace Trimmer as a product? Tips should point at whichever one pays. *(asked 2026-12-17)*
2. Is Trace Trimmer in git, and does it have a test suite / any pass-fail check? *(asked 2026-12-17)*
3. Which surface is used most: Claude Code CLI, desktop app, or claude.ai chat?
4. Are sessions long-running, or `/clear`-ed between tasks?
5. Any multi-agent / subagent use yet, or all single-threaded?

## Working rules for this routine

- **One tip per day**, delivered by push notification (no one reads the transcript).
- Each tip must be **doable in ≤15 minutes** and tailored to the profile above.
- **Never create routines, crons or TickTick tasks on the user's behalf** — he schedules
  his own, at times that don't collide with revenue work. Suggest; don't install.
- Output that earns money beats workflow polish. If a week of tips hasn't moved revenue
  or shipped something, drop the workflow thread and say so.
- Log every tip in `tips-log.md` so nothing repeats.
