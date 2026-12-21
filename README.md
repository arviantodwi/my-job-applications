# Job Applications

An OpenCode-operated job hunt pipeline for one person. A scheduled agent sweeps company ATS boards through Google (SerpAPI), filters and scores postings against a personal profile, and writes draft application notes. Every application is reviewed and submitted manually. There is no code to build: the pipeline is Markdown the agent executes.

## How it works

- **Schedule**: weekdays at 22:00 local time (`0 22 * * 1-5`), fresh session. The run window anchors to the last successful entry in `brain/run-log.md`, so missed runs self-heal.
- **Cache**: `sites.md` (domain list plus base query) is hashed and synced into `brain/batches.md`, 3 domains per OR-joined batch.
- **Sweep**: one SerpAPI `google` organic request per batch, page 1. Monthly credit ceiling is 250; extra tiers (fresh variant, adaptive depth) stay inside it.
- **Gates**: dedupe against existing drafts and the run log, avoided fields, blocked companies, stale or non-remote or spam postings.
- **Fit pass**: survivors are scored 0 to 10 against `brain/profile.md` using the role keyword map and React/TypeScript/Tailwind emphasis. At most 8 drafts per run, target 6.
- **Drafts**: one Markdown note per posting in `drafts/YYYY-MM/` with the full note contract (frontmatter, Snapshot, Fit, Fields, Cover letter, Special instructions, Form notes, Log).
- **Logging and alerts**: the run appends one entry to `brain/run-log.md` and notifies only when drafts were written or the run failed.

## Manual commands

| Command | Purpose |
|---|---|
| `/jd <url(s)>` | Check public postings manually through the same gates, score and draft contract. No search credits. |
| `/jdp <url(s)>` | Check login-walled postings through the OpenChamber browser panel. Opens the tab, asks you to sign in there, then drafts. Manual only. |

## Repository layout

| Path | Role |
|---|---|
| `sites.md` | User-owned search config: base query and domain list. Append new domains at the bottom. |
| `brain/pipeline.md` | The runbook. Single source of truth for run flow, gates, credit budget and note contract. |
| `brain/profile.md` | Application data, role keywords, avoided fields, preferences, blocked companies. User-owned sections are marked. |
| `brain/batches.md` | Generated batch and capability cache. Never edit by hand. |
| `brain/run-log.md` | Append-only run and manual-check history. Also holds the dedupe seen-list. |
| `brain/examples/draft-example.md` | Canonical example of a draft note. |
| `brain/cv-state.md` | Last CV and cert hashes and sync date from the CV watch routine. |
| `drafts/YYYY-MM/` | Draft application notes, one per posting. |
| `index.base` | Obsidian Base over `drafts/` with Active, All and Pipeline kanban views. |
| `.opencode/commands/` | Definitions for `/jd` and `/jdp`. |

## Reviewing drafts

Open `index.base` in Obsidian: **Active** lists drafts not yet closed out, **All** shows every note, and **Pipeline** is a kanban grouped by status. Statuses, in kanban order: `draft`, `submitted`, `interviewing`, `offer`, `rejected`, `ghosted`, `expired`, `scam`. The agent sets `draft` at creation; only you change the status afterward. `TODO(you)` marks facts only you can answer and blocks submission until resolved.

## Privacy and safety

- The SerpAPI key lives in the OpenBot Vault under `SERPAPI_KEY`. Get its file path from `openbot.list_api_keys`; never print the value, copy it into notes or commit it.
- Resume and certification PDFs and `.obsidian/` are git-ignored. Profile paths point at the local PDFs.
- The browser profile is reserved for manual `/jdp` logins; credentials are never requested, stored or sent through chat.
- The agent never fills or submits application forms. Discovery, scoring and drafting are automated; applying is always yours.
- The pipeline never reads or writes any external knowledge base.

## Setup

Prerequisites: OpenBot with routines, the OpenBot browser for login-walled manual checks, and a SerpAPI key saved in the Vault as `SERPAPI_KEY`. Two routines run a weekday poll and a Sunday discovery in this directory; each reads `brain/pipeline.md` and executes one run. Full rules, form-interaction law and troubleshooting notes live in `brain/pipeline.md`.
