# Tip backlog — ranked

Ranking rule: (reliability or shipped-output gain) × (fit to John's actual work) ÷ (minutes to adopt).
Re-rank after every answered question. Everything here must be adoptable in ≤15 minutes.
`[A]` = official Anthropic/Claude docs. `[C]` = community/practitioner. `[R]` = research.

---

## Queue

### 2. Turn your repeated TickTick prompt-blobs into skills  `[A]`
Claude Code loads a `SKILL.md` from `.claude/skills/<name>/` only when it is relevant, so a procedure
costs nothing until used. John already writes procedure-shaped text by hand every time (the
insight-converter task is a 15-line procedure pasted into a task).
**15 min:** take the longest TickTick task description you have retyped, and ask Claude:
"turn this into a skill in .claude/skills/trace-format/SKILL.md so I can invoke it instead of
pasting it". Then invoke it by name next time.
*Pairs with Q10.*

### 3. Plan mode before anything non-trivial, and have a second Claude review the plan  `[A]`
Shift+Tab enters plan mode; refine the plan, then switch to auto-accept edits and let it run.
Power-user tip: have a second Claude review the plan "as a staff engineer" before executing. When it
goes wrong, go *back* to plan mode instead of correcting mid-stream.
**15 min:** next Trace Trimmer feature — plan first, read the plan, then execute.

### 4. `/clear` between unrelated tasks, and name the session you leave  `[A]`
Every request re-sends the whole conversation, so a session carrying three old tasks pays for all
three on the fourth. `/clear oauth-migration` names the session so you can resume it by name
(`claude --resume <name>`). Cheapest habit on this list.
**2 min:** start doing it. Check `/usage` once to see where your usage actually goes.

### 5. Ask for *evidence*, not "done"  `[A]`
"All tests pass" tells you nothing. Ask for the command it ran and the output, or a screenshot. For
a session you were not watching, that output is the only evidence that exists. Also: `/verify` makes
Claude build and run the app and look at the result, which catches what tests miss.
**0 min:** add "show me the command you ran and its output" to how you close a task.

### 6. A reviewer subagent that *cannot* edit  `[A]`
A 6-line file at `.claude/agents/reviewer.md` with `tools: Read, Grep, Glob` gives you a reviewer
that never saw your conversation and physically cannot change code. The restriction is enforced by
the harness, not requested in a prompt. Note: delegating the *same* task to a subagent does not make
the answer better — a *fresh reviewer* is the thing that helps.
**10 min:** create it, then ask Claude to "have the reviewer compare the diff against SPEC.md,
report only gaps that affect correctness, skip style".

### 7. Keep CLAUDE.md short, and stop describing your architecture in it  `[A]`
It loads every session and costs tokens every turn — keep it under ~200 lines: commands,
conventions, gotchas. Claude reads the repo itself, so only write down what is *not* in the repo.
Scope anything path-specific to a subdirectory CLAUDE.md or a `paths`-scoped rule.
**10 min:** run `/doctor`, then cut CLAUDE.md to commands + conventions + gotchas.

### 8. Git worktrees for genuinely parallel work  `[A]`
`claude --worktree <name>` starts a session in an isolated worktree (add `--tmux` for its own
session); a subagent gets the same with `isolation: worktree` in its frontmatter. Two Claudes in one
checkout is the most common way to corrupt a day's work.
**10 min:** try one worktree session on an independent Trace Trimmer task. Only after tip 1 is in
place — parallelism multiplies unverified output.
*Gated on Q1 (needs local CLI).*

### 9. `/effort` instead of "think harder"  `[A]`
Effort is a real control (low → max, plus auto); `think hard`/`be thorough` are just prompt text.
Use `xhigh` for hard agentic work and `max` sparingly for difficult debugging — they burn limits
faster. `ultrathink` still works for a single turn.
**1 min:** learn the command; use it the next time you are stuck on a bug.
*Check Q9 before pushing this.*

### 10. `/code-review` and `/simplify` on your own diffs  `[A]`
`/code-review` reviews the diff in a fresh subagent that never saw the conversation. `/simplify`
runs parallel agents over changed code for reuse, quality, efficiency and CLAUDE.md compliance.
Both are already installed in your sessions.
**5 min:** run both on the next Trace Trimmer change before you ship it.

### 11. Scheduled cloud routines for the recurring stuff  `[A]`
`/schedule` runs cloud jobs that keep going with the laptop shut; `/loop 5m /babysit` runs a local
recurring task for up to 3 days. John already has one routine — the pattern generalises (daily
summary of yesterday's commits, a weekly dependency/security sweep).
**15 min:** pick *one* recurring chore and schedule it. John schedules it himself, at a time that
does not collide with paid work.

### 12. Pre-approve safe commands instead of clicking "allow" all day  `[A]`
`/permissions` takes wildcards like `Bash(python -m pytest *)`, and the allowlist can be committed
to `.claude/settings.json`. `/sandbox` adds file and network isolation when you want to let a run
off the leash safely.
**10 min:** add the 5 commands you approve most often. (`/fewer-permission-prompts` will find them
for you from your transcripts.)

### 13. Fix the broken Atlassian connector, or drop it  `[A]`
It is currently failing on the deprecated v1 SSE endpoint. A dead connector is worse than none: it
silently removes Jira/Confluence from everything Claude could otherwise do for you.
**5 min:** reconnect it to `https://mcp.atlassian.com/v2/mcp` and redo OAuth — or disconnect it.
*Gated on Q8.*

### 14. A `PostToolUse` hook that formats after every edit  `[A]`
Deterministic auto-format on `Edit|Write` stops style-only CI failures and review noise. Same
family as tip 1: anything that must happen *every time* belongs in a hook, not in CLAUDE.md.
**10 min:** add it to the project you edit most.

### 15. `SessionStart` + `PostCompact` hooks to stop re-explaining context  `[A]`
`SessionStart` loads context at the beginning of every session; `PostCompact` re-injects key
instructions after compression, which is where long runs usually drift.
**15 min:** one small script that prints the current task state into the session.

### 16. Output styles for learning, not just doing  `[A]`
"Explanatory" explains the why; "Learning" coaches you through changes (set in `/config`). Also: ask
for an HTML presentation or ASCII diagram of unfamiliar code or a protocol — directly useful for
CAN-bus internals.
**5 min:** try Explanatory for one session on a part of the stack you do not know well.

### 17. Treat the agent's own manual testing as a first-class pattern  `[C]`
Simon Willison's *Agentic Engineering Patterns*: tell the agent up front how to run the tests
("`uv run pytest` is my test framework"), and let it drive the UI itself — Playwright for web, and
the Chrome extension / desktop browser for front-end work — so it iterates against reality instead
of against your description of reality.
**15 min:** write the one-line "how to test this" into CLAUDE.md for Trace Trimmer.

### 18. Review every line you ship, and know what you shipped  `[C]`
Willison, who is about as bullish on agents as anyone, still reviews every line and keeps a record.
The 2026 research cuts the same way: real speedups on routine tasks (~20–56%), larger for less
experienced developers, with a live open question about long-term maintainability and technical debt
for experienced ones. Speed without review moves the cost to future-you.
**0 min:** a stance, not a task — but it is the stance that keeps the other 20 tips from backfiring.

### 19. Mobile + remote control, so thinking time is not lost time  `[A]`
Code tab in the Claude app; `/remote-control` drives a local session from the phone or web;
`claude --teleport` moves a cloud session onto your machine. For someone commuting between an
engineering job and a conservatoire, this converts dead time into supervised agent time.
**10 min:** set up remote control once and start one task from the train.
*Fits his `🚆Todo on the go` habit.*

### 20. Point Claude at the logs, not at your description of the logs  `[A]`
For a CAN/diagnostics person this is the native move: hand it the trace file or the docker logs and
let it find the pattern. Same for bugs arriving over Slack/mail — paste the thread and say "fix".
**10 min:** next weird trace, give Claude the file instead of a summary of the file.

### 21. Capture corrections into memory so you stop repeating them  `[A]`
`/memory` saves preferences and corrections per repo. The power-user habit: after every mistake, ask
Claude to write the lesson into CLAUDE.md (or memory) so the same mistake cannot recur.
**5 min:** turn the last three corrections you made into one CLAUDE.md "Gotchas" section.

### 22. Let the LLM summarise the week; keep the reflection and the decisions human  `[C]`
The consistent pattern across Obsidian/PKM practitioners: AI reads the week's notes and surfaces
themes, patterns and *one* question; the human writes the reflection and makes the goal calls. It
fits `✨Goal Reviews` + `❤Gratitude Journal` + `♦Add to Obsidian` without replacing them.
**15 min:** once a week, hand Claude the week's notes and ask for themes + one question — then
answer the question yourself, in your own words.
*Gated on Q11/Q12.*

### 23. Spaced-repetition skill for things you are actually learning  `[A]`
Documented power-user pattern: a skill where you explain your understanding and Claude asks the
follow-ups that expose the gaps. Transfers directly to jazz theory and Dutch vocabulary, both of
which John already tracks in TickTick.
**15 min:** one `SKILL.md` that quizzes you from a list you paste.
*Gated on Q14.*

### 24. `--bare` and `claude -p` for scripted one-shots  `[A]`
`--bare` skips auto-discovery of CLAUDE.md, settings and MCPs, so `claude -p` and SDK calls start
much faster; pass what you need explicitly. The route from "Claude helps me do it" to "it happens
without me".
**15 min:** wrap one repetitive chore in a `claude -p` script.

---

## Delivered

### 1. Give Claude a pass/fail check, then enforce it with a Stop hook — *delivered 2026-11-30*  `[A]`
