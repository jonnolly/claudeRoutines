# AI-usage profile — John (john@newelectric.nl)

_Built 2026-12-24 from observable workspace signal. Correct anything wrong; this file is the
memory the "AI Frontier Suggestions" routine reads each morning._

## Confidence: observed (not guessed)

**Work / engineering**
- Employer context: New Electric (NL). Domain looks like embedded / vehicle-or-marine
  electrification: CAN bus traces, `can_log_<ip>_<startUnix>_<endUnix>` files, "insight can
  converter" output.
- Builds **Trace Trimmer**: a desktop GUI tool that trims CAN trace files by start/end time.
  Tracked as a TickTick project with 7 open items, each written as a *prompt*, not a ticket.
- Writes specs in TickTick task descriptions that read like Claude Code instructions, e.g.
  "reduce start-up time ... under 1 second. Make a rule that will definitely see whenever I
  start claude in this folder ... Test this each time you make a change ... keep trying until
  you fulfil this requirement." → He already reaches for **persistent rules + a verification
  loop**, but expresses them as prose in a task instead of a committed `CLAUDE.md` + a check
  script. This is the single clearest upgrade available.

**How Claude is actually used today (inferred)**
- Dominant mode: **synchronous research chat**. ~60 TickTick items tagged `@claude`
  ("ask claude what the state of music therapy is...", "look into dutch investment firms",
  "investigate training your own AI specialist models"). Only a handful carry
  `@claude-answered`; most have not moved since Sept 2026. → The queue is a *wish list*, not a
  pipeline. Biggest structural inefficiency found.
- Secondary mode: **Claude Code on a real product** (Trace Trimmer), solo, one task at a time.
- Tooling around it: Obsidian (`♦Add to Obsidian` project + `addtoobsidian` tag), Anki
  (`AddToAnki`), Beeminder, TickTick as the system of record, Gmail, Atlassian (Jira/Confluence).
- Routines: runs scheduled Claude routines (this one; plus a morning **email review**). The
  `claudeRoutines` repo was empty before today — routines live in the app, so nothing persists
  between runs unless written here.
- Tag vocabulary shows a value filter already exists: `addsvalue`, `blocker(s)`, `CurrentSession`,
  `goals2026`, `lifegoals`.

**Personal / goals (relevant because he asked for life-goal tips too)**
- Jazz musician: Zuyd conservatory prep + first year, piano & trumpet, transcription, theory.
- Moving to Utrecht in 2026; starting school; house/mortgage decisions open.
- Actively seeking **remote dev income** (Upwork, Toptal, Proxify, Codementor/Wyzant) — several
  items stalled since Oct 2026. Earning money is the stated priority over workflow polish.
- Long-horizon: retirement/investment planning, moral-code-driven life direction, Nepal trekking.

## Known gaps (ask, one per morning, cheapest first)
1. Which surface does he use most — Claude Code CLI, claude.ai web/app, or cloud sessions? (affects
   every tip's feasibility)
2. Is Trace Trimmer in git, and is there a `CLAUDE.md` + a runnable test/check command?
3. Does any paid or client work run through Claude today, or is it all internal tooling?
4. Where do Claude's research answers land — Obsidian, TickTick, nowhere?
5. Has he ever run two agents at once (parallel worktrees / subagents), or always one at a time?
6. What's the actual weekly time budget for AI-assisted work vs. music study?

## Operational notes
- **Atlassian connector is broken** (2026-12-24): rejects calls — the v1 HTTP+SSE endpoint is
  being phased out, needs reconnecting to `https://mcp.atlassian.com/v2/mcp` + re-auth. Jira and
  Confluence are invisible to every routine until he does that.
