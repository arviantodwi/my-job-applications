# Job Applications

An OpenBot-operated job hunt pipeline for one person. A scheduled agent finds company boards through free browser Google search, reads their public JSON APIs, and scores postings against a personal profile, and writes draft application notes. Every application is reviewed and submitted manually. There is no code to build: the pipeline is Markdown the agent executes.

## How it works

- **Schedule**: weekdays at 22:00 local time (`0 22 * * 1-5`), fresh session. Each board's `lastPolled` in `brain/poll-state.json` is the window anchor, so missed runs self-heal.
- **Sweep**: Sunday discovery runs through the OpenBot browser with six short, role-first Google queries and spends no search credits. The old batch config lives in `brain/companies/retired/` for history only.
- **Boards**: new JSON board candidates are validated against their live list endpoint before being added to `brain/companies/companies.md`; jobs always come from that live JSON, never from a Google result link.
- **Gates**: dedupe against `brain/seen-urls.md` and existing drafts, avoided fields, blocked companies, stale or non-remote or spam postings.
- **Fit pass**: survivors are scored 0 to 10 against `brain/profile/profile.md` using the role keyword map in `brain/profile/preferences.md` and React/TypeScript/Tailwind emphasis. At most 8 drafts per run, target 6.
- **Drafts**: one Markdown note per posting in `drafts/YYYY-MM/` with the full note contract (frontmatter, Snapshot, Fit, Fields, Cover letter, Special instructions, Form notes, Log).
- **Logging and alerts**: the run appends one entry to `brain/run-log.md` and notifies only when drafts were written or the run failed.

## Manual commands

| Command | Purpose |
|---|---|
| `/jd <url(s)>` | Check public postings manually through the same gates, score and draft contract. No search credits. |
| `/jdp <url(s)>` | Check login-walled postings through Carry's browser. Opens the tab, asks you to sign in there, then drafts. Manual only. |

Manual checks are moving to chat. Paste one or more URLs and Carry follows `brain/manual-check.md` with the site lookup in `brain/access-modes.md`. The two slash commands stay until one chat-based check is verified.

Discovery has no slash command. Ask Carry in chat for an ad-hoc run; the six queries live in `brain/companies/discovery.md`.

For a no-write test, ask Carry in chat for "simulate poll": it runs the poll gates and fit pass and reports tallies and would-be drafts without writing state, drafts or logs.

## Repository layout

| Path | Role |
|---|---|
| `brain/pipeline.md` | The runbook. Single source of truth for run flow, gates and note contract. |
| `brain/profile/profile.md` | CV-derived application facts only, rewritten by the CV sync routine. |
| `brain/profile/extras.md` | Exact dates, application inputs, resume and cert paths. User-owned. |
| `brain/profile/preferences.md` | Role keywords, avoided fields, preferences, blocked companies, geography. User-owned. |
| `brain/companies/retired/` | Archived v1 batch config and cache. History only, not read by any run. |
| `brain/poll-state.json` | Only machine anchor: per-board `lastPolled`, `seen`, failure and yield counters. |
| `brain/seen-urls.md` | Append-only canonical job URL seen-list for dedupe. |
| `brain/run-log.md` | Append-only run and manual-check history. Evidence only; never drives a run window. |
| `brain/draft-example.md` | Canonical example of a draft note. |
| `brain/manual-check.md` | Single manual posting check for chat requests, including multiple URLs and login handoff. |
| `brain/access-modes.md` | Small site lookup for the manual check. Add a row to cover a new site. |
| `brain/profile/cv-state.md` | Last CV and cert hashes and sync date from the CV watch routine. |
| `drafts/YYYY-MM/` | Draft application notes, one per posting. |
| `index.base` | Obsidian Base over `drafts/` with Active, All and Pipeline kanban views. |
| `.opencode/commands/` | Definitions for `/jd` and `/jdp`. Discovery lives in `brain/companies/discovery.md`. |

## Reviewing drafts

Open `index.base` in Obsidian: **Active** lists drafts not yet closed out, **All** shows every note, and **Pipeline** is a kanban grouped by status. Statuses, in kanban order: `draft`, `submitted`, `interviewing`, `offer`, `rejected`, `ghosted`, `expired`, `scam`. The agent sets `draft` at creation; only you change the status afterward. `TODO(you)` marks facts only you can answer and blocks submission until resolved.

## Privacy and safety

- Resume and certification PDFs and `.obsidian/` are git-ignored. Profile paths point at the local PDFs.
- The OpenBot browser profile is reserved for manual check logins; credentials are never requested, stored or sent through chat.
- The agent never fills or submits application forms. Discovery, scoring and drafting are automated; applying is always yours.
- The pipeline never reads or writes any external knowledge base.

## Setup

Prerequisites: OpenBot with routines, the OpenBot browser for login-walled manual checks and free Google discovery. Three routines run a weekday poll, a free browser Sunday discovery and a weekday CV watch in this directory. Discovery is a chat request to Carry; its queries live in `brain/companies/discovery.md`. No routine spends search credits. Full rules, form-interaction law and troubleshooting notes live in `brain/pipeline.md`.
