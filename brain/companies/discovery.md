# Discovery

Free Google discovery for company boards. The Sunday discovery routine reads this file for its queries and steps. A manual run is a plain request to Carry in chat; there is no slash command for this.

Work only in `/Users/arvi/Repos/Job Applications`. Spend no search credits. Never open an auth-walled page, never sign in, never fill or submit a form. Never touch `/Users/arvi/Repos/Knowledge Base`.

Read these in full before acting:

- `brain/pipeline.md` (runbook, gates and note contract)
- `brain/companies/vendors.md` (endpoint templates and URL patterns)
- `brain/companies/companies.md` (board registry)
- `brain/companies/sites.md` (user-owned domain list, retired paid cache input)
- `brain/profile/profile.md`, `brain/profile/extras.md`, `brain/profile/preferences.md` (fit data)

## Queries

Use short, role-first queries. Do not OR-join `site:` operators: the old batch pattern dilutes results in the browser. These six are verified to return frontend and full-stack boards:

- `remote frontend developer React site:jobs.ashbyhq.com`
- `remote full stack engineer TypeScript site:boards.greenhouse.io`
- `remote frontend engineer Asia site:jobs.lever.co`
- `remote full stack developer worldwide site:apply.workable.com`
- `remote frontend developer site:recruitee.com`
- `remote software engineer React site:jobs.ashbyhq.com`

These six lines are the single source of truth for both the Sunday routine and a manual run. Edit here to change discovery.

## Steps

1. For each query, use `openbot_browser.navigate` on one dedicated tab to `https://www.google.com/search?q=<url-encoded query>&num=20`. Close that tab when done; never touch a tab that holds a user login. If Google asks for a sign-in, shows a CAPTCHA, or returns no results, stop that query, report it, and move on. Never work around a block.
2. In that tab use `openbot_browser.run_script` with `evaluate` to collect every result that has an `<h3>`: title from `h3.innerText`, display URL from `cite.innerText`. Skip anything without an `<h3>`. Keep only results whose `cite` begins with a JSON vendor domain in `brain/companies/vendors.md`: `jobs.ashbyhq.com`, `boards.greenhouse.io` or `job-boards.greenhouse.io`, `jobs.lever.co`, `apply.workable.com`, `*.recruitee.com`, `jobs.smartrecruiters.com`, `*.breezy.hr`. Skip Workday, aggregators, social posts and every browser-only vendor.
3. Parse vendor and slug from the `cite` with the URL patterns in `brain/companies/vendors.md`. Deduplicate by vendor + slug against `brain/companies/companies.md`. Do not click Google result links: they can be stale, so always read the live board API.
4. For each new candidate, GET the vendor list endpoint from `brain/companies/vendors.md` with a browser-like header (`User-Agent: Mozilla/5.0`, `Accept: application/json`). The Ashby endpoint returns 403 without a User-Agent on this machine. Valid JSON with the expected list shape: add one row to `brain/companies/companies.md` under `## Boards`, using the existing `| Company | Vendor | Slug | Added | Source |` format with `Source` set to `disc-google YYYY-MM-DD`. Also seed that board in `brain/poll-state.json` with `lastPolled` set to the add date minus 14 days (today minus 14 days) and an empty `seen` list. Never touch global `lastPoll` or any other board's state. A 404 or bad payload: skip and count it. Never add a browser-only vendor.
5. For every board found in step 2, new or already registered, read its live list JSON with the same public GET and header and apply the poll gates in `brain/pipeline.md` in order: new since last poll, dedupe, avoid, blocked, geography, remote scope, role family, stale, lead gate. Run the fit pass and draft survivors exactly per the draft note contract, with `source: disc:<vendor>` and `found: today`. Cap drafts at 8 per run, target 6; log every survivor below the cap as skipped with its score. Keep all `TODO(you)` values. Never open the browser and never spend credits for this step.
6. Append one manual entry to `brain/run-log.md` per the manual template there, with `source: discovery`, the queries run, candidates found, boards added with vendor breakdown, and drafts written. Manual entries never move the poll anchors.
7. Report only: queries run, candidates found, boards added with vendor breakdown, drafts written, credits spent (zero), and any board that failed twice. If Google blocked a query, say which one. If nothing was added or drafted, report that.

Rules: never invent a personal fact, never copy a PDF into the repo, never fill or submit a form.
