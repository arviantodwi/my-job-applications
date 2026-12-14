---
company: Deel
role: Senior Full Stack Engineer - APAC/EMEA
role_family: fullstack-developer
url: https://www.deel.com/careers/job/7fc3eba6-28fd-4c17-a8d9-e6900ebfdb12/
ats: deel
apply_url: https://jobs.deel.com/deel/job-details/7fc3eba6-28fd-4c17-a8d9-e6900ebfdb12/application
source: manual
found: 2026-12-14
score: 7
status: submitted
deadline:
magic_word:
submitted: 2026-12-14
confirmation: Deel auto-reply received 2026-12-14 ("We've received your application for the Senior Full Stack Engineer - APAC/EMEA position... now being reviewed by our Talent Acquisition team")
---

## Snapshot

Deel (remote, Indonesia among 23 listed countries, full-time, $60,000 to $100,000 USD) is hiring a Senior Full Stack Engineer for EMEA plus APAC locations. Deel is the payroll and HR platform for global teams: HRIS, payroll, compliance, benefits, 7,000 people across 100+ countries. The role sits in Full-Stack Engineering and works in TypeScript, React, Express, Next.js and Postgres.

Source resolution: the pasted link was already the employer's own careers page (`deel.com/careers/job/<uuid>`); `?source=linkedin` was only a tracking tag, and no LinkedIn page was read. The apply flow is Deel's own ATS on `jobs.deel.com`, which still carries Ashby-derived field names (`ashby_id`, `ashby_published_date`).

Age annotation (not a rejection): the board shows "Posted on June 03, 2026" and `ashby_published_date` is 2026-06-03, so the requisition is about 6 months and 11 days old (194 days). The apply page's JSON-LD `datePosted` says 2026-11-04 (40 days ago), and `ashby_updated_at` is 2026-06-17, so this looks like a refreshed evergreen req. `is_listed: true` and `application_deadline: null`.

Remote annotation: no explicit "Remote" tag and no `jobLocationType` in the JSON-LD. Locations are 23 country names, Indonesia included, and the JD asks for "a collaborative, remote-first work culture", so this reads as remote restricted to those countries, not office-bound.

Applied req: this note first documented the EMEA req (`1946e291-2f42-4d70-9306-6582f6506b61`), which Deel's ATS refuses for the profile email as a duplicate. The application went to the near-identical clone, "Senior Full Stack Engineer - APAC/EMEA" (`7fc3eba6-28fd-4c17-a8d9-e6900ebfdb12`, published 2026-07-17, 25 locations incl. Indonesia, same JD text and pay, same application form revision). Frontmatter now points at the applied posting; the EMEA URL stays in the run log and below.

## Fit

Score 7/10. The stack is the closest match to this profile seen in a while: TypeScript, React, Next.js and Node on the backend, with Postgres, Jest, React Testing Library and Storybook all in the profile. Remote-first, and Indonesia is explicitly listed, so no relocation and no visa question. Salary band also sits above the stated expectation.

Gaps, honestly stated: the JD asks for "at least 8 years of Full-Stack experience with a focus on TypeScript", while the CV states 6 years in frontend and 14 years in tech overall. Backend depth is the other gap, since the role is "mainly Express framework" plus database schema work, and the profile's backend work is a Node.js and SQLite dashboard service plus a Cloudflare Workers proof of concept. Tailwind, the profile's other emphasis, does not appear in the JD.

## Fields

Enumerated from the application form schema embedded in the apply page payload (form "Standard External Application Form 2025", revision 20, published 2026-07-08). The form renders client-side and the browser panel was unavailable, so the rendered labels for the identity block were not visually verified; the question block below is verbatim from the schema.

1. First name — text, required — "Arvianto" (profile; standard ATS identity block, not in the schema payload)
2. Last name — text, required — "Dwi Wicaksono" (profile; same)
3. Email — email, required — "dev@arvian.to" (profile; same)
4. Resume/CV — file upload, required — `brain/arvianto-wicaksono-cv.pdf` (profile; form wants a PDF in English)
5. Phone — text, optional — "+62 811 2343 432" (profile; `isPhoneNumberRequired: false`)
6. LinkedIn profile — url, optional — "https://www.linkedin.com/in/arviantodwi" (profile; `isLinkedInProfileUrlRequired: false`)
7. Your Country of Residence — country dropdown, required — "Indonesia" (profile)
8. Will you require sponsorship or other assistance or support to be authorized to, or otherwise, work from your country of residence? — radio, required — "No" (profile: Indonesian citizen, no visa needed to work from Indonesia)
9. Your authorization to work in the country where you live. — dropdown, required — "I am authorized to work in the country due to my nationality" (profile)
10. Please confirm if you are able to speak, read, and write English fluently? — radio, required — "Yes" (profile: English professional)
11. What is your notice period to begin working with Deel? — dropdown, required — "Available Immediately" (profile: notice period immediate for remote positions)
12. Have you previously worked at Deel or any company acquired by Deel? — dropdown, required — "Not Applicable" (profile: no Deel or acquired-company history)
13. Please confirm that your resume/CV has been submitted in English. — radio, required, only option "Yes" — "Yes" (profile: resume is in English)
14. Demographic information — voluntary section, optional — TODO(you)

No cover letter field, no portfolio or website field, no "how did you hear about us" field, and no salary questions (the form's own description forbids compensation questions at any stage).

## Cover letter

No form field takes a cover letter; kept here for reuse in a follow-up message if the user wants one.

> Hi Deel team,
>
> I have spent most of my career building React and TypeScript interfaces, and the part I enjoy most is making complex products feel simple for the people who rely on them daily. Global payroll sounds like that same problem at a much bigger scale, where the outcome is someone getting paid correctly and on time.
>
> At Automata Network I rebuilt the 1RPC frontend with Next.js and TypeScript, cutting page load time by more than half. At Reactive I maintain a large legacy Next.js codebase, improving types, schema validation and SEO while shipping features. I have also built Node.js services backed by SQLite and Postgres, so moving across the stack is familiar ground, though frontend is where I am strongest.
>
> I have worked remotely since 2019 and I like the discipline it asks for: clear writing, small pull requests, and asking early when something is unclear. Deel's remote-first culture and the scale of the problems are the main reasons I am applying.
>
> Happy to talk about the role whenever it suits you.
>
> Arvianto Dwi Wicaksono

## Special instructions

None. The magic word check ran against the full JD text (10,292 characters) and found no recruiter filter phrase: no "include the word", no subject line, no mention instruction, no application-only wording. Recorded as an explicit no-op so the absence is auditable.

## Form notes

- ATS: Deel ATS on `jobs.deel.com`, Ashby-derived. Apply page returns HTTP 200 with no login wall, one page, two sections ("More about you" and "Application Language Confirmation").
- Honeypot survey: the page payload contains no hidden form fields, no instruction-trap wording aimed at bots or AI assistants, and no CAPTCHA, reCAPTCHA or Turnstile strings. The form is client-rendered, so this survey covers the schema and the shell HTML only, not a rendered DOM diff.
- Browser panel unavailable in this session ("No OpenChamber client connected here can control a page"), so the field list and the hidden-field check could not be confirmed against a rendered snapshot. Re-snapshot at apply time before filling, per the form interaction rules.
- Age and remote annotations are in `## Snapshot`. Age is not treated as a rejection here because this posting came from the user.
- Recruiter contact published on the page is `recruiting@deel.com` for accommodation requests.
- Apply blocked on 2026-12-14: submitting with the profile email `dev@arvian.to` returned "You already applied for this job with this email". The user's last Deel application was around January 2026, before this req existed (published 2026-06-03), so Deel's ATS is most likely matching the email against the original requisition this posting was cloned from.
- Clone evidence: the careers board lists a second, near-identical req "Senior Full Stack Engineer - APAC/EMEA" (`ashby_id` 7fc3eba6-28fd-4c17-a8d9-e6900ebfdb12, published 2026-07-17, 25 locations incl. Indonesia, same JD text, $60,000 to $100,000) under a Payroll Operations tag. Its application page serves the identical form revision (`e9ef9858`, one page, same 7 questions), and the submit went through with the profile email, so the duplicate check is per requisition, not per company.
- Board metadata quirk: the careers listing gives `ashby_published_date` 2026-11-04 for this EMEA req while the job page payload says 2026-06-03.

## Log

- 2026-12-14: drafted by `/jd` from a manually supplied link. Canonical URL stripped of `?source=linkedin`; no dedupe hit in `drafts/**` or the run log. Score 7, role family fullstack-developer.
- 2026-12-14 22:56: re-checked after the user pasted the bare URL (same `ashby_id` 1946e291-2f42-4d70-9306-6582f6506b61, same publish date and locations). Duplicate of this note, no new note written.
- 2026-12-14 late: user reported the apply form rejects with "You already applied for this job with this email" for `dev@arvian.to`. Status stayed `draft`, not submitted. Blocker and clone findings recorded in `## Form notes`.
- 2026-12-14 late: user applied to the clone "Senior Full Stack Engineer - APAC/EMEA" and received the Deel auto-reply confirming receipt. Status set to `submitted`, frontmatter `url` and `apply_url` pointed at the applied req, confirmation recorded. File name still carries the original EMEA title.
