# How John uses Claude — working profile

Maintained by the "daily AI tip" routine. Updated whenever a run learns something new.
Last updated: 2026-12-07 (first run — built from observed data, not yet confirmed by John).

## Who / context

- **Day job:** New Electric (john@newelectric.nl) — vehicle electrification. Small team;
  he has noted he "effectively acts as my own project manager due to restraints of a small team."
  Project names seen: A45, CAT 330z, Hilux, Fendt, HX90, HBM, BellMarine, CCS Discharge.
  Work involves CAN bus trace/log analysis.
- **Study:** First year at Zuyd (jazz piano / conservatory), 2026 intake. Commutes to school;
  travel to Maastricht; moving to Utrecht is a 2026 theme (`MovingUtrecht2026`).
- **Music:** "John F. Connolly Music"; "Key May" duo with Kymé; ecstatic-dance / chant-based band
  concept is his stated creative focus; original music + Fingertips Recording.
- **Money pressure is real:** student + wants income. Open stalled threads on Upwork / Toptal /
  Proxify / Codementor / Wyzant, teaching work, plus retirement & investment questions.
  **This is the constraint that should rank every tip: output that earns > workflow polish.**
- **Timezone:** Europe/Amsterdam.

## Tooling he actually runs

- **TickTick is the system of record.** ~32 projects, 3 project groups
  (John F. Connolly Music / Key May / personal coding), a developed tag vocabulary
  (`@claude`, `@claude-answered`, `addsvalue`, `blockers`, `goals2026`, `lifegoals`,
  `addtoobsidian`, `addtoanki`, `beeminder`, `currentsession`, `timeline`).
- **Obsidian** (capture target), **Anki** (memorisation), **Beeminder** (commitment device —
  logs piano daily), **Focusmate** (paired focus sessions, incl. weekly with Kymé).
- **Claude routines already running, and they are good.** TickTick task notes carry dated,
  structured annotations in his own voice, e.g.:
  - `[28 Sep] John: "WFH day thing can wait 2 weeks. I am just building trust for now."
     Moved from Sun 27 Sep to Sun 11 Oct (travel to Maastricht). Not a deferral - a deliberate pause.`
  - `[24 Sep] Split out because the task had been deferred 3x - the blocker was never finding Sam,
     it was not knowing what to ask for.`
  So an existing routine already **counts deferrals, splits stuck tasks, and preserves his own
  words rather than paraphrasing.** Any new advice must not duplicate this.
- **Daily email review routine** exists — this tip is delivered into it.
- **Gmail:** 478 inbox threads / 952 messages, 863 unread overall, 91 drafts,
  and **zero user labels**. Triage is happening in TickTick, not in Gmail.

## Coding he does with Claude

- **Trace Trimmer** (`personal coding` group) — GUI tool that trims CAN trace files.
  7 open feature tasks. Notable: he already writes **spec-style tasks with acceptance criteria
  and a verification loop**, e.g. the start-up-time task says: "Reduce the start-time to under
  1 second... Test this each time you make a change. If it doesn't fulfill this requirement, you
  must keep trying until you do fulfill this requirement. If you can't you have to let me know."
  → He has independently arrived at spec-driven + verify-each-step. Build on this, don't teach it.
- Also: Gratitude Journal (personal coding group).

## The headline finding (first run)

**The `@claude` tag is a two-year-old research queue that he fills but almost never drains.**

- 58 tasks ever tagged `@claude` / `@claude-answered`.
- **55 still open.** Only 3 are complete.
- Oldest open item: 2025-01-30. Newest: 2026-09-18.
- `@claude-answered` was last used **Feb 2025** — the "done" half of the loop died ~22 months ago.
- A second attempt, the project `🟥Claude questions` (created Sep 2026), holds **exactly 1 task**.

He is excellent at *capturing* questions for Claude and has no mechanism for *running* them.
Several stalled items are directly money-related (which freelance platform, retirement plan,
remote work platforms, teaching opportunities, bursaries/scholarships/tuition).

This is the single largest gap between what he's set up and what he's getting. Tips should
attack it before anything more exotic (multi-agent fan-out, role assignment, etc.).

## Calibration notes for future tips

- He does **not** need convincing about systems — he over-builds them. He needs **drains**, not
  more capture surfaces. Be suspicious of any tip that adds a new list, tag or project.
- Hard cap: **15 min/day**. He said explicitly that output that earns money outranks workflow work.
- He adds his own tasks and picks his own schedule. **Never create TickTick tasks or cron jobs
  for him** — propose, and let him schedule.
- He writes in specifics and keeps his own wording. Tips should be concrete and small enough to
  do in one sitting.

## Open questions (unconfirmed — see questions.md)

- Which Claude surface does he use most: Claude Code CLI, desktop/web chat, or cloud routines?
- Does Trace Trimmer have tests / is it on GitHub?
- Is the day job open to AI-assisted workflows, or is there a data-sensitivity constraint on
  CAN traces and customer project data?
