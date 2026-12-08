# Run log

Append-only. One entry per run, newest LAST. The next run's dedupe window anchors on the date of the last entry whose status is `success` or `partial`. A failed run leaves the anchor untouched, so the next run covers the gap.

## Entry template (copy, fill, append)

```
## Run NNN — YYYY-MM-DD HH:mm
- status: success | partial | failed
- window: since YYYY-MM-DD (anchor from previous entry; "all time" on the first run)
- credits: core X, depth X, variant X, total X — month estimate X/250
- batches: B1 ok/failed, B2 ok/failed, B3 ok/failed
- cache: unchanged | rebuilt (reason)
- results: N new, N seen-before, N avoided-field, N rejected (stale N, spam N, non-remote N)
- drafted: N (cap 8, target 6)
- capability changes: domain -> mode (reason), or none
- notes: anything odd worth remembering
```

## Entries

## Manual check template (copy, fill, append; never changes the run window anchor)

```
## Manual check — YYYY-MM-DD HH:mm
- url: <original URL the user gave>
- resolved: <canonical ATS posting url, or "unresolved: what was used instead">
- outcome: drafted | skipped (reason) | failed (reason)
- score: N (role_family: <family or none>)
- avoided-field match: none | <family + matched keyword>
- notes: anything odd (login-walled, paywalled, age, multi-step form)
```

## Run 001 — 2026-12-02 22:00
- status: blocked
- window: all time (first run)
- credits: 0 spent (aborted before the sweep)
- batches: none run
- cache: unchanged by the run; defect found and fixed after
- results: 0 (nothing queried)
- drafted: 0
- notes: the scheduled task inherited the user's default agent (Plan), so the runner correctly stopped before writing anything. Fix applied after the fact: task agent set to build. The runner's preflight also found the cache stale: sites.md had gained 20byte.com and eternaindonesia.com while the header hash was updated without regenerating batches, masking the change trigger. Cache rebuilt manually in build mode: 19 domains, 7 batches, capability rows seeded for the two new domains.

## Manual ledger — 2026-12-02
- 3 credits spent on SerpAPI assembly validation tests (AND-join zero-result test, 6-site OR test, 3-site OR test), before the schedule existed.
- Month estimate: 3/250 used.

## Manual check — 2026-12-03 19:26
- url: https://20byte.com/careers/frontend-developer
- resolved: https://20byte.com/careers/frontend-developer (company careers page; no ATS)
- outcome: drafted
- score: 9 (role_family: frontend-developer)
- avoided-field match: none
- notes: email application to career@20byte.com, no web form. No posting date on the page; JSON-LD `datePosted` 2026-07-24 is identical on all 39 board entries, so real age is unknown. 100% remote, Indonesia-only residency requirement. Subject-line instruction recorded.

## Manual check — 2026-12-03 19:26
- url: https://uvation.breezy.hr/p/1de9d721a27f-senior-frontend-developer-tech-lead
- resolved: https://uvation.breezy.hr/p/1de9d721a27f-senior-frontend-developer-tech-lead
- outcome: skipped (lead gate: JD shows hands-on coding but no small-team evidence; Uvation is a staffing agency placing into an unspecified client)
- score: 5 (role_family: frontend-developer)
- avoided-field match: none
- notes: published 2026-10-16, about 7 weeks old. Board metadata says fully remote, no location restrictions. Same role is cross-listed under the Estonia, Singapore, Romania and Serbia boards. Form not enumerated because the posting did not pass the gate.

## Manual check — 2026-12-03 19:26
- url: https://remotavia.com/jobs/senior-frontend-developer-social-discovery-ventures-e9389
- resolved: https://sdg.teamtailor.com/jobs/8791378-senior-frontend-developer
- outcome: drafted
- score: 6 (role_family: frontend-developer)
- avoided-field match: none
- notes: the aggregator marked the listing closed, but the employer Teamtailor board is live with a working apply form as of this check. `datePosted` 2026-11-10, fully remote worldwide. Teamtailor is not in sites.md, so submission is out of scope until the domain is added.

## Manual check — 2026-12-03 19:26
- url: https://www.desent.io/apply/position/front-end-developer
- resolved: https://www.desent.io/apply/position/front-end-developer (custom Next.js careers site)
- outcome: drafted
- score: 8 (role_family: frontend-developer)
- avoided-field match: none
- notes: no dates published anywhere on the site. Apply form is three steps (general info, coding test, next steps), no login. Sensitive questions (date of birth, marital status, children, current salary, Bali relocation) left TODO(you). Remote stated, but the form asks about moving to Bali.

## Manual check — 2026-12-03 19:26
- url: https://uvation.breezy.hr/p/fd3602e12e2f-frontend-developer-react-js-next-js
- resolved: https://uvation.breezy.hr/p/fd3602e12e2f-frontend-developer-react-js-next-js
- outcome: drafted
- score: 8 (role_family: frontend-developer)
- avoided-field match: none
- notes: published 2026-10-07, about 8 weeks old and probably an evergreen requisition. Board metadata says fully remote, no location restrictions. Honeypot `#hp_7f2b` documented and left empty. Salary period unresolved (profile range has no period, posting is contract).

## Run 002 — 2026-12-03 22:00
- status: success
- window: all time (no prior success or partial; run 001 was blocked)
- credits: core 7, depth 0, variant 1, total 8 — month estimate 11/250
- batches: B1 ok, B2 ok, B3 ok, B4 ok, B5 ok, B6 ok, B7 ok
- cache: unchanged (sites.md md5 822578d8e05a86a2a3e045c9ab6b4d05 matches header; 19 domains, 7 batches, batch size 3)
- results: 70 reviewed = 3 drafted, 24 skipped below bar (no family / internship / low fit), 12 aggregator-only, 7 closed or removed, 6 stale, 16 non-remote, 2 seen-before, 0 avoided-field
- drafted: 3 (cap 8, target 6)
- capability changes: freshteam.com -> browser verified (JD and inline form server-render; no public json api); join.com -> browser verified (apply is login-walled via join.com account)
- notes: variant mode (a) tbs=qdr:w on B1 returned 1 off-domain aggregator result. Depth tier could not run: page 1 returned no next_page_token for B2 or B7, so no extra pages were bought. Workday board pages 429'd on the json endpoint; read via the browser panel instead, and all Workday hits were US-only or removed. Only three postings passed all gates: Zenlaw (B2), onepin (B3), Eterna Indonesia (B7). onepin apply is login-walled, so its form stays unenumerated and unsubmittable under the boundaries.

## Run 003 — 2026-12-04 22:00
- status: success
- window: since 2026-12-03 (anchor from run 002, success)
- credits: core 7, depth 0, variant 1, total 8 — month estimate 19/250
- batches: B1 ok, B2 ok (0 results), B3 ok, B4 ok, B5 ok, B6 ok, B7 ok (0 results)
- cache: unchanged (sites.md md5 822578d8e05a86a2a3e045c9ab6b4d05 matches header; 19 domains, 7 batches, batch size 3)
- results: 59 reviewed = 1 drafted, 8 skipped below bar (no family / internship), 18 aggregator-only, 4 stale, 3 closed or removed, 25 non-remote, 0 seen-before, 0 avoided-field
- drafted: 1 (cap 8, target 6)
- capability changes: recruitee.com -> json verified ({company}.recruitee.com/api/offers/ returns full offer objects with published_at, locations and careers_url); zohorecruit.com -> browser verified (board and form are JS-rendered, form is single-page and CAPTCHA-gated)
- notes: variant mode (b), B1 + frontend-developer. Depth tier unusable again: no next_page_token on any page 1 (checked B1 and B3), so 0 depth credits. B2 and B7 answered "Google hasn't returned any results" (billed, and both worked in run 002). All 10 variant hits failed gates: HTTPie and Entefy boards are years stale, Avochato's posting is 7 months old, NetBox/Quo/Reddit/Kraken are US or US+Canada, Newsweek is Argentina-only. Tether Frontend Software Engineer (100% remote worldwide, React/TS) is a strong fit but rejected as stale: Recruitee published_at 2026-09-23, 72 days. Worth a manual look if the user wants it; note its apply form explicitly forbids AI-assisted answers ("please do not use AI tools when completing this application"), which would put every free-text question in TODO(you). Only Aspire (B5) survived, and its Zoho form needs a CAPTCHA plus a decision on Years of Experience and the Jordan-based geography.

## Run 004 — 2026-12-07 22:00
- status: success
- window: since 2026-12-04 (anchor from run 003, success)
- credits: core 7, depth 0, variant 1, total 8 — month estimate 27/250
- batches: B1 ok, B2 ok, B3 ok, B4 ok, B5 ok, B6 ok, B7 ok
- cache: unchanged (sites.md md5 822578d8e05a86a2a3e045c9ab6b4d05 matches header; 19 domains, 7 batches, batch size 3)
- results: 68 reviewed = 2 drafted, 4 seen-before, 14 aggregator-only, 3 stale, 1 closed, 26 non-remote, 18 below bar / no family (includes 1 internship, 1 staffing client undisclosed)
- drafted: 2 (cap 8, target 6)
- capability changes: none
- notes: variant mode (a), B2 + tbs=qdr:w returned zero results (billed). Depth tier unusable for a third run: no next_page_token on any page 1, so 0 depth credits. The browser panel was unavailable in this session (no drivable browser client), so both drafted apply forms (Rippling and Zoho, both client-side rendered) stay unenumerated and both notes are flagged submittable only after enumeration. Zoho pages embed a job JSON blob with Date_Opened, which made age checks possible without the panel: apricot (2026-10-05) rejected stale, Shapely (2026-11-19) inside the gate. Halborn publishes no date on the Rippling board, so its age is unknown. Near-misses: Novovu (remote contract, generic SDLC, no modern stack, scored 5) and Euler (remote but Bubble.io plus US East hours, scored 4). Tether Frontend Desktop Engineer (published 2026-10-12) is stale at 56 days. Workday batches returned only US-remote roles again.

## Run 005 — 2026-12-08 22:00
- status: success
- window: since 2026-12-07 (anchor from run 004, success)
- credits: core 7, depth 0, variant 1, total 8 — month estimate 35/250
- batches: B1 ok, B2 ok, B3 ok, B4 ok (0 results), B5 ok, B6 ok, B7 ok
- cache: unchanged (sites.md md5 822578d8e05a86a2a3e045c9ab6b4d05 matches header; 19 domains, 7 batches, batch size 3)
- results: 69 reviewed = 0 drafted, 6 seen-before, 14 aggregator-only, 7 stale, 1 closed, 21 non-remote, 10 below bar / no family (includes 1 internship)
- drafted: 0 (cap 8, target 6)
- capability changes: none (all 19 domains already had a row; no probes needed)
- notes: first zero-draft sweep. Variant mode (b): B2 + fullstack-developer returned 10 organic results, only Huzzle (staffing matcher) and Ottimate (LATAM-only) on-domain, both fail gates. Depth tier unusable for a fourth run: no next_page_token on any page 1, so 0 depth credits. B4 answered zero results (billed); B2 and B7 worked after their zero-result runs. Closest misses: TENEX Senior Software Engineer - REMOTE (live, but Ashby JSON-LD datePosted 2026-10-19 = 50 days and applicantLocationRequirements United States), Remolite Software Engineer via join.com (fresh 2026-11-27, TypeScript/React/Next.js/Supabase on Cloudflare Workers, but remote US-only), Field Materials Senior Frontend (Cluj/Bucharest), Surefront Lead Frontend (LA preferred, "remote to start then CA"), D2B AP Full-Stack (Workable published 2026-01-28). Holepunch Senior Node (2025-11-26) and all Tether recruitee postings (2026-09-23 to 2026-10-15) are stale. Hummingbird's B1 hit 6142197004 now redirects to the board with error=true, so it is closed, not remote.
