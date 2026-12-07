# Inbox triage routine – state

Checklist artifact (reuse every run, publish `inbox-triage.html` with this URL):
https://claude.ai/artifact/QiAFYtCvKUVxNHuYkUtyMQ

Database (via ArtifactData):
- `items/<gmail threadId>`: {run, category: Urgent|Action|FYI|Low, kind: person|automated|newsletter, done, subject, from, date, summary, draft?, viewUrl, draftUrl?}
- `questions/<run date>`: {question, options[], answer (index, set by user), closed, threadIds[]}

Each run, first:
1. Read `items` where done == true: automated/newsletter -> archive (remove INBOX); person -> mark read (remove UNREAD), keep in inbox. Then delete the doc (or keep for history).
2. Read the open `questions` doc: if `answer` set, carry out that option, then set closed: true.
3. Then triage new mail, backlog clean-up, add new items + one new question.

## Run log
- 2026-12-03: first run. Archived 3 TLDR (>2d, not relevant), 3 merged-PR notices, 4 Jira field-update notices (18 Nov), 2 old Hydac ticket notices, 1 Outlook test msg.
  Kept TLDR for relevance: Claude Ship (24 Nov), Claude Code review process (27 Oct), Claude orchestrator / Gmail MCP send restrictions from 1 Feb (27 Nov).
  Draft created: reply to Mahmoud Souabni. Question asked: internship applications.
  Candidate future questions: 2022 Flanderijn "Betaal uw achterstand" notice; old Google Chat "messaged you" notices; Hydac offer/dataset threads (2023).
- 2026-12-07: no ticks and no answer on the Dec 3 question (kept open as today's question, no new one added).
  Archived 11 TLDR (1–4 Dec), merged bomBOM PR #53/#54 threads, Jira done/status notices (NEP001-28, NEP007-82, NEP007-83),
  >2-week automated: Confluence reminder, Nmbrs payslip notice, NEP007-133, Atlassian billing reminder, Jorge chat notice (Nov).
  Kept TLDR 1a2419a8b6f2aad6 (AI attack surface / honeytokens). Draft to Adarsha created (NEP006-134 PR, HV_INIT time-out, SOC tickets).
  Next backlog candidates: Hydac 2023 noreply threads, NE124-183 assignment, older Google Chat notices, Celso CAN sensors (Sep 2025).
