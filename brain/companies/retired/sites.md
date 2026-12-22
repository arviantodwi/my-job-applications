# Sites to query

This file is yours. The run agent reads it and keeps `brain/companies/batches.md` (a generated cache) in sync with it.

Rules:

- One domain per line inside the block below. Blank lines and `#` comments are ignored.
- Add new sites at the BOTTOM of the list, that keeps every existing batch stable.
- No capability tags needed: the agent detects json/browser automatically and records the result in `brain/companies/batches.md`.
- Never edit `brain/companies/batches.md` by hand.

## Query

Text appended after the `site:` operators of every batch. Note: Google cannot negate date operators, so the old `-after:2025-03-20` did nothing and was dropped. Freshness comes from the run cadence plus dedupe, not from the query.

```
(engineer | developer | SDE) "remote" -staff -principal -hybrid
```

The `SDE` token exists so titles using the bare acronym still match the OR group. `lead` is deliberately not excluded here: lead roles are scored per the lead gate in `brain/pipeline.md` (hands-on coding and small team only). Role aliases beyond that live in `brain/profile/preferences.md` under `## Role keywords`: they drive title matching and the rotating role-targeted variant queries, not this base query.

## List

```
greenhouse.io
lever.co
jobs.ashbyhq.com
app.dover.io
freshteam.com
apply.workable.com
recruitee.com
notion.site
join.com
keka.com
smartrecruiters.com
breezy.hr
zohorecruit.com
rippling.com
snaphunt.com
allremote.jobs
myworkdayjobs.com
20byte.com
eternaindonesia.com
teamtailor.com
```
