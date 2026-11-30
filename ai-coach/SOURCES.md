# Source base

Primary sources first. Re-check the `[A]` ones every few weeks — the tooling changes fast and the
community posts go stale quickly (and several that *claim* to be Anthropic are not).

## Primary (Anthropic / Claude docs)

- [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices) — the spine of
  this backlog. Deterministic vs non-deterministic instructions; "give Claude a check to run";
  subagent costs; what you can stop doing.
- [Claude Code power user tips](https://support.claude.com/en/articles/14554000-claude-code-power-user-tips)
  — worktrees, `/batch`, plan mode, `/effort`, hooks, `/loop`, `/schedule`, remote control.
- [Steering Claude Code: CLAUDE.md, skills, hooks, subagents](https://claude.com/resources/articles/steering-claude-code-skills-hooks-rules-subagents-and-more)
  — the decision framework for which mechanism to reach for.
- [Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
  — up-front context vs just-in-time retrieval.
- [Hooks reference](https://code.claude.com/docs/en/hooks) · [Subagents](https://code.claude.com/docs/en/sub-agents)
  · [Scheduled routines](https://code.claude.com/docs/en/routines) · [Costs](https://code.claude.com/docs/en/costs)

## Practitioner

- Simon Willison, [Agentic Engineering Patterns](https://simonwillison.net/guides/agentic-engineering-patterns/)
  (2026, ongoing) — how coding agents work, agentic manual testing. The most respected
  non-vendor voice on this; still reviews every line he ships.
- [Context engineering for coding agents](https://martinfowler.com/articles/exploring-gen-ai/context-engineering-coding-agents.html)
  — martinfowler.com / Thoughtworks.

## Research (treat with care — several 2026 items are preprints)

- Demirer et al. 2026 (Microsoft/GitHub Copilot field study): ~26% more weekly completed tasks,
  larger effects for junior and newly hired developers.
- METR 2026 follow-up: ~19% gain with continued exposure; METR itself flags selection effects.
- Systematic review, June 2026: 20–56% faster on routine coding tasks, moderated by the overhead of
  checking AI output.
- Counterpoint, arXiv 2026: a "productivity–experience paradox" and added technical-debt /
  maintenance burden for experienced developers. Relevant to tip 18.

## Deliberately not chased

Third-party "Claude Code 2026 guide" blog posts. High volume, low reliability, frequently
contradicting the docs and each other. Used only as a pointer to a primary source.
