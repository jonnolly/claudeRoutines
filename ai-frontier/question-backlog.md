# Question / tip backlog — highest value on top

Each item is scoped to fit a **15-minute window**. Anything bigger is split or parked.
`V` = value to throughput/reliability (1-5). `E` = effort in minutes. Ranked by V÷E.
Items only leave `Queued` when they've been delivered as a daily tip.

| # | Question to put to John | Why it's high value | V | E | Status |
|---|---|---|---|---|---|
| 1 | Does Trace Trimmer have a `CLAUDE.md` with the exact run/build/test commands, and one script that returns pass/fail? | He is re-typing conventions and verification wishes into every task. Installing it once removes that work permanently and stops regressions silently landing. | 5 | 10 | **Delivered 2026-12-17** |
| 2 | Where does the money actually come from right now — New Electric, music, or Trace Trimmer as a product? | Every later tip should aim at the paying surface. Cheapest question with the largest effect on the whole series. | 5 | 2 | **Asked 2026-12-17** |
| 3 | Specs live in TickTick, code lives in the repo. Move the Trace Trimmer backlog into the repo as a `TODO.md`/issues so Claude can read it unaided? | Today Claude can't see the backlog; he copy-pastes each spec. With it in-repo, "pick the next item and implement it" becomes one sentence. | 5 | 12 | Queued |
| 4 | Use **Plan Mode** (`shift+tab`) before any Trace Trimmer change touching file parsing? | Parsing changes are where silent breakage hides. A plan read before execution costs 2 min and catches wrong assumptions before edits land. | 4 | 5 | Queued |
| 5 | Start using `/clear` between unrelated tasks instead of one long session? | Context fills → quality degrades. Most-cited, least-practised habit; costs nothing. | 4 | 3 | Queued |
| 6 | Set up one **subagent for review** — implementation in the main thread, an independent reviewer agent that never saw the implementation reasoning. | His stated interest ("multiple agents, roles"). The highest-yield 2-agent pattern: a reviewer with fresh context catches what the author rationalised. | 4 | 12 | Queued |
| 7 | A `/skill` that packages the Trace Trimmer release check (startup <1s, trim correctness on a fixture trace). | Turns the repeated manual "did I break it" into something Claude runs itself every time. | 4 | 15 | Queued |
| 8 | Keep a fixture CAN trace + expected output in the repo as a golden-file test. | Gives every future change an objective pass/fail. Prerequisite for most of the above actually biting. | 5 | 15 | Queued |
| 9 | Point Claude at the Obsidian vault for work context (read-only). | Decisions and domain notes already written once become reusable context instead of re-explanation. | 3 | 10 | Queued |
| 10 | Which model for which job — reasoning-heavy refactors vs. quick edits, and when Fast Mode pays. | Cheap speed win once, applies to every session afterwards. | 3 | 8 | Queued |
| 11 | Music study: use AI for transcription checking / practice-plan generation from the Zuyd syllabus? | Only personal-development item with a real time return; study load is the binding constraint on everything else. | 3 | 15 | Queued |
| 12 | Artifacts terminate Jan 7 — is the download already scripted, or still manual? | A deadline with data loss attached (already a TickTick task due Dec 23). Worth one tip nearer the date. | 3 | 10 | Queued (raise ~Dec 29) |

## Parked — valuable but over the 15-minute line

- CI on PRs running the same verification chain as local (worth it only once #7/#8 are stable).
- Continuously-running agents / background task loops — real but needs a stable test suite first,
  otherwise it just produces unverified churn at speed.
- A TickTick → repo sync routine (John schedules his own routines; propose only when #3 has landed).
