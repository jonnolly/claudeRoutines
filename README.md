# claudeRoutines — AI Frontier Suggestions

State for the **AI Frontier Suggestions** routine (daily, ~08:45 UTC, alongside the email review).

Goal: one tailored tip per day on using AI/Claude more effectively, kept under **15 minutes/day**,
biased towards things that produce billable/earning output rather than workflow polish for its own sake.

## Files
- `profile.md` — what is known about how John works and uses Claude. Read this first, every run.
- `questions.md` — prioritised backlog of profiling questions. Ask the top 1–3 only, and only
  ones answerable inside a 15-minute window. Move answers into `profile.md`, mark the question done.
- `tips/YYYY-MM-DD.md` — the tip sent that day, plus whether it landed.
- `tips/_log.md` — one-line index of tips, so nothing repeats.

## Rules for this routine
1. Never create a Claude routine, cron, or calendar entry. **Suggest**; John schedules it himself.
2. One tip per day. Under 15 minutes to try. Concrete, not a reading list.
3. Prefer tips that increase shipped output (speed, reliability, less rework) over tips that
   make the toolchain prettier.
4. Keep a question backlog. Trickle the highest-value question to the top; drop ones that got
   answered implicitly by observed behaviour.
5. The notification is the deliverable. Nothing written only in the transcript counts.
