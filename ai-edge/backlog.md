# Question backlog + tip queue

Ranked by **value ÷ time-to-answer**. Highest-value unanswered questions float to the top.
Only ask what fits inside the day's 15-minute budget — usually 2–3 short questions alongside one tip.

## Ask next (each <60s to answer)

| # | Question | Why it matters | Asked | Answer |
|---|---|---|---|---|
| Q1 | What language/framework is Trace Trimmer, and does it have any automated tests? | Decides whether "give Claude a check to run" means a test file, a timing script, or building one from scratch. Gates most dev tips. | 2026-12-10 | — |
| Q2 | Which Claude surfaces do you actually use — terminal, desktop app, web, mobile? | Parallel sessions, worktrees and `/batch` only exist on some. Prevents me recommending things you can't run. | 2026-12-10 | — |
| Q3 | Does Trace Trimmer have a CLAUDE.md yet? | The cheapest reliability win is one line in it (the check command). | 2026-12-10 | — |
| Q4 | What does your daily email-review routine currently do, and is it earning its keep? | It's the slot this tip lands in; also a candidate for the biggest PM-side win. | — | — |
| Q5 | Which plan tier are you on (Pro / Max / Team)? | Determines whether `/usage` breakdowns, background runs and heavy parallelism are affordable. | — | — |
| Q6 | Is Trace Trimmer shipped to colleagues, or just you? | If others use it, release/update reliability is worth real money; if solo, skip that whole branch. | — | — |
| Q7 | Where does your paid output actually come from — New Electric salary, music, or something you're building? | "Money-earning output beats workflow polish" — I should aim tips at the real revenue line. | — | — |
| Q8 | Do you ever work on Trace Trimmer while away from your work machine? | Decides whether cloud sessions / mobile-started runs are a real unlock for you. | — | — |

## Answered / resolved
_(move rows here with the answer, so later runs don't re-ask)_

## Tip queue — researched, not yet delivered

Ordered by expected payoff for this specific profile. Re-rank as answers arrive.

1. **DELIVERED 2026-12-10 — Turn the prose rule into an enforced check.** Stop hook + one CLAUDE.md line. Directly replaces his own "make a rule that will definitely see…" attempt.
2. **Drop the obsolete multi-agent advice before adopting it.** He named "multiple agents, assigning roles, continuously working" as a goal. Anthropic's current best-practices page explicitly retires three of those instincts: *"use subagents to protect your context window"*, *"delegate to a subagent for a better answer"*, and *"tell Claude to keep going / loop until done"*. What survives: parallelism for genuinely independent work, keeping noisy output out of the main thread, and **a fresh reviewer that hasn't seen the reasoning**. Worth delivering early so he doesn't spend his 15-min budget building the wrong thing.
3. **`/clear` between unrelated tasks.** Cheap, immediate, and he likely runs long mixed sessions. Focused context = better answers *and* lower cost.
4. **The 7-spec backlog is a `/batch` or parallel-worktree candidate.** Several Trace Trimmer items are independent and mechanical. One approval, then each unit gets its own worktree. Needs Q2 answered first.
5. **A `reviewer` subagent with `tools: Read, Grep, Glob` only.** Five-line file in `.claude/agents/`. Gives the one multi-agent pattern that genuinely helps — review by something that didn't write the code — with edit access removed by the harness, not by prompt.
6. **Ask for evidence, not "done".** Require the command and its output, or a screenshot. Matters most for runs he wasn't watching.
7. **The five pre-flight questions before any unattended run.** Does it know what done looks like; can it check its own work; what may it touch; what stops it (`--max-turns`, `--max-budget-usd`); who signs off.
8. **Stop writing architecture into CLAUDE.md.** Also retired advice — Claude reads the repo. Only write what *isn't* in there. Likely relevant once he has a CLAUDE.md.
9. **`/rewind` makes the bold approach cheap.** Try the ambitious refactor first; roll back code+conversation if it fails. Behaviour change, zero setup.
10. **Spec files as the unit of work, not chat messages.** He already writes specs — in TickTick, where Claude can't see them. Moving them into the repo as `SPEC.md` files makes them reviewable-against, which is what unlocks tip 5.
11. **Capture-inbox upgrade:** the "🟥Claude questions" project is the right idea, barely used. Pair it with a weekly 15-min batch-answer slot rather than ad-hoc asks.
12. **Personal/life-goals angle:** the retirement-funds question sitting in that project is a genuine high-value use of a long-context model, and it's been parked since September. Worth one nudge.
13. **The perception gap (calibration).** METR's RCT: experienced devs were **19% slower** with early-2025 AI tools while believing they were 20% faster. Not an argument against the tools — an argument for measuring one real task occasionally instead of trusting the feeling. Deliver as a calibration tip, carefully framed.
14. **DORA 2025:** AI amplifies existing conditions rather than fixing them; gains land where feedback loops are fast and batches small. Reframes "which AI trick" into "where is my loop slow" — good monthly-review material.

## Sources worth re-reading when the queue runs low
- Claude Code best practices — https://code.claude.com/docs/en/best-practices (the "What you can stop doing" table is the fastest way to stay ahead of stale advice)
- Effective context engineering for AI agents — https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents
- Writing effective tools for AI agents — https://www.anthropic.com/engineering/writing-tools-for-agents
- METR RCT (Jul 2025) — https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/
- DORA State of AI-assisted Software Development (2025) — https://services.google.com/fh/files/misc/2025_state_of_ai_assisted_software_development.pdf
