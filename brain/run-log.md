# Run log

Append-only evidence and history. One entry per run, newest LAST. Two entry kinds: `poll` and `discovery`. `brain/poll-state.json` is the only machine anchor; this log never drives a run window. A failed run leaves `poll-state.json` untouched, so the next run covers the gap. Manual checks never change `poll-state.json`.

## Entry templates (copy, fill, append)

Daily poll:

```
## Poll NNN — YYYY-MM-DD HH:mm (kind: poll)
- status: success | partial | failed
- window: per-board lastPolled
- boards: N polled, N ok, N failed, N retired
- new jobs: N new, N seen-before, N filtered (avoid N, blocked N, geography N, not-eligible N, no-family N, stale N, lead-gate N, dedupe N)
- drafted: N (cap 8, target 6)
- state: poll-state updated (per-board lastPolled, health and yield counts), seen-urls.md appended
- notes: anything odd worth remembering
```

Weekly discovery:

```
## Discovery NNN — YYYY-MM-DD HH:mm (kind: discovery)
- status: success | partial | failed
- queries: N run (N blocked)
- candidates: N board URLs found, N new, N duplicates, N invalid (404/bad payload)
- added: N boards (vendor breakdown), each seeded in poll-state
- drafted: N (cap 8, target 6)
- cost: none (free browser Google, public JSON)
- notes: anything odd worth remembering
```

## Entries

## Manual check template (copy, fill, append; never changes `poll-state.json`)

```
## Manual check — YYYY-MM-DD HH:mm
- url: <original URL the user gave>
- resolved: <canonical ATS posting url, or "unresolved: what was used instead">
- outcome: drafted | skipped (reason) | failed (reason)
- score: N (role_family: <family or none>)
- avoided-field match: none | <family + matched keyword>
- source: /jd | /jdp | manual (chat)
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
- 3 credits spent on search assembly validation tests (AND-join zero-result test, 6-site OR test, 3-site OR test), before the schedule existed.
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

## Run 006 — 2026-12-09 22:00
- status: success
- window: since 2026-12-07 (anchor from run 005, success)
- credits: core 9, depth 2, variant 1, total 12 — month estimate 47/250
- batches: B1 ok, B2 ok (0 results, retried 0), B3 ok, B4 ok, B5 ok (0 results, retry cap spent), B6 ok, B7 ok (0 results, retried 0)
- cache: unchanged (sites.md md5 448ea5a566ab05f4393b94425b20fe47 matches header; 19 domains, 7 batches, batch size 3)
- results: 39 reviewed = 0 drafted, 3 seen-before, 8 aggregator-only, 7 stale, 18 non-remote, 2 principal-level skip, 1 below bar (internship)
- drafted: 0 (cap 8, target 6)
- capability changes: none (all 19 domains already had a row; no probes needed)
- notes: second consecutive zero-draft sweep. Zero-result retries used on B2 and B7 (both 0 again); B5 left at 0 because the 2-retry cap was spent. Depth tier ran for the first time under the start=10 pagination fix: B1 page 2 and B6 page 2 both returned 0 results, so the depth credits bought nothing (2/2 weekly pages used). Variant mode (c), worldwide probe on B3, returned 0 results (billed). Closest misses: Mitratech Senior Software Engineer (Python) and Weedmaps Senior Software Engineer are live and remote-first but US-only, and Weedmaps is an unusually good stack match (TypeScript, React, React Native, AI coding agents) if the user ever wants to test a US-employer relocation path; Prelim Software Engineer, Product is US-only and stale (published 2026-08-31). All Tether postings are now stale: the AgenticOps fullstack role (2026-10-15) is the only new Tether URL and is 55 days old. NinjaHoldings Software Engineer (breezy) published 2026-09-08, 92 days, Ruby on Rails backend, stale. Nextcloud Back-end Engineer published 2026-03-26. B4 page 1 was almost entirely off-domain aggregator junk (ziprecruiter, glassdoor, handshake) despite the three-site OR form.

## Run 007 — 2026-12-10 22:00
- status: success
- window: since 2026-12-09 (anchor from run 006, success)
- credits: core 7, depth 0, variant 1, total 8 — month estimate 55/250
- batches: B1 ok, B2 ok, B3 ok, B4 ok, B5 ok, B6 ok, B7 ok (no zero results, no retries)
- cache: unchanged (sites.md md5 448ea5a566ab05f4393b94425b20fe47 matches header; 20 domains, 7 batches, batch size 3)
- results: 69 reviewed = 0 drafted, 15 seen-before, 11 aggregator-only, 26 non-remote, 17 below bar / no family (includes 1 internship and 1 client-undisclosed staffing contract)
- drafted: 0 (cap 8, target 6)
- capability changes: none (all 20 domains already had a row; no probes needed)
- notes: third consecutive zero-draft sweep, and geography is now the whole story: 26 of 69 results are scoped to the US, Canada, UK, Europe or LATAM. Variant mode (a), B3 + tbs=qdr:w, returned zero results (billed). Depth tier skipped: the 2-page weekly cap was already spent by run 006 on 2026-12-09. Closest misses: Restream Senior Frontend Engineer, posted through A-Players (Europe fully remote, React/TypeScript, small hands-on team, a near-exact profile match, but Europe-scoped) and Scouta via where-team.notion.site (full stack, remote-first with a Sydney office, but C#/.NET Core and Vue, no React or TypeScript, and no posting date anywhere). KiddieKredit NodeJS Senior (React/TS/AWS stack, $40 to $70 per hour) is limited to anyone within 3 hours of US EST; Ignitvio Software Engineer - Data & Automation is LATAM only despite paying $2k to $3k through Wise; SimpleSolutions AI Software Engineer is a US contract asking 10+ years. Affirm, Smartsheet, Invert, DomainTools, HireHawk, Bridge Intel, Blenderbox and Edfinity are all US-scoped, ENSEK is UK, and all 10 Workday hits are US-remote or clearance-gated, with two duplicate Leidos and two duplicate Motorola URLs inside B6. Notion boards do not render in the browser panel here (content CSP blocked), so the where-team JD was read with a Googlebot user agent. Zenlaw still appears in B2 and stays deduped and blocked. Note: sites.md holds 20 domains since teamtailor.com was added on 2026-12-08, so the "19 domains" in earlier cache lines is stale; the cache itself is fine (20 capability rows, 7 batches).

## Run 008 — 2026-12-11 22:00
- status: failed
- window: since 2026-12-10 (anchor from run 007, success; untouched by this failure)
- credits: core 7, depth 0, variant 0 (tier not reached), total 14 billed (7 core + 2 retries + 5 diagnostics) — month estimate 69/250
- batches: B1 failed (0 results), B2 failed (0 results), B3 failed (0 results), B4 failed (0 results), B5 failed (0 results), B6 failed (0 results), B7 failed (0 results); retries B1 and B7 also 0
- cache: unchanged (sites.md md5 448ea5a566ab05f4393b94425b20fe47 matches header; 20 domains, 7 batches, batch size 3)
- results: 0 reviewed (no organics returned by any query, so triage never ran)
- drafted: 0 (cap 8, target 6)
- capability changes: none (all 20 domains already had a row; no probes needed)
- notes: hard failure at the core sweep, not a real zero-draft day. All 7 batches answered "Google hasn't returned any results for this query" (`organic_results_state: Fully empty`, time_taken 0.1s). The allowed retries on B1 and B7 after a 75-second pause were also empty. Diagnosis: the fault is on the search provider's Google path, not the batch assembly. Evidence: a plain Google query with no operators returned 9 organics, while `site:greenhouse.io jobs` (no OR, no negation) returned 0, so any `site:` operator empties the response. The same site-scoped query through `engine=bing` returned 10 organics, so the account and API transport are fine. The search provider's status page carries an open incident "All requests returning empty results" (identified 2026-12-08, blamed on Google pagination changes) plus a long-running "Searches with advanced operators time out intermittently" (latest update 2026-12-08) and "[Google APIs] Performance degradation". No rate-limit pressure: Free Plan, 190 searches left, 250/hour. Run stopped before triage per the failed-step rule. Variant tier not spent. Next run resumes from the 2026-12-10 anchor and covers today's gap. If the Google path stays broken, the runbook's engine choice has to be revisited (Bing honored the site: query today).

## Manual check — 2026-12-14 02:10
- url: https://www.deel.com/careers/job/1946e291-2f42-4d70-9306-6582f6506b61/?source=linkedin
- resolved: https://www.deel.com/careers/job/1946e291-2f42-4d70-9306-6582f6506b61/ (employer careers page; apply flow on https://jobs.deel.com/deel/job-details/1946e291-2f42-4d70-9306-6582f6506b61/application, Deel ATS with Ashby-derived fields)
- outcome: drafted
- score: 7 (role_family: fullstack-developer)
- avoided-field match: none
- notes: Senior Full Stack Engineer - EMEA. Board publish 2026-06-03 (194 days old, evergreen req) but JSON-LD datePosted 2026-11-04, so it was refreshed 40 days ago; is_listed true, no deadline. No explicit remote tag; 23 country locations with Indonesia included, JD says remote-first. Single-page form, no login, no cover letter field, no CAPTCHA, no honeypot or instruction-trap fields in the schema. Browser panel unavailable, so the field manifest comes from the form schema embedded in the page payload (rev 20) and the rendered DOM was not diffed. Gap: JD wants 8 years full-stack, CV states 6 years frontend.

## Manual check — 2026-12-14 22:56
- url: https://www.deel.com/careers/job/1946e291-2f42-4d70-9306-6582f6506b61/
- resolved: https://www.deel.com/careers/job/1946e291-2f42-4d70-9306-6582f6506b61/ (same posting, same ashby_id, apply flow on jobs.deel.com)
- outcome: skipped (duplicate of the draft written at 2026-12-14 02:10: drafts/2026-12/2026-12-14 Deel - Senior Full Stack Engineer - EMEA.md)
- score: 7 (role_family: fullstack-developer)
- avoided-field match: none
- notes: re-checked at the user's request; page live, unchanged (posted 2026-06-03, 23 locations with Indonesia, $60k to $100k). Dedupe hit on canonical URL and run log; no new note, existing note's Log updated.

## Run 009 — 2026-12-14 22:00
- status: success
- window: since 2026-12-10 (anchor from run 007, success; run 008 failed)
- credits: core 8, depth 2, variant 1, total 11 — month estimate 80/250
- batches: B1 failed (0 results, retried 0), B2 ok, B3 ok, B4 ok, B5 ok, B6 ok, B7 ok, W ok (16 listings captured)
- cache: unchanged (sites.md md5 448ea5a566ab05f4393b94425b20fe47 matches header; 20 domains, 7 batches, batch size 3)
- results: 104 reviewed = 0 drafted, 44 seen-before, 22 below bar / no family (includes 3 internships, 3 no-family contract/US-only roles), 11 aggregator-only, 18 stale, 2 closed, 6 non-remote, 1 duplicate/spam, 0 avoided-field
- drafted: 0 (cap 8, target 6)
- capability changes: none (all 20 domains already had a row; no probes needed)
- notes: Variant mode (b), B3 + software-developer (10 organic, all seen/stale/Hungary-only/Philippines-only/US-clearance/closed). Depth tier ran for the first time in the new week: B3 page 2 and B4 page 2 bought 20 rows, all stale/seen/no-family/US-only except ELITEBRAIN (fresh US contract, AI-evaluation work, scored 3, below bar). B1 answered zero results twice (initial plus allowed retry); B2-B7 all returned 9-10 organics, so the run continued. Wellfound capture exit 0, 16 listings; detail fetches for the 3 fresh frontend-titled cards: StackBlitz Lead Front-End Engineer looked 4 days old on Wellfound but the Greenhouse posting 4119868009 is 404 and the board redirects with error=true, so closed; Taskade is US/Singapore-only and JSON-LD datePosted 2026-03-09; Venon Solutions SharePoint/Front-End contract is 100% remote but requires 5+ years mandatory SharePoint Online/SPFx absent from the profile, scored 4, below bar. Other near misses: KFS GROUP Full Stack (React/Vite/TypeScript/Tailwind, exact stack match) is Hungary-only and 49 days old; Unique Engineering Senior Software Engineer is fresh 2026-12-12 but US-only with Angular/Python/Java. Chia Network posting is archived (careers page says no open roles, job board says no longer accepting applications). No drafts this run.

## Manual check — 2026-12-15 02:05
- source: /jdp
- url: https://wellfound.com/jobs?job_listing_slug=5314677-software-engineer-full-stack
- resolved: https://holyalgorithm.app/careers#full-stack-engineer (employer careers page; no ATS board; apply by email to hello@holyalgorithm.app with subject "Software Engineer, Full-Stack", or via the Wellfound one-question apply modal)
- outcome: drafted
- score: 9 (role_family: fullstack-developer)
- avoided-field match: none
- notes: Software Engineer, Full-Stack at Holy Algorithm. Wellfound page was login-walled, user logged in through the shared panel tab; canonical job URL is wellfound.com/jobs/5314677-software-engineer-full-stack. Posted about 1 day ago (Wellfound "POSTED YESTERDAY", approx). Fully remote, anywhere in the world, full-time, $140k a year USD. Submission requirement (not a magic word): send an app or site built plus one thing to change first in Holy Algorithm; both are covered in the drafted cover letter. Wellfound modal has only one textarea, no CV upload, no EEO, no honeypot or bot-trap fields in the rendered snapshot.

## Manual check — 2026-12-15 02:45
- source: /jdp
- url: https://wellfound.com/jobs?job_listing_slug=5243802-software-developer-clone
- resolved: https://wellfound.com/jobs/5243802-software-developer-clone (Wellfound posting by SWARA; no ATS board or live employer page for this role, draft from Wellfound content; slug really ends in "-clone", non-clone URL is 404)
- outcome: drafted
- score: 6 (role_family: software-developer)
- avoided-field match: none
- notes: Software Developer at SWARA. Given URL redirected to the logged-out Wellfound home page; direct /jobs/5243802-software-developer-clone rendered publicly and the guest Quick Apply modal opened without login. JSON-LD datePosted 2026-12-08, about 7 days old. Remote only, everywhere, $80k to $90k USD plus 5% to 10% equity, visa sponsorship available, preferred timezones exclude UTC+7. Form asks US work authorization and H-1B sponsorship (profile answers No and Yes), desired salary and years of experience left TODO(you), and one textarea question covered by the drafted cover letter. No honeypot or trap fields; hidden file input is the normal resume control.

## Run 010 — 2026-12-15 22:00
- status: success
- window: since 2026-12-14 (anchor from run 009, success)
- credits: core 7, depth 0, variant 1, total 8 — month estimate 88/250
- batches: B1 ok, B2 ok, B3 ok, B4 ok, B5 ok, B6 ok, B7 ok; variant (a) B4 ok
- cache: unchanged (sites.md md5 448ea5a566ab05f4393b94425b20fe47 matches header; 20 domains, 7 batches, batch size 3)
- results: 79 reviewed = 0 drafted, 24 seen-before, 9 stale, 26 non-remote, 18 below bar / no family, 1 aggregator-only, 1 duplicate/spam, 0 avoided-field
- drafted: 0 (cap 8, target 6)
- capability changes: none (all 20 domains already had a row; no probes needed)
- notes: Fourth zero-draft sweep overall and second in a row. Variant mode (a), B4 + tbs=qdr:w, returned 10 fresh hits, all seen (ELITEBRAIN), no-family (Mirantis Senior Backend, Mirantis Talent Acquisition), or non-remote (Dyrt US, Mirantis EU, Pyrotek US territory, Canva ANZ, Sutherland US/CAN, Streem Germany, Oteemo US GovCloud). Mode (c) worldwide trial from 2026-12-08 had one run (run 006, zero results) and did not raise the drafted count over the week, so it was not kept; the a/b alternation continued on B4. Depth tier skipped: the 2-page weekly cap was already spent by run 009 on 2026-12-14. All 7 core batches answered 9-10 organics with next-page available; no zero-result retries used. Closest misses: Carrot Fertility Software Engineer (Remote) is live and React/TypeScript/AI-heavy but requires US work authorization (non-remote); 8th Light Lead Software Engineer is US-only and asks 7+ years consulting; Empower Software Engineer III is C#/ASP.NET/Vue and JSON-LD datePosted 2026-08-19 (118 days, stale); Coaldev Associate Software Engineer and blended.io Full-Stack Engineer are freshteam datePosted 2026-03-06/07 (about 9 months, stale); Tether Developer Productivity and AgenticOps are both published 2026-10-15 (61 days, stale, confirmed via Recruitee API). Workday B6 returned 9 US-remote or federal-clearance roles (CrowdStrike Cloud confirmed USA - Remote, posted 12 days ago) plus one duplicate Leidos URL inside the batch. No avoided-field or blocked-company hits; Zenlaw appeared again and was deduped as seen-before.

## Run 011 — 2026-12-16 22:00
- status: success
- window: since 2026-12-15 (anchor from run 010, success)
- credits: core 7, depth 0, variant 1, total 8 — month estimate 96/250
- batches: B1 ok, B2 ok, B3 ok, B4 ok, B5 ok, B6 ok, B7 ok; variant (b) B5 ok
- cache: unchanged (sites.md md5 448ea5a566ab05f4393b94425b20fe47 matches header; 20 domains, 7 batches, batch size 3)
- results: 80 reviewed = 0 drafted, 25 seen-before, 4 stale, 10 non-remote, 25 below bar / no family, 11 aggregator-only, 3 closed, 2 duplicate/spam, 0 avoided-field
- drafted: 0 (cap 8, target 6)
- capability changes: none (all 20 domains already had a row; no probes needed)
- notes: Fifth zero-draft sweep overall and third in a row. Variant mode (b), B5 + ui-engineer, returned 10 organic results: 7 off-domain aggregator/junk (ZipRecruiter, LinkedIn Crossing Hurdles x4, yoailabs x2), 2 stale zoho postings (CTI Consulting Sep 23, remoteoffice Aug 25), and apricot Mobile UI/UX Designer (no role family). Depth tier skipped: the 2-page weekly cap was already spent by run 009 on 2026-12-14. All 7 core batches returned 10 organics with next page available; no zero-result retries used. Closest misses: SmartSuite Senior Software Engineer (Remote) is live, TypeScript/Go on AWS, AI coding tools daily, $140k to $150k, fully remote, but Remote (United States) and requires US work authorization without sponsorship; iHeartJane Senior Software Engineer, Ads (Remote) is live and senior but remote-friendly only in the US and Canada with E-Verify (and backend Go/Java-focused); Higharc Software Engineer Tech Lead, Structural is fresh (published 2026-12-01) but Remote US only and structural engineering focused; Field Materials Senior Software Engineer (Backend) is Romania (Cluj-Napoca/Bucharest) with a Go/Java/Scala/C++ backend stack; CrowdStrike Software Engineer III - AI SDLC and Sr. Software Engineer - Sensor, macOS are fresh (posted 2026-12-03) but USA remote; Rollout Systems Software Developer page says the position is no longer active; EnergyHub 8877373002 is gone from the board (remaining roles are US remote or Brooklyn); Leidos R-00197025 and Dick's Sporting Goods 202642538 were not in their Workday search indexes (Leidos cxs job path 404, Dick's search exact id 0, page security-checked). No avoided-field or blocked-company hits; Zenlaw appeared again and was deduped as seen-before.

## Poll 012 — 2026-12-17 22:00 (kind: poll)
- status: success
- window: first poll (board-first poll-state seeded 2026-12-17, no prior anchors)
- boards: 4 polled, 4 ok (PostHog 10, Stripe 738, Tether 193, Uvation 114), 0 failed, 0 retired
- new jobs: 1054 new, 1 seen-before (dedupe), 1054 filtered (avoid 0, blocked 0, geography 101, not-eligible 802, no-family 131, stale 19, lead-gate 1)
- drafted: 0 (cap 8, target 6)
- state: poll-state updated, lastPoll 2026-12-17
- notes: First board-first poll, all four boards HTTP 200 at list endpoints with no search API calls. Fresh counts: PostHog 3 of 10, Uvation 2 of 114, Tether 59 of 193, Stripe 175 of 738. Dedupe hit 1: Uvation Frontend Developer (React Js / Next Js) Singapore (fd3602e12e2f), already in drafts/2026-12/2026-12-03 Uvation - Frontend Developer (React Js Next Js).md. Geography rejects were 101 (Stripe 48 Bengaluru/Bangalore, Tether 22 India locations, Uvation 31 India board). Not-eligible 802: onsite/hybrid city locations (Greenhouse carries no remote field) and country-restricted remote. Only fresh role-family candidates were at Stripe: Frontend Engineer, Payments & Risk (8289422) listed location N/A in the Greenhouse list JSON, so it reached detail check; the live Stripe careers page JSON-LD jobLocation is Toronto CA, New York US, Seattle US and South San Francisco HQ US with US in-office expectations, so it is North America-only and was rejected not-eligible. Software Engineer, Differentiated Onboarding (8419657) is Dublin HQ, rejected not-eligible. Three Staff Software Engineer roles (8417797 Seattle, 8474306 SF/Seattle, 8404115 placeholder location) skipped by staff/lead gate (8404115 reached lead-gate, the other two rejected earlier). Fresh PostHog roles (Talent Partner, SRE US-only, Growth Marketer) and fresh Uvation roles (Technical Project Manager x2) had no role family; fresh Tether 59 had no title in the four families (closest AI Research Engineer Dubai, Senior Devops Engineer Worldwide, P2P Node.js Engineer Holepunch, Bare Developer C/JavaScript, all no-family). Stale 19 included Tether Holepunch Senior Node.js Software Engineer (published 2026-11-16) and AgenticOps Fullstack Engineer (2026-10-15), 7 old Uvation roles and 10 old Stripe full-stack/software roles with placeholder locations. Zero drafts, so no notification per the pipeline rules.

## Poll 013 — 2026-12-18 22:00 (kind: poll)
- status: success
- window: since 2026-12-17 (anchor from Poll 012, success)
- boards: 4 polled, 4 ok (PostHog 6, Stripe 741, Tether 199, Uvation 114), 0 failed, 0 retired
- new jobs: 6 new, 1054 seen-before, 6 filtered (avoid 0, blocked 0, geography 0, not-eligible 0, no-family 6, stale 0, lead-gate 0)
- drafted: 0 (cap 8, target 6)
- state: poll-state updated, lastPoll 2026-12-18
- notes: All four public board list endpoints returned HTTP 200; zero search credits used. Only new postings were six Tether listings of Developer Relations Manager - WDK (2880163, 2880161, 2880160, 2880155, 2880152, 2868509), cross-listed in Lisbon, Budapest, Bucharest, Rome, Madrid and London, all published 2026-12-18; none matched the four role families, so all six logged no-family and skipped before detail fetch or drafting. PostHog shrank from 10 to 6 listings; Stripe grew from 738 to 741, with six listings first_published on 2026-12-17 after the previous run timestamp but dated equal to lastPolled, so under the posted-date rule they count as seen-before (all non-family). Zero drafts, so no notification per the pipeline rules.

## Discovery 001 — 2026-12-20 22:00 (kind: discovery)
- status: success
- window: first discovery
- credits: core 7, retries 0, depth 2, total 9 — month estimate 105/250
- batches: B1 ok, B2 ok, B3 ok, B4 ok, B5 ok, B6 ok, B7 ok; depth B1 p2 ok, B4 p2 ok
- cache: unchanged (sites.md md5 448ea5a566ab05f4393b94425b20fe47 matches header; 20 domains, 7 batches, batch size 3)
- candidates: 51 board URLs found, 40 new, 11 duplicates, 0 invalid (404/bad payload)
- added: 40 boards (greenhouse 11, breezy 9, smartrecruiters 7, lever 4, workable 4, recruitee 3, ashby 2)
- notes: First discovery entry under v2; no prior kind=discovery anchor, so the window is first discovery (v1 sweeps ended at run 011 on 2026-12-16; credit month estimate continues from 96/250). All 7 core batches returned 10 organic results on the first attempt, no zero-result retries. Depth tier qualified: page 2 of B1 and B4 bought 20 rows and 15 new boards; the other 5 depth rows were repeats (Affirm 2, Vetsez 3). All 40 new candidates validated HTTP 200 with the expected list shape, zero 404s or bad payloads. Non-JSON board hits skipped: Workday 10, Zoho 7, teamtailor 7, freshteam 6, join 1, notion.site 1, eternaindonesia 1; 6 aggregator/off-domain. Capability rows unchanged (all 20 domains already had one; no probes needed). Only brain/companies.md and lastDiscovery changed; lastPolled untouched. New boards notification sent.

## Discovery (free browser) — 2026-12-21 22:15 WIB

- status: success
- source: /jdg
- queries: 6 short role-first Google searches through the OpenBot browser panel
- candidates: 17 new JSON board domains found, all 17 validated with a live list endpoint
- added: 17 boards (ashby 13, lever 4)
- drafted: 7 (all BJAK, source disc:ashby), cap 8, target 6
- credits: 0 search credits spent
- notes: Browser Google returned relevant frontend and full-stack boards. Three queries (greenhouse, workable, recruitee) returned no usable results. Google result links are stale in at least one case (an APAC result led to `?error=true`), so every job came from live board JSON, never from a result link. Ashby requires a browser-like User-Agent from this machine. Skipped: staff and principal titles, onsite and hybrid roles, LATAM and Europe-only scopes, and the India locations under excluded geographies. Apply forms were not enumerated from a live snapshot; each draft says so and keeps TODO(you) for unknown values. Poll anchors untouched.

## Manual ledger — 2026-12-21 (OpenBot port verification)
- 2 credits spent on two search single-query checks, both HTTP 200 with 10 organics each.
- Month estimate: 107/250 used.
- Board endpoint check: PostHog Ashby HTTP 200, 6 jobs. No drafts written and no run anchors touched.

## Poll 014 — 2026-12-21 22:00 (kind: poll)
- status: success
- window: since 2026-12-18 (anchor from Poll 013, success)
- boards: 44 polled, 44 ok, 0 failed, 0 retired
- new jobs: 1649 new, 1049 seen-before, 1649 filtered (avoid 0, blocked 0, geography 92, not-eligible 836, no-family 654, stale 64, lead-gate 3, dedupe 0)
- drafted: 0 (cap 8, target 6)
- state: poll-state updated, lastPoll 2026-12-21
- notes: All 44 public board list endpoints returned HTTP 200, zero search credits, no browser and no forms. The 40 boards added by Discovery 001 had no poll state, so all their current jobs counted as new; the four seed boards anchored to 2026-12-18. Twenty postings survived the script gates and all twenty failed the JD-based geography or remote-scope checks: six Affirm roles are Remote US ("most roles can be done from almost anywhere within the country of employment"), Gauntlet lists US cities plus Remote and is early-career with a backend/data stack, Konecranes is hybrid Doncaster UK, ten Mirantis roles are EU/US city-scoped Go/Kubernetes/Rust platform work, and Sutherland is fully remote in the US. Near miss: Mirantis Senior Software Engineer (smartrecruiters 744000165340809) is an exact React, TypeScript, Next.js, Tailwind and design-system match but is listed "Remote, in" (India), a hard skip under excluded geographies. Two Supermove remote roles were created in 2021 and were caught as stale after fixing Lever's epoch-millisecond createdAt. Family matching was corrected so the short alias "sde" no longer false-hits titles like "Business Development"; country-only limits stated in titles (Scalepex "ONLY MEXICO") now feed the remote gate. Zero drafts, so no notification per the pipeline rules.

## Manual check — 2026-12-21 (via /jdg)
- url: Google discovery result
- resolved: https://jobs.ashbyhq.com/bjakcareer/e6cfc400-96d7-4442-8950-a77833ed4bcb
- outcome: drafted
- score: 7 (role_family: fullstack-developer)
- avoided-field match: none
- source: /jdg
- notes: Full Stack Engineer, Hong Kong (Remote), published 2026-12-21, live Ashby JSON. Form not enumerated from a live snapshot; TODO(you) kept for unknown fields.

## Manual check — 2026-12-21 (via /jdg)
- url: Google discovery result
- resolved: https://jobs.ashbyhq.com/bjakcareer/5303c74c-4c01-4e32-ba45-043bb0509aa6
- outcome: drafted
- score: 7 (role_family: fullstack-developer)
- avoided-field match: none
- source: /jdg
- notes: Full Stack Engineer, Indonesia (Remote), published 2026-12-21, live Ashby JSON. Form not enumerated from a live snapshot; TODO(you) kept for unknown fields.

## Manual check — 2026-12-21 (via /jdg)
- url: Google discovery result
- resolved: https://jobs.ashbyhq.com/bjakcareer/ac84b25d-a649-4721-9dae-5d2b30e87f0b
- outcome: drafted
- score: 7 (role_family: fullstack-developer)
- avoided-field match: none
- source: /jdg
- notes: Full Stack Engineer, Philippines (Remote), published 2026-12-21, live Ashby JSON. Form not enumerated from a live snapshot; TODO(you) kept for unknown fields.

## Manual check — 2026-12-21 (via /jdg)
- url: Google discovery result
- resolved: https://jobs.ashbyhq.com/bjakcareer/e2e8b8c8-479c-4163-bb07-0674a234aff6
- outcome: drafted
- score: 7 (role_family: fullstack-developer)
- avoided-field match: none
- source: /jdg
- notes: Full Stack Engineer, Singapore (Remote), published 2026-12-21, live Ashby JSON. Form not enumerated from a live snapshot; TODO(you) kept for unknown fields.

## Manual check — 2026-12-21 (via /jdg)
- url: Google discovery result
- resolved: https://jobs.ashbyhq.com/bjakcareer/33df8f34-bcea-4df7-8e34-2c5c1174933b
- outcome: drafted
- score: 7 (role_family: fullstack-developer)
- avoided-field match: none
- source: /jdg
- notes: Full Stack Engineer, Thailand (Remote), published 2026-12-21, live Ashby JSON. Form not enumerated from a live snapshot; TODO(you) kept for unknown fields.

## Manual check — 2026-12-21 (via /jdg)
- url: Google discovery result
- resolved: https://jobs.ashbyhq.com/bjakcareer/3fb02fa6-f7ec-46e0-bb77-8113a19c9474
- outcome: drafted
- score: 7 (role_family: fullstack-developer)
- avoided-field match: none
- source: /jdg
- notes: Full Stack Engineer, Vietnam (Remote), published 2026-12-21, live Ashby JSON. Form not enumerated from a live snapshot; TODO(you) kept for unknown fields.

## Manual check — 2026-12-21 (via /jdg)
- url: Google discovery result
- resolved: https://jobs.ashbyhq.com/bjakcareer/e0d83246-3866-45ac-9bf7-a0b58ac2cafb
- outcome: drafted
- score: 6 (role_family: fullstack-developer)
- avoided-field match: none
- source: /jdg
- notes: Full Stack Software Engineer - AI Finance Agent, Singapore (Remote), published 2026-12-21, live Ashby JSON. Form not enumerated from a live snapshot; TODO(you) kept for unknown fields.


## Poll 015 — 2026-12-22 22:00 (kind: poll)
- status: success
- window: per-board lastPolled (44 boards from 2026-12-21, 17 newly seeded boards from 2026-12-07)
- boards: 61 polled, 61 ok, 0 failed, 0 retired
- new jobs: 5280 new, 3145 seen-before, 5280 filtered (avoid 4, blocked 0, geography 379, not-eligible 294, no-family 4524, stale 2, lead-gate 66, dedupe 7)
- drafted: 1 (cap 8, target 6)
- state: poll-state updated (per-board lastPolled, health and yield counts), seen-urls.md appended
- notes: All 61 public list endpoints returned HTTP 200 with browser-like headers, zero search credits, no browser and no forms. The 17 boards seeded by Discovery 001 on 2026-12-21 had their first poll (lastPolled 2026-12-07, empty seen), which explains most of the new-job count. BJAK (1544 jobs) and Jobgether (3573 jobs) supplied almost every role-family survivor; both post one remote listing per country and their JDs say candidates must already be based in that country, so only the Indonesia-labelled BJAK slots matched Arvi's residence and work authorization in `brain/profile/extras.md`. Four Indonesia BJAK roles reached the fit pass: Full Stack Software Engineer - AI Finance Agent (6, drafted), Backend Software Engineer - AI Finance Agent (4), Android Software Engineer - AI Finance Agent (3) and Android Software Engineer (3), all three skipped below the cap. BJAK Lead Software Engineer (Indonesia, globally remote) showed hands-on coding but no small-team evidence, so it failed the lead gate. Company HQ is unknown for BJAK and is flagged `company_hq: unknown` in the note. No low-yield boards (none at 10 or more zeroPolls). Apply forms were not enumerated from a live snapshot; the draft says so and keeps TODO(you) for unknown fields.

## Poll 016 — 2026-12-23 22:00 (kind: poll)
- status: success (re-run of the failed 2026-12-23 scheduled run)
- window: per-board lastPolled 2026-12-22
- boards: 61 polled, 61 ok, 0 failed, 0 retired
- new jobs: 1045 new, 7475 seen-before, 1045 filtered (avoid 0, blocked 0, geography 31, not-eligible 31, no-family 971, stale 0, lead-gate 12, dedupe 0)
- drafted: 0 (cap 8, target 6)
- state: poll-state updated (per-board lastPolled, health and yield counts)
- notes: Re-ran the failed scheduled daily poll with all 61 public list endpoints returning HTTP 200, browser-like headers, zero search credits, no browser and no forms. Every one of the 31 role-family survivors came from Lever Jobgether and was a remote slot tied to a specific country outside Indonesia and outside the accepted worldwide/APAC scopes (US states, Brazil, France, Netherlands, Mexico, UK, Spain, Germany, Romania, South Africa, Italy, Greece, Canada, Poland), so all 31 failed remote eligibility. No low-yield boards (highest zeroPolls is 2). Zero drafts, so no notification per the pipeline rules.
