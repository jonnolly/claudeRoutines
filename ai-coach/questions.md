# Question queue — highest value at the top

Rules this routine follows:
- Only ever present questions answerable **inside the 15-minute morning window**.
- Each question must change what gets recommended. No trivia, no "how do you feel about X".
- Asked questions move to `## Answered` with the answer, so they are never asked twice.
- Max 3 per day, usually 1–2.

Legend: `[est]` = how long John needs to answer it. `[why]` = what it unlocks.

## Pending — tier 1 (ask first; each one re-ranks everything below it)

1. **Which Claude surface do you actually spend most time in — Claude Code in a terminal,
   the desktop/web chat, or these scheduled cloud routines?** `[est 30s]`
   `[why]` Decides whether tips are about CLAUDE.md/subagents/hooks (terminal), projects and
   artifacts (chat), or routine design (cloud). Currently guessing from the fact that
   claudeRoutines exists and Trace Trimmer tasks are written as agent prompts.

2. **Can work code and CAN trace data go into Claude, or is there a confidentiality limit at
   New Electric?** `[est 1 min]`
   `[why]` About half the plausible high-value tips involve the day job. If work data is off
   limits, all day-job tips must be reframed around Trace Trimmer and personal projects instead.

3. **Of these stalled `@claude` items, which one would you most want answered this week?**
   (which freelance platform: Codementor vs Wyzant vs Upwork / retirement + investment plan /
   bursaries & tuition for Zuyd / other remote work platforms) `[est 1 min]`
   `[why]` Picks the first real target for the backlog-draining routine, and all four are
   money items. Answering one is worth more than any workflow tip.

## Pending — tier 2 (ask once tier 1 is done)

4. **Does Trace Trimmer have any automated tests, and is it in git?** `[est 30s]`
   `[why]` Gates every "let the agent verify its own work" tip. He already writes acceptance
   criteria into tasks; tests would let an agent close that loop unattended.

5. **Is the 15-minute window before or after the email review, and is it at a desk or on the
   train?** `[est 20s]`
   `[why]` "Pack bag for school" at 08:30 and a Sunday-train habit suggest some of this happens
   mobile. Mobile means read-and-decide tips only, no terminal work.

6. **Do you want the daily tip to ever include a ready-made routine prompt you can paste, or
   just the idea plus a pointer?** `[est 20s]`
   `[why]` You said you want to add and schedule tasks yourself. Need to know if a
   paste-ready prompt helps or feels like pressure.

7. **What does "earn money with it" look like concretely in the next 3 months — freelance dev
   hours, music gigs, teaching, or a product?** `[est 2 min]`
   `[why]` Right now the signals point three ways at once (Upwork/Codementor, Key May gigs +
   band concept, teaching). Tips get much sharper once there's one target.

8. **Is there anything an existing routine already does that you'd call noise?** `[est 1 min]`
   `[why]` Protects the 15-min budget. Cheaper to kill a bad routine than add a good one.

## Answered

_(nothing yet — first run)_
