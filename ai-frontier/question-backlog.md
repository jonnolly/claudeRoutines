# Question backlog — ranked
Highest value at the top. `fit` = can it be answered/acted on inside a 15-minute window?
Only `fit: yes` items are ever surfaced in the morning notification.
Status: `open` / `asked YYYY-MM-DD` / `answered YYYY-MM-DD: <answer>`
Anonymised like `profile.md` — no employer, colleague, customer or product names.

| # | Question | Why it's valuable | fit | Status |
|---|---|---|---|---|
| Q1 | Which Claude surface do you actually work in day to day — Claude Code in a terminal, the web/desktop app, or these cloud sessions? And is there a CLAUDE.md in your main repos? | Every tip's shape depends on this. Terminal Claude Code unlocks hooks/subagents/skills; web-only unlocks almost none of it. Biggest single unblocker for tailoring. | yes | asked 2026-12-21 |
| Q2 | Is the PR-opening agent yours or a colleague's, and what drives it (cron? webhook? a human kicking it off)? | A working agentic PR pipeline already exists. Knowing how it's wired tells us whether to extend it to the firmware repos or leave it alone. Highest-leverage existing asset. | yes | asked 2026-12-21 |
| Q3 | What ate the most hours in your last two weeks that wasn't shipping? (review backlog? DBC/doc chores? debugging field issues?) | Points every future tip at a real cost centre instead of a generic one. | yes | asked 2026-12-21 |
| Q4 | Do you want agents running unattended overnight, or only while you're at the keyboard? | Decides whether to invest in continuous-agent setups or in faster interactive loops. He raised "continuously working" himself. | yes | open |
| Q5 | Is there a written rule anywhere about what an agent may and may not do in your repos (branches it may push, CI it may trigger, rate limits it shares)? | Anthropic's Dec-2026 governance study: written usage rules were the single most effective mitigation for shared-resource collapse. Cheap to write, high payoff. | yes | open |
| Q6 | Would you get value from a Claude-authored first-pass review on every PR before a human looks? | Directly on the agenda of the code-review discussion started 2026-12-21. | yes | open |
| Q7 | How do you currently get firmware context (DBC files, requirement docs, wiki pages) into a Claude session — paste, MCP, or not at all? | Context plumbing is usually the top reliability lever for embedded work. Needs a real answer, may take >15 min to fix. | partial | open |
| Q8 | Would a nightly agent that triages new Git issues + Jira tickets into a ranked morning list be worth 30 min of setup? | Compounding daily saving, but setup exceeds the 15-min cap — park until a quiet day, and he schedules it himself. | no | open |
| Q9 | Should personal-development goals (music study, Dutch vocabulary) get their own AI workflow, or stay manual? | He asked for personal/life-goal coverage, but it competes with revenue work. | yes | open |
| Q10 | Do you want these tips as a separate notification, or folded into the existing email-review routine's output? | Pure logistics; one-line answer. | yes | open |

## Parked (good, but >15 min or needs Q1 answered first)
- Setting up `.claude/rules/` with `paths:` frontmatter so firmware vs. web-app conventions load selectively.
- A `/review-firmware` skill encoding the team's actual review checklist, once the policy settles.
- A PreToolUse hook that blocks agents from pushing directly to protected branches.
