# Working profile — how John uses Claude / AI

_Maintained by the "AI edge" daily-tip routine. Update whenever new info arrives.
Items marked (inferred) are guesses from tool data, not confirmed — check before relying on them._

## Context
- Based in NL (Europe/Amsterdam). Learning Dutch.
- Engineer at **New Electric** (electric propulsion) — hands-on diagnostics plus internal tooling. (inferred)
- Simultaneously a **first-year jazz student at Zuyd Conservatorium** — piano, horns, theory, solfège. School weekdays from ~08:30.
- Genuinely time-poor, and deliberate about it: workflow improvement is capped at **15 min/day** because shipping paid output matters more.
- Strong **externalise-into-tooling** instinct — reminders, checklists and commitment devices rather than memory. Advice that becomes a permanent artifact (a hook, a command, a file) fits him far better than advice he has to remember.

## Tool stack (observed)
- **TickTick** — primary external system. ~30 projects, heavy recurring reminders, checklists for routine tasks. Capture habit is strong.
- **Claude Code** — dev work. Writes long, well-specified feature requests *into TickTick*, then feeds them to Claude.
- **Obsidian** — notes (TickTick project "♦Add to Obsidian" acts as a feed).
- **Beeminder** — piano-practice commitment device.
- **Focusmate** — body-doubling / accountability sessions.
- **Gmail** and **Jira/Confluence** — connected to Claude.
- Claude Code **cloud scheduled tasks** — already in use (this routine, plus a daily email review).

## How he uses Claude today (observed)
- **Spec-then-delegate.** Writes genuinely good prompts — detailed, with concrete examples. The "insight can converter" task includes the exact filename syntax and a sample filename. **Prompt quality is not his bottleneck.**
- **Serial, one-at-a-time.** A backlog of 7 Trace Trimmer specs sits idle in TickTick; no sign of batching, parallel sessions or unattended runs.
- **Tries to enforce quality in prose.** The "reduce start-up time" task says: _"Make a rule that will definitely see whenever I start claude in this folder that the start-time must always be under 1 second. Test this each time you make a change... you must keep trying until you do fulfill this requirement."_ He is reaching for hooks/goals but expressing them as instructions Claude is free to ignore. **Biggest single leverage point found so far.**
- Keeps a **"🟥Claude questions"** TickTick project as a capture inbox for things to ask Claude — but only 1 item in it, so it is underused.

## Active dev project: ✂Trace Trimmer
Desktop GUI tool for trimming **CAN bus trace/log files**. Open backlog:
1. GUI: only valid start/end times selectable
2. Read end-time from file, use as default
3. Allow entry as "minutes after start"
4. Update pop-up + File→Update menu
5. **Reduce start-up time 4s → <1s** — has an explicit, measurable pass/fail criterion
6. Detect "insight can converter" files; parse start/end from filename `can_log_[ip]_[startUnix]_[endUnix]`
7. STARTTIME also updated when not trimming from the first entry

## Goals for this routine (his words, condensed)
- Stay current, ideally ahead of the curve, on effective AI use.
- Efficiency / workflow / speed / **reliability**.
- Curious about: multiple agents, assigning roles, continuously-working agents.
- Scope: dev, project management, engineering, and personal/life-goals where genuinely useful.
- **Hard constraint: ≤15 min/day.** Output that earns money beats workflow polish.
- **He schedules his own follow-ups.** Propose changes; do not create TickTick tasks, cron routines or calendar entries on his behalf.

## Still unknown (see backlog.md)
Which Claude surfaces he uses (terminal / desktop / web / mobile); whether Trace Trimmer has tests; its language and framework; whether a CLAUDE.md exists; his plan tier; and what the daily email-review routine currently does.
