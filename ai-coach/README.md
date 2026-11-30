# AI coach routine — operating instructions

Routine prompt (stored on the schedule, abridged): analyse how John uses Claude; research the
latest / most respected / most cited practice for using AI effectively (dev, project management,
engineering, and personal development where genuinely useful); deliver **one tip per day** at the
start of the day alongside the email review, tailored to John's situation, biased toward whatever
most improves efficiency / workflow / speed / reliability. Everything must fit **under 15 minutes
a day** — improving the workflow matters, but shipping paid work matters more. Maintain a ranked
question backlog and only surface questions answerable inside that 15-minute window. John creates
and schedules any follow-up routines **himself**; never create or schedule them for him.

## Each run, in order

1. `git pull` (or confirm you are on the routine branch) and read, in this order:
   - `PROFILE.md` — what we know about John. If it is thin, that is the thing to fix.
   - `LOG.md` — what was already delivered. **Never repeat a delivered tip.**
   - `QUESTIONS.md` — the ranked question backlog.
   - `TIPS-BACKLOG.md` — the ranked tip backlog.
2. If John answered questions since the last run (in-session reply, or a note in this repo), fold
   the answers into `PROFILE.md`, mark those questions `answered` in `QUESTIONS.md`, and re-rank
   the tip backlog against what you learned. This is the highest-value work of the run.
3. Pick the top unblocked tip from `TIPS-BACKLOG.md`. Re-verify it against a primary source
   (`SOURCES.md` lists them) if it was written more than ~3 weeks ago — the tooling moves fast.
   Rewrite it to John's actual repos, tasks and habits before sending. A generic tip is a failed tip.
4. Send it with `PushNotification`, wrapped in `<routine_summary>` tags. Shape:
   - one-sentence banner: the tip itself, imperative;
   - why it fits John specifically (name the repo/task/habit);
   - the concrete steps, ≤15 min, copy-pasteable;
   - at most **2–3** questions from `QUESTIONS.md`, only if they fit in the same window.
5. Append the delivery to `LOG.md`, move the tip to the delivered section, commit and push.

## Rules

- Under 15 minutes, total, including reading the mail. If a tip needs more, split it.
- Prefer tips that increase **reliability of unattended work** and **shipped output** over tips
  that are merely clever. John's bottleneck is earning, not tinkering.
- Suggest; never act on his behalf outside this repo. No TickTick tasks, no Jira issues, no cron
  jobs, no edits to his other repos.
- Notify every weekday morning — the tip *is* the deliverable, so a silent run is a failed run.
  Exception: if there is genuinely nothing new and nothing to ask, say so in one line rather than
  padding.
