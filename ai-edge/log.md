# Daily tip log

One tip per day, delivered with the morning email review. Newest first.
Logged so later runs never repeat a tip and can follow up on whether it stuck.

---

## Day 1 — 2026-12-10

### Tip: you already wrote a hook. Stop writing it in prose.

In your Trace Trimmer task "reduce start-up time", you wrote:

> "Make a rule that will definitely see whenever I start claude in this folder that the start-time must always be under 1 second. Test this each time you make a change. If it doesn't fulfill this requirement, you must keep trying until you do fulfill this requirement."

That is exactly the right instinct, aimed at the wrong layer. Written as task text it's a *guideline*, and Claude is allowed to decide a guideline doesn't apply today. Anthropic's current best-practices page is blunt about this: **"If something has to happen every time, make it a hook, a deny rule, or a managed setting. `CLAUDE.md` is for guidelines, and Claude is allowed to decide a guideline doesn't apply."**

The same page names the single biggest reliability lever as giving Claude something that comes back **pass or fail**: *"Claude stops when the work looks done. If it has nothing to run that tells it whether the work actually is done, 'looks done' is all it has to go on. In practice that makes you the test suite."*

You have something rare here: a requirement with a real number on it (4s → under 1s). That makes it mechanisable.

**The 10-minute version.** Open Claude in the Trace Trimmer folder and paste:

```
Before changing any code: write me a script at .claude/check-startup.sh that measures
cold start-up time and exits non-zero if it is 1.0s or more. Decide where "started"
ends (first window painted, or main init returning) and tell me which you picked and why.
Print the measured time to stderr so I can see it.

Then wire it as a Stop hook in .claude/settings.json so you cannot end a turn while it
fails, and add one line to CLAUDE.md with the command to run it.

Run it once on the current code and show me the actual number. Don't optimise anything yet.
```

The Stop hook is four lines:

```json
{
  "hooks": {
    "Stop": [
      { "hooks": [ { "type": "command", "command": ".claude/check-startup.sh || exit 2" } ] }
    ]
  }
}
```

Exit code 2 is what blocks the stop; whatever the script prints to stderr comes back to Claude as the reason it isn't finished. From then on the requirement is enforced by the harness, not remembered by the model. *(Guard rail: if the hook blocks 8 stops in a row with no tool call between, Claude Code overrides it and ends the turn — so a genuinely impossible target won't hang forever, it'll come back and tell you.)*

**Why this one first.** It's the highest-leverage change available to you because it's reusable: the next time you write "and make sure X stays true", the answer is the same shape. And note the deliberate ordering — build the check *before* the optimisation. That way the 4s baseline is measured rather than assumed, and the change that follows can run unattended.

**Status:** delivered. Not yet confirmed done.

### Questions asked today
- Q1 — Trace Trimmer language/framework, and does it have any tests?
- Q2 — Which Claude surfaces do you use (terminal / desktop / web / mobile)?
- Q3 — Does Trace Trimmer have a CLAUDE.md yet?

### Note for tomorrow
Tip 2 in the queue is deliberately a *don't*: several of the multi-agent patterns he named as goals
("assigning roles", "continuously working", subagents for context) are on Anthropic's retired-advice
list. Worth landing early, before he spends 15-minute budgets building the wrong thing.
