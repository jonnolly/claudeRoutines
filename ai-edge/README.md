# AI edge — daily tip routine

State for the scheduled task that delivers one tailored AI-workflow tip each morning
alongside the email review.

## Files
- `profile.md` — what's known about how John works and uses Claude. Read first; update when new info arrives.
- `backlog.md` — ranked question list (highest value ÷ lowest time at the top) and the researched tip queue.
- `log.md` — every tip delivered, newest first. Read before choosing today's tip so nothing repeats.

## Protocol for each run
1. Read `profile.md` and `log.md`. Record any answers that arrived since the last run into `backlog.md` (move them to *Answered*) and fold them into `profile.md`.
2. Pick **one** tip from the queue — re-rank against what's now known. Prefer tips that leave a permanent artifact (a hook, a command, a file) over tips he has to remember.
3. Keep the whole thing inside **15 minutes**: one tip he can action in ~10 min, plus 2–3 questions answerable in under a minute each.
4. Deliver via `PushNotification` — that's the only channel he actually sees. Put the full tip in the body so he can act without opening the session.
5. Append to `log.md`, update `backlog.md`, commit, push.

## Rules
- **Don't schedule anything for him.** No TickTick tasks, cron routines or calendar entries created on his behalf — propose, and let him slot it where it won't collide with paid work.
- **Output beats polish.** If a day's best tip is "skip the workflow tinkering today", that's a valid tip.
- **Prefer primary sources** and check them against the retired-advice table in
  https://code.claude.com/docs/en/best-practices — the field moves fast enough that last year's
  good advice is this year's busywork, and staying ahead of the curve mostly means *dropping*
  practices on time.
- Don't commit personal, health or contact details to this repo.
