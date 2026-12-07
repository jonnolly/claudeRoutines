# Research notes — effective AI use

Raw material for tips. Each run appends; items graduate to `tip-backlog.md` only if they beat
what's already ranked there and pass the ≤15-min filter.

## 2026-12-07 — first sweep

### Primary sources (Anthropic engineering)

- **Effective context engineering for AI agents** (Sep 2025) — context engineering as successor
  to prompt engineering: less about finding the right words, more about choosing the
  configuration of context that yields the behaviour you want. Tools should be token-efficient.
  Introduces **just-in-time retrieval**: keep lightweight identifiers, load data at runtime.
  https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents
- **Writing effective tools for agents — with agents** (Sep 2025) — tool descriptions are loaded
  into context, so prompt-engineering the descriptions is one of the highest-leverage fixes.
  Effective tools are clearly defined, use context judiciously, and combine well.
  https://www.anthropic.com/engineering/writing-tools-for-agents
- **Steering Claude Code: when to use CLAUDE.md, skills, hooks and subagents**
  https://claude.com/resources/articles/steering-claude-code-skills-hooks-rules-subagents-and-more

### Community consensus (blogs/guides — treat as consensus, not authority)

Picking the primitive:
- **CLAUDE.md** → standing facts. **Skills** → repeatable procedures, load on demand.
  **Subagents** → isolated noisy work, separate context, return a summary.
  **Hooks** → things that must happen every time (model choice can't be relied on).
  **MCP** → reaching external systems.
  Practical rule: start with CLAUDE.md, add skills, reach for subagents/hooks on specific need.
- Docs reportedly suggest **starting with 3–5 subagents**, since each costs a full context window.

Subagents, honestly:
- Real benefit is **context isolation** — 20 reads + 12 greps + 3 dead ends stay in the child's
  window; only the conclusion returns. Test: will I need the output again, or only the conclusion?
- **Fan-out has a cost.** Eight subagents returning detailed reports = eight reports in your
  window. Fan-out only saves context if you also constrain what comes back.
- Subagents **don't inherit your conversation**, the files already read, or skills already
  invoked — restate constraints in the delegation prompt. Built-in Explore/Plan agents
  reportedly skip CLAUDE.md and git status entirely.
- **Subagents are for reading and review, not architecture/deciding.**
- Specific beats generic: feature-specific subagents outperform a general "qa" or "backend
  engineer" agent.
- Cost control: cheap model for search/triage, strong model for planning and review.

Session hygiene:
- `/clear` between unrelated tasks; `/compact` with a focus instruction to keep a long session
  on track. One widely-repeated rule of thumb: quality degrades past ~40% context; wrap up by 60%.

Verification (the thread running through everything):
- "An agent that cannot check its work will confidently hand you code that does not run."
- **Spec-driven development**: write intent + acceptance criteria in plain language before the
  plan; the acceptance criteria then become the tests the agent must pass. Enforcement should be
  *executable* so tests fail on drift. Verify at each step and tighten the spec when
  verification surfaces a gap. Tools repeatedly referenced: Spec Kit, OpenSpec, BMAD-METHOD, Kiro.
- 2026 arXiv work on spec-driven agentic development argues for independent multi-agent
  verification under human sign-off.

### How this maps onto John

- He **already does** spec-with-acceptance-criteria by instinct (Trace Trimmer start-up task).
  The gap is *executable* enforcement — a check command, not more prose.
- The multi-agent/role-assignment ideas he raised himself are the ones the research is most
  lukewarm on for a solo operator at 15 min/day. Parked with reasons, not dismissed.
- Just-in-time retrieval is a genuine fit: CAN traces are large files.

### Sources
- https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents
- https://www.anthropic.com/engineering/writing-tools-for-agents
- https://claude.com/resources/articles/steering-claude-code-skills-hooks-rules-subagents-and-more
- https://www.openhands.dev/blog/claude-code-best-practices-agentic-coding
- https://smartscope.blog/en/generative-ai/claude/claude-code-best-practices-advanced-2026/
- https://crystl.dev/blog/claude-code-subagents-best-practices/
- https://arihantdeva.substack.com/p/hooks-vs-skills-vs-subagents-picking
- https://chudi.dev/blog/claude-code-skills-vs-subagents
- https://www.designnews.com/embedded-systems/a-practical-guide-to-spec-driven-development-with-ai
- https://arxiv.org/pdf/2608.20341
- https://arxiv.org/pdf/2608.17177
