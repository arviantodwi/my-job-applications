# Profile preferences

Job and role rules: which roles fit, which to skip, where the job may be based, and how to write. User-owned: the CV sync routine never edits this file.

## Preferences

- remote only: yes, remote only for now
- roles in scope: the four families in `## Role keywords` below; stack emphasis especially React, TypeScript and Tailwind
- roles excluded: staff, principal, hybrid (lead is not excluded: scored per the lead gate in `brain/pipeline.md`)
- cover letter tone: semi-casual and friendly, a warm colleague and helpful peer. Never use em dashes. Write like a competent non-native English speaker, around a 7 out of 10 grammar feel: natural, direct, simple sentence structures, not overly polished native copywriting.

## Application preferences

Derived from how the first applications were actually sent (2026-12-03 to 2026-12-08):

- Channels accepted: ATS web forms and plain email applications (career@ addresses) are both fine.
- Assessments: coding tests and take-home steps are acceptable (Desent's step 2 is a coding test; submitted anyway).
- Portfolio dossier: no prepared dossier file exists. When a posting asks for one, answer with the portfolio URL and an offer to send samples on request.
- CV link: when a form asks for a link instead of an attachment, use the Drive link in `brain/profile/extras.md` `## Resume`.

## Drafting guardrails

- Never claim remote work earlier than November 2019. The earliest remote role is FireNSpec (Nov 2019); a cover letter claiming "remote since late 2018" was caught in review on 2026-12-04.
- Employment dates in prose stay month and year; exact dates live in `brain/profile/extras.md` `## Manual overrides` and win over anything else.

## Role keywords

Matching rule for the runner: lowercase the title, strip spaces, hyphens and periods, then match aliases as whole-token sequences. Never match raw substrings: short tokens would otherwise false-hit "side" (sde), "build" and "guide" (ui).

- software-developer: software developer, software engineer, software development engineer, sde
- frontend-developer: frontend developer, frontend engineer (normalization covers "front end" and "front-end" spellings)
- fullstack-developer: fullstack developer, fullstack engineer (normalization covers "full stack" and "full-stack" spellings)
- ui-engineer: ui engineer, ui developer

A title matching any alias of a family belongs to that family; the family label is written into the draft frontmatter as `role_family`. A title matching no family scores accordingly and is usually skipped.

## Avoided fields

Postings matching any family below are hard-skipped at triage, logged as `avoided field: <family>`, and never reach scoring or drafting. Matching rule: same as `## Role keywords` (lowercase, strip punctuation, whole-token sequences). Phrase-bound entries are deliberate: bare tokens like "slot", "bet", "stake", "binary" and "adult" would false-hit "interview slots", "better", "stakeholder", "binary search" and "adult learners", and a false positive here silently deletes a real job.

- i-gaming (operators, suppliers, gambling-adjacent): casino, poker, bingo, lottery, lotto, togel, judi, taruhan, sportsbook, bookmaker, igaming, i-gaming, gambling, RNG, keno, rummy, slot game, slot provider, slot gacor, live casino, live dealer, betting odds, sports betting, betting exchange, fantasy sports, daily fantasy, sweepstake, social casino, crypto casino, crash game, esports betting, virtual sports
- i-gaming brands: Pragmatic Play, PG Soft, Pocket Games, Habanero, Spadegaming, Playtech, CQ9, JILI, Joker123, Joker Gaming, Sbobet, IBCBet, Maxbet, Asia Gaming, Dream Gaming, WM Casino, 1xBet, Bet365, Betsson, NetEnt, Microgaming, Evolution Gaming, stake.com, pinnacle.bet
- adult: adult content, adult industry, adult entertainment, adult site, adult dating, cam site, camgirl, escort, OnlyFans, NSFW, XXX
- mlm-pyramid: mlm, Amway, Herbalife, Oriflame, multi-level marketing, network marketing, pyramid scheme, downline, upline, binary plan, binary compensation
- predatory-lending: pinjol, pinjaman online, payday loan, payday lending, cash advance, quick loan, no credit check, loan shark

### Learned (by the runner)

The runner appends obvious misses here with the date it learned them. Everything else above is yours to edit.

(nothing learned yet)

## Blocked companies

Company-level skip list, checked at the pre-fetch gate in triage. Matching: normalized company name.

- Zenlaw (scam, marked by the user on 2026-12-08): do not apply, do not draft.

## Excluded geographies

Two separate checks, both hard skips at triage. Matching is whole-token, so "India" does not hit "Indiana" or "Indianapolis". The same list serves both checks.

1. the job's location or remote eligibility ("must reside in India", "hires remotely from: India")
2. the company's headquarters, even when the role is remote worldwide. Unknown HQ is kept and flagged, not dropped.

- India, Bengaluru, Bangalore, Hyderabad, Pune, Chennai, Mumbai, New Delhi, Delhi, Noida, Gurgaon, Gurugram, Ahmedabad, Kolkata, Jaipur, Indore, Kochi, Coimbatore, Chandigarh, Lucknow

## Remote eligibility

The user is based in Indonesia (UTC+7), no work visa elsewhere. Filters for the job's remote scope:

- Accepted scopes: worldwide, anywhere, global, work from anywhere, APAC, Asia, Asia-Pacific, APJ, or plain "Remote" with no country restriction.
- Rejected scopes: US-only, USA, United States, Canada-only, EU, Europe, EMEA, UK, United Kingdom, LATAM, Latin America, North America, or onsite/hybrid-only roles.
- Unknown scope: keep the posting and flag `remote_scope: unknown` in the note and the run log.

User is comfortable working across any timezone, so timezone is not a rejection reason.
