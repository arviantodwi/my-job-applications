---
company: SWARA
role: Software Developer
role_family: software-developer
url: https://wellfound.com/jobs/5243802-software-developer-clone
ats: wellfound
apply_url: https://wellfound.com/jobs/5243802-software-developer-clone
source: manual
found: 2026-12-15
score: 6
status: draft
deadline:
magic_word:
submitted:
confirmation:
---

## Snapshot

SWARA is a 1-10 person, San Francisco based startup building an AI job matching platform: it aggregates jobs from boards, scores them against a candidate's resume, and offers an ATS checker, resume builder and job board. The role is Software Developer (SWE): a core contributor to the AI matching engine and full-stack platform, working directly with the founders. The stack named is Python, TypeScript, React, Next.js, REST APIs, PostgreSQL and NoSQL, plus LLM and vector database work and data ingestion pipelines.

- Source: Wellfound job 5243802, read through the browser panel. The job page was viewable without login, and the apply modal opened as a guest Quick Apply form. No employer ATS board exists (Ashby, Greenhouse, Lever, Recruitee probes 404; Workable account SWARA exists with 0 jobs; SmartRecruiters 0 postings). The company's own site swaraai.xyz is a job board; its only in-house posting is a near-identical older "Software Engineer II" at SWARA AI marked "No longer accepting applications", so the Wellfound listing is the only live copy and this draft is built from Wellfound content. The Wellfound slug ends in "-clone" and the URL without "-clone" returns 404.
- Age annotation: JSON-LD `datePosted` is 2026-12-08T01:16:32Z, about 7 days old. Wellfound shows "Posted: 6 days ago" (relative text, read 2026-12-15 02:39 WIB). Fresh, not stale.
- Remote annotation: "Remote (Everywhere)", hires remotely in Everywhere, remote work policy "Remote only", full-time, relocation allowed, visa sponsorship available. Preferred timezones list Alaska, Eastern, UTC, Dubai, Maldives and Japan; UTC+7 (Indonesia) is not among them, though the listing accepts remote everywhere.
- Pay: $80k to $90k USD plus 5.0% to 10.0% equity. Wellfound header says "No experience required".

## Fit

Score 6/10. Good fit on the frontend and general stack: strong TypeScript and React, Next.js, REST APIs, SQL and PostgreSQL, Node.js backend work, and a preference for small remote teams. The ATS and job-data domain is close to what SWARA builds, and the CV includes a Node.js and SQLite pipeline that turned 100K+ daily logs into 6 categories.

The gaps are on the back-end and AI side. The JD puts Python first among languages and the work centers on an LLM matching engine, vector databases and scraping/ingestion pipelines; the profile has Python only as a LinkedIn Learning certificate, and LLM tooling is adjacent (daily OpenCode, Claude Code, Codex use) rather than production LLM integration. Preferred timezones omit UTC+7, which may matter for standups. The "at ease" fit with an early-stage, ambiguous 1-10 person team looks good for this profile.

One piece of evidence beyond the CV that maps directly to SWARA's product: the user's own public repo `https://github.com/arviantodwi/my-job-applications`, an agent-run job pipeline that sweeps company ATS boards, dedupes and scores postings against a profile, and drafts applications with a human in the loop. It is the same problem SWARA productizes. The cover letter below leans on it.

## Fields

Live form: Wellfound guest Quick Apply modal on the job page. Single step. Fields below in form order, from the rendered snapshot. Required fields are marked with an asterisk in the form.

1. Full Name* — text, required — "Arvianto Dwi Wicaksono" (profile)
2. Email* — email, required — "dev@arvian.to" (profile)
3. Set a Password* — password, required — user-entered at apply time; never filled or stored by the pipeline (it creates a Wellfound account when logged out)
4. Confirm Password* — password, required — same, user-entered at apply time
5. Set Your Location* — location combobox, required — "Yogyakarta, Indonesia" (profile)
6. I'm open to work remotely — checkbox, optional — checked (profile: remote only)
7. Years of experience* — dropdown, required — TODO(you) (profile states 6 years in frontend and 14 years in tech overall; total years in software development is marked TODO(you) in `brain/profile.md`)
8. Desired Salary* — number, required, placeholder "enter amount in USD" — TODO(you) (profile expectation "USD 4,000 to USD 5,500" with unit unspecified; the posting pays $80,000 to $90,000 a year, so the unit must be chosen by the user)
9. US work authorization* — "Are you legally authorized to work in the United States?" — radio Yes/No, required — "No" (profile: Indonesian citizen, not eligible to work in another country without a visa)
10. US work authorization* — "Do you or will you require sponsorship for a US employment visa (e.g. H-1B)?" — radio Yes/No, required — "Yes" (profile; the listing says visa sponsorship is available)
11. What interests you about working for this company? — textarea, required — see `## Cover letter`
12. Upload a recent resume or CV — file upload, optional to the eye but expected, "supports .pdf, .doc, .docx, or .txt file", multiple allowed, visible button "Drag to upload your resume, or browse" — `brain/arvianto-wicaksono-cv.pdf` (profile)
13. LinkedIn profile — url/text — "https://www.linkedin.com/in/arviantodwi" (profile)

Alternative control at the top of the modal: "Complete the fields below or Log in with your account to apply." A `Log in` link sits above the form. No EEO or voluntary disclosure fields. `Submit application` is the submit button; the pipeline never fills or submits.

## Cover letter

Answer for "What interests you about working for this company?" in the Wellfound textarea.

Hi SWARA team,

I have been on the job seeker side of this problem for a while, and I got tired of tabs, spreadsheets and ghost jobs. So I built my own version of what SWARA does: https://github.com/arviantodwi/my-job-applications. It is a job hunt pipeline that an AI agent runs from Markdown instructions. Every weekday evening it sweeps company ATS boards through Google (SerpAPI) inside a fixed monthly credit budget, caches each board's capability, then dedupes, filters and scores every posting from 0 to 10 against my CV profile. Only the ones that pass get a full draft note: fit analysis, the live apply form fields, a cover letter in my voice, and notes on anything odd in the form.

The part I care about is the human in the loop. The agent never fills or submits a form. It flags login walls and waits for me to sign in, leaves personal answers as TODO(you), and keeps every action easy to audit in a markdown run log. It even caught that Deel's ATS was rejecting a role as a duplicate application and found the cloned listing with its own req id.

I use LLM tools daily, and I like building systems where the model has clear boundaries and I stay in control. That is the same problem SWARA is productizing: aggregate jobs, score them against a resume, and keep the candidate in charge. Most of my work is TypeScript and React on Next.js. At Automata Network I rebuilt 1RPC.io with Next.js and SSR, cutting page load time by more than half, and I have built Node.js services backed by SQL for data work. I am happy to take on Python and LLM work as the matching engine needs it.

I have worked remotely since 2019 and I enjoy small teams where I can talk directly with the founders and ship every week. I would be glad to walk through the repo or any of my projects.

Best,
Arvianto Dwi Wicaksono
dev@arvian.to

## Special instructions

None. The magic word check on the full JD text found no codeword, no subject-line keyword and no "include the word" style filter. The only prompt is the standard textarea question above. Recorded as an explicit no-op.

## Form notes

- Source resolution: Wellfound job page (aggregator) for SWARA. No ATS board and no live employer careers page for this role; SWARA's own board shows an older near-identical role marked closed. Draft built from the Wellfound content, as recorded in `## Snapshot`.
- Login: the job page and the Quick Apply modal were publicly reachable in the panel while logged out (header showed Log In and Sign Up). The panel session does not appear to carry the earlier login, so a logged-in user would see the prefilled modal; the fields above are the guest form.
- Form shape: one modal, single step, no multi-step. No CV upload requirement wording beyond the visible upload control.
- Honeypot survey: rendered snapshot contains no honeypot or hidden HTML-only fields beyond the file input (`type=file`, 0x0, `accept=.doc,.docx,.pdf,.txt`, `multiple`), which is the standard hidden control behind the visible "Drag to upload your resume, or browse" button. No fields addressed to bots or AI assistants, no instruction traps, no CAPTCHA seen.
- Age and remote status are annotations only, per the manual-check rules.
- Panel tabs opened for this check: the redirect landing page tab and the job page tab. Both were closed after drafting.

## Log

- 2026-12-15 02:39: `/jd`-style auth check via `/jdp`; opened the given Wellfound URL, which redirected to the logged-out Wellfound home page, then opened the direct job URL `wellfound.com/jobs/5243802-software-developer-clone`, which rendered the posting publicly. No login wall on the posting.
- 2026-12-15 02:45: avoid gate on title, company, slug and full JD text: no match. Blocked companies: no match. Dedupe on canonical Wellfound URL: no hit in `drafts/**` or the run log. Score 6, role family software-developer. Fields enumerated from the live guest Quick Apply modal in the browser panel.
- 2026-12-15 03:05: user asked to build the cover letter around the `my-job-applications` repo story, since the project matches SWARA's product. Cover letter rewritten and a Fit line added. Score unchanged.
