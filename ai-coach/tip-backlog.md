# Tip backlog — ranked

Ranked by (expected gain in earned output) ÷ (minutes to adopt). Re-rank every run; new
research goes in `research-notes.md` first, then becomes a tip only if it beats what's here.

Hard filter before anything enters this list:
- adoptable in **≤15 min**
- does **not** add a new capture surface (he has plenty; he needs drains)
- is **not** already something he does (see profile.md — he already does spec-style tasks with
  acceptance criteria, deferral tracking, and task-splitting)

## Next up

1. **Let the agent close its own loop.** He already writes acceptance criteria into Trace Trimmer
   tasks ("must always be under 1 second... keep trying until you do fulfill this"). The missing
   half is a command the agent can run to check itself. One measurable check script turns that
   prose into an actual verification loop. Gated on question 4 (does it have tests / is it in git).

2. **Batch the week's decisions into one prepared briefing.** Instead of researching live in the
   15-min window, have a routine prepare *decisions with options and a recommendation* so the
   window is spent choosing, not reading. Directly targets the Codementor-vs-Wyzant-vs-Upwork
   class of stalled task.

3. **A CLAUDE.md for Trace Trimmer.** Standing facts (the insight-can-converter filename format,
   the <1s start-up rule, the GUI constraints) are currently re-explained inside individual task
   descriptions. Moving them to a project file stops the re-explaining. Cheap, one-off.

4. **Skills for the procedures he repeats.** Community consensus: CLAUDE.md for standing facts,
   skills for repeatable procedures, subagents/hooks only on a specific need. His repeatable
   procedures are the reviews — goal review, admin power hour, email review.

5. **Just-in-time retrieval over big dumps.** Anthropic's context-engineering post: keep
   lightweight identifiers and load data at runtime. Relevant to CAN traces, which are large —
   point the agent at a file and let it slice, rather than pasting a trace in.

6. **Kill or merge one routine.** Protects the budget. Needs question 8 answered.

7. **Read-only reviewer pass before committing.** Write-then-review with a reviewer that cannot
   edit. Only worth raising once (1) is in place — review without a check script is just opinion.

8. **Cheap model for search, strong model for judgement.** Cost/speed tip. Low priority until
   there's enough volume for cost to matter.

## Parked (good ideas, wrong time)

- **Multi-agent fan-out / role assignment.** His own suggestion, and the obvious thing to reach
  for — but the research cuts against doing it now: eight agents returning eight detailed reports
  is eight reports in the window, and unnecessary delegation adds coordination overhead. Revisit
  when there is a genuinely parallel workload (e.g. researching 6 freelance platforms at once).
- **Continuously-working agents.** Same reasoning. The cloud routines already give him
  "works while I'm away" without the babysitting cost.
- **Training a specialist model.** He has this as an `@claude` item from Jul 2026. Interesting,
  but weeks of work for speculative gain. Answer it as a question, don't make it a tip.
