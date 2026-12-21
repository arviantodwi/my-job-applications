# Vendors

Public JSON board APIs for the poller. Each vendor block gives the list endpoint, the list shape, the job fields and how to get the full description. Endpoints marked verified were probed live on 2026-12-17.

## greenhouse (verified: stripe, HTTP 200)

- List: `https://boards-api.greenhouse.io/v1/boards/{slug}/jobs`
- Shape: `{ "jobs": [ { "id", "title", "absolute_url", "location": { "name" }, "first_published", "updated_at" } ] }`
- Fields: title, url `absolute_url`, location `location.name`, posted `first_published` (fallback `updated_at`), id `id`.
- Description: not in list. Detail: `https://boards-api.greenhouse.io/v1/boards/{slug}/jobs/{id}` gives HTML `content` (entity-encoded).
- Apply form: `absolute_url` links to the company site; the board apply page is `https://job-boards.greenhouse.io/{slug}/jobs/{id}`.

## lever (verified: api live, structured JSON)

- List: `https://api.lever.co/v0/postings/{slug}?mode=json`
- Shape: array of `{ "id", "text", "hostedUrl", "categories": { "location", "team", "commitment" }, "workplaceType", "createdAt", "descriptionPlain" }`
- Fields: title `text`, url `hostedUrl`, location `categories.location`, posted `createdAt`, description `descriptionPlain` (no detail fetch needed).

## ashby (verified: posthog, HTTP 200)

- List: `https://api.ashbyhq.com/posting-api/job-board/{slug}`
- Shape: `{ "jobs": [ { "id", "title", "location", "secondaryLocations", "isRemote", "workplaceType", "publishedAt", "jobUrl", "applyUrl", "descriptionHtml", "descriptionPlain", "department", "team", "employmentType" } ] }`
- Fields: title, url `jobUrl`, apply `applyUrl`, location `location` + `secondaryLocations`, remote `isRemote`/`workplaceType`, posted `publishedAt`, description `descriptionPlain` (no detail fetch needed).

## workable (verified: spreaker account, HTTP 200)

- List: `https://apply.workable.com/api/v1/widget/accounts/{slug}?details=true`
- Shape: `{ "name", "jobs": [ { "title", "shortcode", "url", "location": { "city", "country", ... }, "telecommuting", "published_on", "description" } ] }`
- Fields: title, url `url`, location `location` object, remote `telecommuting`, posted `published_on`; description in list when present, else detail `https://apply.workable.com/api/v1/accounts/{slug}/jobs/{shortcode}` (or the job URL).

## recruitee (verified: tether, HTTP 200)

- List: `https://{slug}.recruitee.com/api/offers/`
- Shape: `{ "offers": [ { "id", "title", "careers_url", "careers_apply_url", "locations": [ { "city", "country", ... } ], "location", "remote", "hybrid", "created_at", "published_at", "description" } ] }`
- Fields: title, url `careers_url`, apply `careers_apply_url`, location `locations` (fallback `location`), remote flags `remote`/`hybrid`/`on_site`, posted `published_at` (fallback `created_at`), description in list (no detail fetch needed).

## smartrecruiters (verified: endpoint returns JSON)

- List: `https://api.smartrecruiters.com/v1/companies/{slug}/postings`
- Shape: `{ "offset", "limit", "totalFound", "content": [ { "id", "name", "location": { "city", "country", "remote" }, "releasedDate", "ref" } ] }`
- Fields: title `name`, url `ref`, location `location`, posted `releasedDate`.
- Description: detail `https://api.smartrecruiters.com/v1/companies/{slug}/postings/{id}`.

## breezy (verified: uvation, HTTP 200)

- List: `https://{slug}.breezy.hr/json`
- Shape: array of `{ "id", "friendly_id", "name", "url", "location": { "country": { "name" }, "is_remote", "remote_details" }, "locations", "published_date", "description", "type", "department" }`
- Fields: title `name`, url `url`, location `location` + `locations`, remote `location.is_remote`, posted `published_date`, description in list (no detail fetch needed).

## Not pollable (skip in discovery, do not add to the registry)

- myworkdayjobs.com: JS-heavy, no public JSON. Browser only, out of scope.
- freshteam.com, app.dover.io, zohorecruit.com, rippling.com, join.com, notion.site, allremote.jobs, 20byte.com, eternaindonesia.com: no known public JSON API.

## Board URL patterns (discovery parsing)

| URL pattern | Vendor | Slug |
|---|---|---|
| `boards.greenhouse.io/{slug}/...` or `job-boards.greenhouse.io/{slug}/...` | greenhouse | first path segment |
| `jobs.lever.co/{slug}/...` | lever | first path segment |
| `jobs.ashbyhq.com/{slug}/...` | ashby | first path segment |
| `apply.workable.com/{slug}/...` | workable | first path segment |
| `{slug}.recruitee.com/...` | recruitee | subdomain |
| `jobs.smartrecruiters.com/{slug}/...` | smartrecruiters | first path segment |
| `{slug}.breezy.hr/...` | breezy | subdomain |
