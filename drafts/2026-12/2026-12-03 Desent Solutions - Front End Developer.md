---
company: Desent Solutions
role: Front End Developer
role_family: frontend-developer
url: https://www.desent.io/apply/position/front-end-developer
ats: custom
apply_url: https://www.desent.io/apply?preSelect=1
source: manual
found: 2026-12-03
score: 8
status: submitted
deadline:
magic_word:
submitted: 2026-12-05
confirmation: email 2026-12-05 06:57
---

## Snapshot

Desent Solutions GmbH is a German web design and development agency with offices in Weimar and Leipzig and an Indonesian team. It builds in-house products and client projects. The role turns designs into accessible interfaces in a Next.js and Tailwind CSS stack.

- Remote: the listing says "Remote", and the positions page says all roles are 100% remote with flexible hours. Benefits mention regular team retreats in Bali, and the form asks whether the applicant is willing to move to Bali, so some Bali presence may be expected.
- Type: full-time.
- Age: no posting date is published anywhere on the site. The positions page shows 8 open roles and no dates, so age is unknown.
- Process: a short form, then a coding challenge.

## Fit

Score 8/10. The stack is a near match: React, Next.js, Tailwind CSS, TypeScript, WCAG accessibility, Core Web Vitals, REST and GraphQL, plus Figma handoff. The profile covers all of that, and the 8 years of UI/UX design background fits the "eye for design fidelity" requirement well.

The nice-to-haves line up partly: headless CMS experience exists through Strapi (they ask for Storyblok or Sanity), and testing experience exists through Jest, Vitest and React Testing Library (they ask for Jest or Cypress). Animation library experience is the clearest gap, since Framer Motion and GSAP are not listed in the profile.

The unusual part is the application form, not the job. It asks for date of birth, marital status, children, current salary, willingness to move to Bali, and a personality slider. Several of those are unresolved personal facts, so the note cannot be submitted until the user answers them.

## Fields

Enumerated from the live form in the browser panel at `https://www.desent.io/apply?preSelect=1`. The form is publicly reachable with no login and runs in three steps.

1. Position you're applying for* — select, required — "Front End Developer (Full-time)" (live option)
2. Full Name* — text, required — "Arvianto Dwi Wicaksono" (profile)
3. Email Address* — email, required — "dev@arvian.to" (profile)
4. Date of Birth* — date, required — TODO(you)
5. Current Place of Residence* — text, required — "Yogyakarta, Indonesia" (profile)
6. GitHub Profile* — url, required — "https://github.com/arviantodwi" (profile)
7. LinkedIn Profile — url, optional — "https://www.linkedin.com/in/arviantodwi" (profile)
8. WhatsApp Number* — tel, required — "+62 811 2343 432" (profile)
9. Are you willing to move to Bali?* — radio, required — TODO(you) (options: Yes, No, Already there)
10. Are you married or do you have kids?* — radio, required — TODO(you) (options: Single, no kids, In a relationship, Married, Married, with kids, Have kids)
11. Would you rather go out to a party with strangers or stay at home and watch a movie, maybe with friends? — slider 0 to 100, optional — TODO(you)
12. Current Monthly Salary* — number with currency select, required — TODO(you) (currency options: IDR (Rp), USD ($), EUR (€))
13. Favorite Technologies* — multi-select tag input, required — "React", "Next.js", "TypeScript", "Tailwind CSS", "Strapi", "Remix" (profile)
14. What's something cool you've built or helped build that you're really proud of?* — textarea, required — drafted below
15. Continue to Coding Test — button, required — advances to step 2 (drafted)

Drafted answer for field 14:

> One project I'm proud of is the rebuild of 1RPC.io at Automata Network. The old site was slow and hard to extend, so I moved it to Next.js with SSR, styled it with Panda CSS and cleaned up the data fetching. Page load dropped by more than half, and we saw better SEO visibility for our privacy relay keywords. I also set up the CI/CD with GitHub Actions and handled the deploy.

Step 2 is a coding test and was not enumerated in detail. Step 3 is a next-steps screen. No EEO or voluntary disclosure fields appeared in step 1.

## Cover letter

Hi Desent team,

I'd like to apply for the Front End Developer role.

I've been working with React, Next.js, TypeScript and Tailwind CSS for the last few years. I currently maintain a large Next.js codebase, where I work on interactivity, SEO, types and schema validation. Earlier, at Automata Network, I rebuilt 1RPC.io with Next.js and SSR, cut page load by more than half and improved our SEO visibility.

I also come from a design background. I spent years doing UI and UX design before moving fully into frontend, so working from Figma specs, checking breakpoints by hand and keeping accessibility in mind is part of how I build, not an afterthought.

The mix of German and Indonesian teams is a good fit for me. I'm in Yogyakarta, I work well with flexible hours, and I can communicate in English and Bahasa Indonesia.

I'd be happy to do the coding challenge.

Best,
Arvianto

## Special instructions

None detected. The full JD and the form have no magic word, codeword or instruction trap.

## Form notes

- ATS: custom Next.js application form on the Desent site (`/apply`). Public, no login.
- Shape: three steps. Step 1 is General Information, step 2 is the Coding Test, step 3 is Next Steps. The position select is prefilled by the `preSelect=1` query parameter.
- Honeypot survey: no hidden or off-screen fields found in the rendered DOM. The only near-invisible input is the react-select search box for Favorite Technologies, which is a normal 3 by 20 px search input. No instruction-trap fields.
- Sensitive questions: date of birth, marital status and children, current monthly salary and the party slider are all TODO(you). They block submission under the no-TODO rule.
- The listing says remote, but "Are you willing to move to Bali?" and the Bali retreat benefit suggest some on-site expectation. The answer is deliberately left to the user.
- Age and remote status are annotations only, per the manual-check rules.

## Log

- 2026-12-03 19:26: drafted by a manual /jd check (no sweep, no SerpAPI credits). Canonical URL is the company's own position page. Avoid gate run on title, company and full JD text, no match. Form enumerated from the live page in the browser panel.
- 2026-12-05 06:57: application submitted manually by the user; confirmation email received. Coding test (step 2) pending on the user's side.
