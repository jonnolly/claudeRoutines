# Tip bank — ranked, researched 2026-12-03

Ranked by expected value **for this user**. `needs:` lists the profile facts required before
delivering, so a future run can skip a tip that doesn't apply yet.
Status: `queued` / `sent YYYY-MM-DD` / `skipped (reason)`

Primary source throughout: Anthropic's official **Best practices for Claude Code**
(code.claude.com/docs/en/best-practices). Third-party blogs were checked and mostly
discarded — they recycle each other and lag the official guidance.

---

## T01 — Give unattended work a pass/fail check, before adding agents
**Status: sent 2026-12-03** · needs: nothing · ~10 min
Anthropic's guidance is blunt: Claude stops when work *looks* done. With nothing to run that
returns pass/fail, "looks done" is all it has — which makes *you* the test suite. The fix is one
command Claude can run itself and read the output of. Then it loops: change → check → fix →
re-check, without you.
Their five questions before any unattended run: (1) does it know what done looks like?
(2) can it check its own work? (3) what's it allowed to touch? (4) what stops it —
`--max-turns`, `--max-budget-usd`, a spend limit? (5) where does the result go and who signs off?
**Why this outranks multi-agent:** parallel agents multiply an unverified loop. A check is the
prerequisite, not the consolation prize. Also: always ask for *evidence* (command + output),
never accept "all tests pass".

## T02 — Give your routines a memory
**Status: queued** · needs: nothing · ~15 min, one-off
Cloud routines fire a stored prompt into a **fresh container every time** — the repo is cloned
new, nothing local survives. Before this run, `claudeRoutines` held only a README, so every
routine restarted cold and could neither build on itself nor avoid repeating itself.
A routine that writes state back to its repo (`git commit && git push`) compounds instead:
"what did I already tell you", "what changed since yesterday", "what's still open". This coach
now does exactly that in `ai-coach/`. Worth retrofitting to every other routine that could
benefit from remembering.

## T03 — The reviewer subagent: the version of "assign roles" that actually pays
**Status: queued** · needs: Q1 (Claude Code), Q4 (repo) · ~10 min
You asked about roles. The one role with a clear, documented payoff is a reviewer that
**never saw how the code was written** and **cannot edit it**. One file:
```markdown
---
name: reviewer
description: Reviews changed files against the spec they were built from.
tools: Read, Grep, Glob
---
You're reviewing code you didn't write. Compare the changed files against the spec,
check every requirement is implemented and listed edge cases have tests,
and report only gaps that affect correctness. Skip style.
```
`tools:` is enforced by the harness, not requested in a prompt — it genuinely can't edit.
Keep **"skip style"**: a reviewer told to find problems always finds something, and fixing every
finding buys you abstraction layers and tests for impossible cases. In-terminal `/code-review`
does the same in a fresh subagent.

## T04 — Effort level is the real "think harder" dial
**Status: queued** · needs: Q1 · ~2 min
`think step by step` / `be thorough` are now **ordinary prompt text, not keywords** — they nudge
within an effort setting but can't lift past it. The dial is `/effort`:
- `high`/`xhigh` — bugs in code you didn't write, flaky tests, schema changes where every reader
  of the old shape must be found
- `low` — brainstorming, first sketches, renames you're reviewing anyway
- `max` — only for a hard problem you're walking away from; it overthinks ordinary tasks
- `ultrathink` in a single prompt when only that message needs the depth
One phrase **does** still work: **`be ambitious`**. Claude reads requests conservatively and
builds the smallest thing that satisfies them; this tells it the scope you were hoping for.

## T05 — Make Claude interview you, then build from the spec in a fresh session
**Status: queued** · needs: nothing · ~10 min
For anything you haven't fully thought through:
> "I want to add X but haven't thought it through. Interview me until you could write the spec,
> then write it to SPEC.md."
Claude comes back with multiple-choice questions about exactly the parts you left vague, and
keeps going until the answers add up to a spec. Then **start a fresh session to build from it** —
clean context plus a written definition of done. `SPEC.md` is also what you point the reviewer
at later (T03). This is probably the highest-value habit on the list for solo shipping, and it
works identically in web chat.

## T06 — MCP connectors cost context even when unused (and one of yours is dead)
**Status: partly sent 2026-12-03 (the dead connector)** · needs: nothing · ~5 min
Connected servers "add their tool names and instructions to the context even when you're not
using them". You have Gmail, TickTick, Atlassian and visualize connected — Atlassian currently
**failing** on a deprecated transport. Prune to what each routine actually needs; `/mcp` in a
session toggles a server off without removing it.

## T07 — Hooks for the rules that can't have exceptions
**Status: queued** · needs: Q1 (Claude Code), Q5 · ~15 min
Rule of thumb from the docs: *"If you keep adding emphasis to a CLAUDE.md line and Claude still
misses it, that's a sign the line belongs in a hook."* And the reverse — *"if you have hooks for
things that are only preferences, delete them."*
`CLAUDE.md` is non-deterministic (Claude decides). Hooks, deny rules and managed settings are
deterministic (the harness enforces). A `Stop` hook exiting 2 sends Claude back to work until
the typecheck passes; it gives up after 8 consecutive blocks.
Note `IMPORTANT` doesn't fix an ignored line — the file's either too long or the rule belongs in
a hook.

## T08 — Keep CLAUDE.md short, and only write what Claude can't see
**Status: queued** · needs: Q4, Q5 · ~10 min
Every line is loaded into **every** session and spends attention on every task. The test before
writing anything down: *could Claude find this by reading the code, and would it actually look?*
Both yes → leave it out. Keep: exact test/typecheck/lint commands, misleading code (a dead-looking
dir that's live; an old pattern not to copy), decisions that aren't in the repo, anything you've
corrected twice. Under ~200 lines. `/init` drafts it, then the work is mostly deleting;
`/doctor` suggests cuts; `/doctor prompt-audit` flags contradictions and stale instructions.
Path-scoped rules go in `.claude/rules/*.md` with a `paths:` filter so they load only where
relevant. Personal preferences → `CLAUDE.local.md`, gitignored.

## T09 — Measure one real task, because the feeling of speed is unreliable
**Status: queued** · needs: Q11 · ~5 min to set up
METR's randomized trial (July 2025, 16 experienced OSS devs, 246 tasks on mature repos) found
developers were **19% slower** with AI while estimating they'd been **20% faster** — a ~39-point
perception gap. Honest caveat: METR now labels that result historical, and a Feb 2026 follow-up
found some evidence of speedup, though with selection effects and data METR itself calls
unreliable. So don't take −19% as today's truth.
The durable lesson is the **perception gap**, not the number: self-reported speedup is not
evidence. Time one recurring real task, with and without, once. That single data point beats
months of vibes — and tells you whether this coaching routine is earning its 15 minutes.

## T10 — Budget for the verification tax
**Status: queued** · needs: Q4 · ~5 min
DORA's term for where the saved time goes: generation gets cheap, so the time reappears as
*auditing output and refining instructions*. Their 2025 survey found higher AI adoption
associated with **lower delivery stability** (~25% more adoption → ~7.2% less stability), and
~39% of developers trusting AI output "a little" or "not at all". Their recommended offset is
automated checks on every push — tests, lint, policy. Which is T01 again, from a different
direction. (No 2026 annual DORA report exists; they cancelled the survey in Sept 2026. Treat
2026 "DORA" blog figures with suspicion.)

## T11 — /clear between unrelated tasks
**Status: queued** · needs: Q1 · ~1 min
Every request re-sends the whole conversation, so a session carrying three unrelated tasks
re-reads all three on the fourth — discounted while the cache is warm, full price once it expires
(~1h on a subscription, 5 min on an API key). `/clear` costs nothing. `/clear oauth-migration`
names the session so you can return to it. After **two failed corrections**, `/clear` and write a
better prompt — a third correction just adds two failed attempts for Claude to keep re-reading.

## T12 — Team procedures belong in skills, not CLAUDE.md
**Status: queued** · needs: Q4, Q5 · ~15 min
A skill at `.claude/skills/<name>/SKILL.md` is loaded **only when the task calls for it** — Claude
sees just the name and description otherwise. So a long release runbook doesn't weigh on an
unrelated bug fix. For anything with side effects, set `disable-model-invocation: true` so it
only runs when *you* type `/release`.

## T13 — Headless Claude in a shell loop for bulk mechanical work
**Status: queued** · needs: Q4 · ~20 min
For N near-identical mechanical changes, don't drive them in conversation:
```bash
for file in $(cat files.txt); do
  claude --bare -p "Migrate $file to the new logger API and commit. Reply OK or FAIL." \
    --allowedTools "Read,Edit,Bash(git add *),Bash(git commit *)" \
    --permission-mode dontAsk --max-turns 20
done
```
`--bare` skips hooks/skills/MCP/CLAUDE.md for speed (and needs its own API credentials;
hooks passed via `--settings` won't run under it). `dontAsk` refuses anything not pre-approved.

## T14 — /usage to find where the money goes
**Status: queued** · needs: Q6 · ~3 min
Breaks usage down by skill, subagent, plugin and MCP server, and flags patterns like long context
or frequent cache misses once one passes 10% of usage. The honest way to tell which of your
routines and connectors are earning their keep. Also: a `/loop`, a `/goal` check, and background
subagents all keep spending while you aren't typing.

## T15 — Rewind makes the bold approach cheap
**Status: queued** · needs: Q1 · ~2 min
`/rewind` (or `Esc` twice on an empty prompt) rolls back code, conversation, or both to an earlier
prompt — so trying the ambitious refactor first costs almost nothing. Caveat: checkpoints only
cover files Claude edited with its **own file tools**; a file touched only by a Bash command is
**not** restored. Works alongside git, not instead of it. `Esc` once stops Claude mid-action and
keeps the work so far.

## T16 — Parallel agents and worktrees: the lever to pull *last*
**Status: queued** · needs: Q1, Q4, Q6 · ~20 min
What you asked about, placed honestly. Claude **already** delegates to subagents on its own —
broad searches to Explore, side tasks forked, running in the background. What subagents buy:
parallelism, long output kept out of your main context, fresh eyes, and fewer tools for a
reviewer. What they **don't** buy: *"by default it's the same model (or a smaller one) on the same
task. You get parallelism or a fresh pair of eyes out of it, but not a smarter answer."*
Costs: tokens against the same quota, and sometimes *time* — a fresh subagent must re-gather
context your session already had, so it can be slower. Use `model: haiku` for simple jobs.
True parallel instances in separate git worktrees are for genuinely independent code changes.
Gotchas: worktrees isolate files, **not** databases or external state — scope them to
non-overlapping data; gitignored files like `.env` don't carry over without a `.worktreeinclude`;
define shared contracts (schemas, interfaces, error formats, directory ownership) *before*
fanning out, or you'll merge three incompatible takes.

## T17 — Resist the configuration trap
**Status: queued** · needs: nothing · ~1 min — good as a periodic reset
Straight from the docs: *"The defaults are good enough to leave alone until a task costs more
time, tokens, or interruptions than it should."* And: *"If you ever find yourself at forty of
them, most are probably preferences that Claude could have weighed on its own."*
Every hook and deny rule will eventually fire when it shouldn't, and someone maintains each one.
Given your own stated priority — output over tinkering — this is the tip to re-read whenever this
routine starts feeling like homework. **Delivering this one on a day you're busy is the correct
move.**

## T18 — Apply the interview pattern to your own goal reviews
**Status: queued** · needs: Q7 (want personal tips?) · ~15 min
You already run `✨Goal Reviews` and a `❤Gratitude Journal`. The same interview pattern from T05
works on yourself: *"Interview me about this quarter until you could write my goal review, then
write it to a file."* Multiple-choice questions beat a blank page, and the output is a document
you can diff against next quarter. Also the natural home for the retirement-funds question that
has sat in `🟥Claude questions` since September.
