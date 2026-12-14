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
| `/profile` | Sync CV-derived sections of `brain/profile.md` from a new CV attachment or the resume PDF. User-owned sections are preserved. |

## Repository layout

| Path | Role |
|---|---|
| `sites.md` | User-owned search config: base query and domain list. Append new domains at the bottom. |
| `brain/pipeline.md` | The runbook. Single source of truth for run flow, gates, credit budget and note contract. |
| `brain/profile.md` | Application data, role keywords, avoided fields, preferences, blocked companies. User-owned sections are marked. |
| `brain/batches.md` | Generated batch and capability cache. Never edit by hand. |
| `brain/run-log.md` | Append-only run and manual-check history. Also holds the dedupe seen-list. |
| `brain/examples/draft-example.md` | Canonical example of a draft note. |
| `brain/cv-state.md` | Last CV hash and sync date for `/profile`. |
| `drafts/YYYY-MM/` | Draft application notes, one per posting. |
| `index.base` | Obsidian Base over `drafts/` with Active, All and Pipeline kanban views. |
| `.opencode/commands/` | Definitions for `/jd`, `/jdp` and `/profile`. |

## Reviewing drafts

Open `index.base` in Obsidian: **Active** lists drafts not yet closed out, **All** shows every note, and **Pipeline** is a kanban grouped by status. Statuses, in kanban order: `draft`, `submitted`, `interviewing`, `offer`, `rejected`, `ghosted`, `expired`, `scam`. The agent sets `draft` at creation; only you change the status afterward. `TODO(you)` marks facts only you can answer and blocks submission until resolved.

## Privacy and safety

- The SerpAPI key lives at `~/.config/job-hunt/serpapi.key` (mode 600) and is never printed, copied into notes or committed.
- Resume and certification PDFs and `.obsidian/` are git-ignored. Profile paths point at the local PDFs.
- The browser profile is reserved for manual `/jdp` logins; credentials are never requested, stored or sent through chat.
- The agent never fills or submits application forms. Discovery, scoring and drafting are automated; applying is always yours.
- The pipeline never reads or writes any external knowledge base.

## Setup

Prerequisites: OpenCode with the scheduler, OpenChamber for the browser panel, and a SerpAPI key saved to `~/.config/job-hunt/serpapi.key`. Schedule a weekday 22:00 prompt in this directory telling the agent to read `brain/pipeline.md` and execute one run. Full rules, form-interaction law and troubleshooting notes live in `brain/pipeline.md`.
