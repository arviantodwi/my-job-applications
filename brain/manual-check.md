# Manual posting check

One procedure for any job posting pasted into chat. No slash command. Carry reads this file and `brain/pipeline.md` in full before acting. Work only in `/Users/arvi/Repos/Job Applications`. Apply nothing: the user submits manually.

## Input

Paste one URL or several, separated by spaces or new lines. Process each URL independently and report each result. Take only the URLs from the message; ignore other text.

## Access mode

For each URL, look up its domain in `brain/access-modes.md`:

- `public-json`: fetch the vendor board API directly.
- `public-html`: plain public GET, no browser.
- `browser`: use Carry's browser (`openbot_browser`).
- `login-walled`: browser plus a login handoff.
- `discovery-only`: read only, find the employer's ATS page, never fill or submit.

An unknown domain gets a public GET first. If it answers with a login wall, 403, CAPTCHA or a JavaScript-only shell, switch to the browser. Never work around a block.

Social pages such as LinkedIn, X and Telegram are discovery only: record the company and role, cross-reference the employer's own ATS page, and prefer that URL in the draft. On any page, Carry never enters credentials and never submits a form.

## Login handoff

Open the URL in one dedicated `openbot_browser` tab and snapshot it. If a login wall appears, tell the user the tab is open, ask them to sign in there, end the turn and wait. When they reply, re-open the URL and continue. Never ask for passwords; the browser tab is the only login surface. Use `openbot_browser.request_takeover` for a human step such as a passkey. Browser sessions persist, so one sign-in can cover several URLs.

If several pasted URLs need login, open those tabs and ask once, then resume all of them after the reply. If a page is still unreadable after login, stop that URL and say so.

## Per posting

1. **Resolve.** Find the canonical posting: employer ATS page first, then company careers page. If resolution fails, use what is publicly visible and say so in `## Form notes`.
2. **Gates.** Pre-fetch on title, company and slug against `brain/profile/preferences.md` `## Avoided fields` and `## Blocked companies`, then post-fetch on the full JD text. Any match: hard skip, tell the user why, and log it.
3. **Dedupe.** Canonicalize the URL and compare against `brain/seen-urls.md` and `drafts/**` frontmatter. Already seen: point at the existing note instead of writing a new one.
4. **Fetch and score.** Read the full JD from the public page or browser snapshot. Annotate age and remote status in the note. These are annotations, never rejections: the user brought the posting. Score 0 to 10 against `brain/profile/profile.md` and the rules in `brain/profile/preferences.md`.
5. **Draft.** Write the note with the full contract in `brain/pipeline.md`, frontmatter `source: manual`, a `## Fields` manifest from visible fields only, the honeypot survey, the magic-word check, and a cover letter in the profile tone.
6. **Log.** Append the drafted canonical URL to `brain/seen-urls.md` and one manual entry to `brain/run-log.md`. Never move the poll anchors.

## Report

For each URL: drafted with its score, skipped with the reason, or the error. No other output.
