<div align="center">

# Agent Learning Loop

**A local tool that reads coding-agent logs, finds mistakes that repeat, and writes a rule only after a person approves it.**

[Read the case study →](https://vvhuy298.github.io/agent-learning-loop/)

</div>

---

**Status:** Local prototype, tested on synthetic sessions only.

**My role:** I designed and built it alone from a written plan: log scanner, prompts, rule writer, server and front end.

This repository holds the write-up. Source code and customer details are not published.

<p align="center"><img src="docs/diagrams/loop.png" alt="Loop: session logs are read by a scanner, summarised by an analyzer that calls a local agent CLI, stored as pending findings, reviewed in a UI, and written by an applier into a marked block of the instruction file after a backup." width="100%"></p>

## Key figures

| 1 day | 63 / 63 | 5 | 0 |
|---|---|---|---|
| Plan to working version | Tests pass on Node 20 | Sessions per model call | API keys stored |

Whether the rules make the agent better has not been measured yet.

## Hard problems

| Problem | Solution |
|---|---|
| **Mistakes nobody reported** | Keyword search only finds complaints. The model now reads a short story of each session, including which tools the agent used. |
| **A model near the rule file** | Findings start as pending. The server checks the approval again and saves a full backup before it applies a rule. |
| **Logs full of private content** | Tool arguments and results are dropped before anything goes to the model. User messages are cut to 500 characters. |
| **Logs that keep growing** | The tool remembers how far it read, so a resumed session sends only its new messages. |

## Which sessions reach the model

<p align="center"><img src="docs/diagrams/filter.png" alt="Filter: parse the log, skip unchanged analyzed files, trim resumed sessions to the new tail, drop sessions with fewer than three user entries, build a capped narrative, send in batches of five." width="100%"></p>

## From finding to written rule

<p align="center"><img src="docs/diagrams/guard.png" alt="Guard: a pending finding is reviewed, optionally previewed, applied after a backup, merged and written between markers, with a rollback that restores the backup." width="100%"></p>

## Limits

- Redaction of emails, tokens and paths is written but not connected yet.
- The rule optimizer still edits the file without a backup or a review step.
- If a model call fails, its sessions are not retried.
- Text below the marked block is lost on the next write.
- The server has no login. Use it on your own machine only.

## Stack

`TypeScript` · `Node.js` · `Express 5` · `SQLite (better-sqlite3)` · `Zod` · `React 19` · `Vite` · `Tailwind 4` · `TanStack Query` · `Commander` · `Vitest` · `pnpm` · `Turborepo`

---

<sub>© 2026 Huy Văn. Text and diagrams are licensed under <a href="LICENSE">CC BY 4.0</a>.</sub>
