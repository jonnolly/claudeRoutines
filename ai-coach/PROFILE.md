# User profile — how this user works

Last updated: 2026-12-03 (first run)
Confidence legend: **[obs]** observed directly · **[inf]** inferred, needs confirming · **[gap]** unknown

## Work
- Engineer/dev at **New Electric** (newelectric.nl), works **remotely** **[obs: "💻Remote Work" project]**
- **[gap] What they actually build: stack, languages, repo(s). This is the single biggest gap —
  most coding tips are untailorable without it.**
- Jira + Confluence in use **[obs: Atlassian connector configured]** — but see Known Issues
- **[inf] "✂Trace Trimmer" may be a personal software project** (TickTick project, grouped with
  Gratitude Journal) — confirm whether it's a side product, a tool, or something else

## Tooling observed
- **Claude routines**: runs scheduled cloud routines (this one). Repo `jonnolly/claudeRoutines`
  existed but was **empty except a README** before this run — so routines are configured in the
  web UI and **keep no state between runs** **[obs]**
- **Connectors**: Gmail, TickTick, Atlassian (broken), visualize **[obs]**
- **Obsidian** **[obs: "♦Add to Obsidian" project]**
- **TickTick** heavily, with a GTD-ish system **[obs]**: two-way inboxes
  (`🧔Work to Personal Inbox` / `💼Personal to Work Inbox`), `💻Admin Power Hours`,
  `🗄Someday / Reference`, `🚆Todo on the go`, `🎹At the piano`, `⏰Appointment Reminders`
- **`🟥Claude questions`** list exists — parks questions for Claude. Had 1 open since 2026-09-28
  (retirement-fund strategy). So the habit exists but is **under-used** **[obs]**
- **[gap] Where Claude actually gets used: web chat vs Claude Code terminal vs cloud routines
  vs desktop vs IDE — and the rough split**
- **[gap] Any CLAUDE.md, hooks, custom skills, subagents, or a pass/fail check command anywhere**
- **[gap] Claude plan (Pro/Max/Team), and whether usage limits bite**

## Email
- Gmail: ~956 inbox messages, 24 unread in inbox, **861 unread overall**, **91 drafts** **[obs]**
- Does a **morning email review** — this routine rides along with it **[obs: from the brief]**
- **[inf] Email is a genuine load; drafts piling up suggests replies get started and abandoned**

## Study & personal
- **Music student at Zuyd** (jazz) — trumpet, piano, drums **[obs: `🥁Zuyd First Year`,
  `🎺Zuyd Preparatory Jazz`, `🎼Djam Theory Homework`, `🎓Starting School / Move`]**
- Active music projects: `🎷Making New Original Music`, `☝Fingertips Recording`,
  `🗝Kymé & John play Key May`, `🧘🏻‍♂️Wake Up Gig`
- Personal development is deliberate **[obs]**: `✨Goal Reviews`, `❤Gratitude Journal`,
  `🧠Councilling`, `🌠Career`, `❤Relationship`
- Learning **Dutch** **[obs: `🇳🇱Nederlands Woordenschat`]**
- **[gap] Does the user want tips for study/music/personal goals too, or work only?**

## Stated priorities (from the brief, 2026-12-03)
1. Meaningful, **money-earning output beats workflow tinkering**
2. ≤15 min/day on this
3. Curious about: multiple agents, assigning roles, continuously-running agents
4. Wants to be **ahead of the curve**, not just current
5. **Schedules their own tasks/routines** — this routine must not do it for them

## Known issues to fix
- **Atlassian MCP connector is dead.** Calls fail with: the v1 HTTP+SSE transport at
  `mcp.atlassian.com/v1/sse` is being phased out; must repoint to
  `https://mcp.atlassian.com/v2/mcp` and re-do OAuth. Any routine touching Jira/Confluence is
  silently degraded until then. Verified 2026-12-03.
