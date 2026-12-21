# AI Frontier Suggestions — routine state

Fires each weekday morning (08:45 UTC) alongside the email review. Produces **one** tailored tip
on using AI/Claude more effectively, plus at most 2-3 questions from the backlog.

## Files
- `profile.md` — what we know about how John works and uses Claude. Read first, update when he answers.
- `question-backlog.md` — ranked questions. Only `fit: yes` rows get surfaced. Re-rank each run.
- `tips-log.md` — index of everything already sent. Check before choosing today's tip.
- `tips/YYYY-MM-DD.md` — the full tip, in case the notification gets skimmed.

## Rules for future runs
1. Hard budget: whatever is suggested must be actionable in **under 15 minutes**. Revenue work wins.
2. **Never** create TickTick tasks or Claude routines on John's behalf — he schedules those himself.
3. Prefer primary sources (Anthropic engineering/research, official docs) over blog aggregators.
4. Tie the tip to something on his actual calendar / inbox / board that day where possible.
5. Surface at most 3 questions; drop ones already answered and record the answers in `profile.md`.
6. Commit state before sending the notification.
