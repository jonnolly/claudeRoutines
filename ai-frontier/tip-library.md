# Tip library — ranked, tailored, each ≤15 min to act on

Sourced from current agentic-engineering consensus (spec-driven development, plan→implement→verify
loops, external verification, context hygiene, subagents/roles) and filtered to what John is
*not already doing*. Delivered tips move to `tip-log.md`.

## Tier 1 — reliability & speed on the engineering work that pays
1. **(DELIVERED 2026-12-24)** Turn the prose rule in the Trace Trimmer task into a committed
   `CLAUDE.md` rule + a one-command check. Standing constraints belong in the repo, not retyped
   per task; an agent that can run a pass/fail check self-corrects, one that can't just asserts.
2. **Write the acceptance check before the feature.** For each of the 7 open Trace Trimmer items,
   give Claude the check first ("a `can_log_10.105.60.1_1759879140_1759880340` file must yield
   start=…, end=…"), then the task. Spec-as-contract: done is defined before work begins.
3. **Fresh-context reviewer.** After a change, spawn a subagent that sees only the diff and the
   requirement, never the reasoning that produced it. Self-review by the author-context is the
   weakest link in agentic coding.
4. **Plan mode before anything multi-file.** Make it produce a written plan you approve, then
   execute. Cheapest way to stop a 40-minute wrong turn.
5. **`/clear` between unrelated tasks; keep `CLAUDE.md` short.** Only facts Claude can't read from
   the code. Long rule files degrade every session's attention.

## Tier 2 — parallelism & roles (his stated interest)
6. **Two worktrees, two agents.** One on a feature, one on a bug, separate `git worktree` dirs so
   they never collide. The real unlock of "multiple agents" is parallel *disk*, not parallel chat.
7. **Role-named subagents as committed files** (`.claude/agents/reviewer.md`,
   `trace-format-expert.md`) so the role persists instead of being re-described.
8. **Skills over CLAUDE.md for procedures.** Release steps / trace-file format knowledge as a
   skill that loads only when used.
9. **Headless/batch runs for the research queue** — the `@claude` backlog answered overnight, not
   in a chat he has to attend.

## Tier 3 — leverage beyond code
10. **Productise the internal tool.** Trace Trimmer-style utilities are exactly what Upwork/
    Codementor clients pay for; a public repo + README is a portfolio asset built from work
    already done.
11. **Routine that drafts Upwork proposals** from his CV + a job post, since those items stalled
    in Oct.
12. **Transcription/practice-log routine** feeding Obsidian + Anki (music study, not code).
13. **Decision memos for the big open life calls** (house, Utrecht move, retirement allocation):
    Claude writes the memo, he decides — stops them living as vague `@claude` items for months.

## Deliberately excluded
- Generic "use AI more" advice, model-benchmark news, anything needing >15 min, and anything he
  demonstrably already does (writing prompt-shaped specs, queueing research, using connectors).
