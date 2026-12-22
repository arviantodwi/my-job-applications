# Access modes

Small lookup table for `brain/manual-check.md`. Add a row to cover a new site; the check procedure never changes.

| Domain pattern | Mode | Notes |
|---|---|---|
| `jobs.ashbyhq.com`, `boards.greenhouse.io`, `job-boards.greenhouse.io`, `jobs.lever.co`, `apply.workable.com`, `*.recruitee.com`, `jobs.smartrecruiters.com`, `*.breezy.hr` | public-json | Public board API, no browser |
| `*.wellfound.com` | browser | JS-rendered; the posting was public when logged out on 2026-12-15 |
| `linkedin.com` | discovery-only | Read only. Find the employer ATS URL and use it in the draft. Never fill or submit. |
| `x.com`, `twitter.com`, `t.me` | discovery-only | Social post. Find the employer ATS URL. Never fill or submit. |
| `*.himalayas.app` | browser | Added on request 2026-12-22. Domain and mode unverified; the first live check decides between browser and login-walled. |

Unknown domain: try a plain public GET first. A login wall, 403, CAPTCHA or a JavaScript-only shell means switch to the browser. Never sign in outside the browser tab. Never submit a form.
