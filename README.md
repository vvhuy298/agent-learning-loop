<div align="center">

# Agent Learning Loop

A local tool that reads coding-agent session logs, uses a model to find recurring mistakes, and writes new rules to the instruction file after manual approval.

[Read the engineering notes →](https://vvhuy298.github.io/agent-learning-loop/)

![Test count 63 on Node 20](https://img.shields.io/badge/test%20count-63%20%C2%B7%20Node%2020-2f6f4e?style=flat-square)
![Narrative cap 6,000 characters per session, design target](https://img.shields.io/badge/narrative%20cap-6%2C000%20chars%20%C2%B7%20design%20target-eb6c36?style=flat-square)
![Human approval required](https://img.shields.io/badge/apply-human%20approved-2d3142?style=flat-square)

</div>

---

**Status:** Local prototype. Tested on synthetic sessions only; redaction and loopback-only binding are not wired in yet.

**My role:** I designed and built the tool alone, working from a written plan. I wrote the scanner, the analyzer prompts, the applier, the server and the front end, and I found the defects listed below myself. The full breakdown is in [My role](https://vvhuy298.github.io/agent-learning-loop/#role).

> This repository is the public write-up of a tool I designed and built. It covers the architecture, the trade-offs and the defects I found in review. I built it in one day from a written plan (29 commits, Not verified), and the later redesigns are in section 06 of the engineering notes. The source code is not published. The tests use synthetic sessions, and the repository holds no record of what the tool found on real logs, so this page makes no claim about that.

## Why I started building it

A coding agent improves only when someone edits its instruction file, and those edits come from memory after a bad session. The evidence is already on disk as one JSONL log per session, but nobody reads a month of them. My first detector scored user messages against 30 correction phrases (Design target) and only sent the hits to a model. It could see only mistakes I had complained about, and its phrase list matched substrings, so a three-letter Vietnamese word for "wrong" fired inside the English word "said".

## How it works now

Instead of filtering by keywords, the tool summarizes each session, including the names of the tools the agent called, into a short narrative. It asks the model for causes that recur, and a person approves each finding before the file is edited.

<p align="center"><img src="docs/diagrams/loop.png" alt="Loop: session logs are read by a scanner, summarised by an analyzer that calls a local agent CLI, stored as pending findings, reviewed in a UI, and written by an applier into a marked block of the instruction file after a backup." width="100%"></p>

| | |
|---|---|
| **Scanner** | Parses JSONL line by line, keeps sessions with at least 3 user entries, tracks files by path and modification time, and on a resumed file analyzes only the new messages. |
| **Analyzer** | Builds a narrative capped at 6,000 characters per session, sends 5 sessions per call, and keeps up to 5 findings per reply (all Design target). The plan set 5 sessions per call and 5 calls per scan to limit calls on a shared quota. The 6,000 and the 3-entry minimum are first guesses that I did not measure (Design target). |
| **Review** | Each finding is approved, edited or skipped in a web page. The server re-checks the status when you apply. |
| **Applier** | Copies the whole file into SQLite, optionally merges rules with a second model call, and rewrites only the block between two markers. |

## From log file to model call

<p align="center"><img src="docs/diagrams/filter.png" alt="Filter: parse the log, skip unchanged analyzed files, trim resumed sessions to the new tail, drop sessions with fewer than three user entries, build a capped narrative, send in batches of five." width="100%"></p>

## From finding to written rule

<p align="center"><img src="docs/diagrams/guard.png" alt="Guard: a pending finding is reviewed, optionally previewed, applied after a backup, merged and written between markers, with a rollback that restores the backup." width="100%"></p>

## Choices I made along the way

| Decision | Instead of | Why |
|---|---|---|
| Spawn the agent's CLI, prompt on stdin | Direct API with a stored key | Reuses an existing login, no secret in this tool. |
| Whole-session narrative with tool names | Keyword-triggered excerpts | Catches process errors and silent wrong assumptions even when I never complained. |
| Recurring causes, max 5 per call | One finding per incident | One cause behind several symptoms gives one rule to review. |
| Batches of 5 until done | One call with a cap | The cap left sessions unscanned. Recurrence across batches is lost. |
| File path and mtime, analyze the tail | Content hashes or re-analysis | A stat call is cheap and the stored message count is the offset. |
| Status machine, server-side re-check | Auto-apply by severity | Model-assigned severity is unreliable, and a bad rule affects every future session. |
| Marked block, backups as DB rows | In-place edits, backup files | Keeps parsing simple, lists backups in one query, and leaves no backup files on disk. |

## Engineering highlights

- **A cap bug that lasted 46 minutes.** The 16:15 rewrite changed the session limit from batch size times calls to calls alone, so a scan saw 5 sessions instead of 25. Fixed at 17:01.
- **A setting that vanished.** I added the merge switch to the TypeScript config and forgot the Zod schema. Zod strips unknown keys, so the merge pass never ran for 14 minutes of history.
- **De-duplication.** Existing rules go into the prompt, findings with word overlap above 0.8 (Design target) get a warning in the review page, and a merge pass runs on apply. If the model call fails or returns nothing usable, the approved rules are appended. The 0.8 comes from the first analyzer commit and was never tuned.
- **Three writer defects found on synthetic input.** The writer adds a heading on every apply, the parser drops text after the end marker, and the redactor's key pattern misses keys with hyphens after the prefix.

## What I tested

- **63 test cases** (Test count) in five Vitest files: instruction-file writer 21, keyword detector 15, session parser 14, scan pipeline 7, apply pipeline 6. With Node 20 the run printed `Tests  63 passed (63)`. Under Node 24, 13 fail because the better-sqlite3 binding was built for Node 20; the other 50 never open SQLite.
- The model client and log source are mocked, the database is in memory, and fixtures are four small synthetic sessions.
- Not tested: the merge pass, the redactor, the narrative builder, the optimizer, rollback and the resume offset.

## Privacy

Tool results are stripped before prompting, raw logs are not stored in SQLite, and the tool holds no API keys. It runs on the developer's own machine. The redactor is written but nothing calls it yet, and the server is not bound to the loopback address. Both are listed under [known limits](https://vvhuy298.github.io/agent-learning-loop/#limits).

## Stack

`TypeScript` · `Node.js` · `Express 5` · `SQLite (better-sqlite3)` · `Zod` · `React 19` · `Vite` · `Tailwind 4` · `TanStack Query` · `Commander` · `Vitest` · `pnpm` · `Turborepo`

## Contents

| Path | What |
|---|---|
| [`docs/index.html`](docs/index.html) | The full engineering notes, published with GitHub Pages |
| [`docs/diagrams/`](docs/diagrams) | Diagram images used above |

---

<sub>© 2026 Huy Văn. Text and diagrams are licensed under <a href="LICENSE">CC BY 4.0</a>.</sub>
