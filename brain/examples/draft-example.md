---
company: PostHog
role: Technical Support Engineer
role_family: # none of the four families matched: in a real run this stays empty and the posting is skipped
url: https://jobs.ashbyhq.com/PostHog/db808740-242e-4a40-ad43-d41f26c049d7
ats: ashby
location: Remote
company_hq:
apply_url: https://jobs.ashbyhq.com/PostHog/db808740-242e-4a40-ad43-d41f26c049d7/application
source: disc:B1
found: 2026-12-02
score: 4
status: draft
deadline:
magic_word:
submitted:
confirmation:
---

> EXAMPLE ONLY. This file demonstrates the draft note contract, assembled 2026-12-02 from the live PostHog board API (a real posting, real JD summary). It lives in `brain/examples/` so dedupe and `index.base` never see it. The Fit section deliberately shows a below-bar score to demonstrate how a skipped posting would have been documented.

## Snapshot

PostHog (remote, workplace type Remote, published 2026-11-06) is hiring a Technical Support Engineer. PostHog is a YC W20 product analytics suite (analytics, replay, AI observability, error tracking) positioned as "your product's context layer". The JD summary came straight from the public board API, including `isRemote: true` and `publishedAt`, both used by triage.

## Fit

Score 4/10. Keyword match is weak: the role centers on support and product troubleshooting, not frontend engineering with React, TypeScript or Tailwind. In a real run this posting would have been logged as skipped with this score, never drafted. Shown here only to demonstrate how a scored-but-skipped result gets documented honestly.

## Fields

Manifest below is patterned after a standard Ashby application form. In a real run, fields are enumerated from the live apply page via the browser panel (the Ashby list API does not expose form questions). Answer sources follow the hierarchy in `brain/pipeline.md`.

1. First name — text, required — "Arvianto" (profile)
2. Last name — text, required — "Dwi Wicaksono" (profile)
3. Email — text, required — "dev@arvian.to" (profile)
4. Phone — text, optional — "+62 811 2343 432" (profile)
5. Resume/CV — file upload, required — iCloud CV path in `brain/profile.md` `## Resume` (profile, uploaded at apply time)
6. Why PostHog? — textarea, required — see `## Cover letter`
7. Are you legally authorized to work in your country of residence? — radio, required — TODO(you)
8. LinkedIn profile — url, optional — "https://www.linkedin.com/in/arviantodwi" (profile)
9. How did you hear about this role? — dropdown, optional — "Company careers page" (drafted)
10. Voluntary self-identification (EEO) — mixed, optional — TODO(you) (always user-answered by rule)

## Cover letter

Illustrative text only, kept short for the example:

> I have spent the last five years building React and TypeScript interfaces, most recently maintaining a large Next.js codebase with strict types and schema validation. What draws me to PostHog is the same pragmatism I saw in your docs: ship useful things, explain them plainly, iterate in public. I would bring that mindset to supporting your users.

## Special instructions

None detected. The magic word check ran against the full JD and found no recruiter filter phrases (no "include the word X" style instructions). Recorded as an explicit no-op so the absence is auditable.

## Form notes

- ATS: Ashby. Apply form renders client-side on the `/application` page; the board list API does not expose form questions, so real enumeration uses the browser panel.
- Honeypot survey (example): nothing hidden visible in the API payload; a real run compares rendered page HTML against the visible snapshot and lists any HTML-only fields here by name.
- Login: not required for public Ashby boards (example assumption, always verified at draft time).

## Log

- 2026-12-02: assembled as the canonical contract example from the live PostHog board API. Not a pipeline draft: no run number, kept in `brain/examples/`, outside dedupe and the Base. Keep as reference or delete at will.
