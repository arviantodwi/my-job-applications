# Run log

Append-only. One entry per run, newest LAST. The next run's dedupe window anchors on the date of the last entry whose status is `success` or `partial`. A failed run leaves the anchor untouched, so the next run covers the gap.

## Entry template (copy, fill, append)

```
## Run NNN — YYYY-MM-DD HH:mm
- status: success | partial | failed
- window: since YYYY-MM-DD (anchor from previous entry; "all time" on the first run)
- credits: core X, depth X, variant X, total X — month estimate X/250
- batches: B1 ok/failed, B2 ok/failed, B3 ok/failed
- cache: unchanged | rebuilt (reason)
- results: N new, N seen-before, N avoided-field, N rejected (stale N, spam N, non-remote N)
- drafted: N (cap 8, target 6)
- capability changes: domain -> mode (reason), or none
- notes: anything odd worth remembering
```

## Entries

## Manual check template (copy, fill, append; never changes the run window anchor)

```
## Manual check — YYYY-MM-DD HH:mm
- url: <original URL the user gave>
- resolved: <canonical ATS posting url, or "unresolved: what was used instead">
- outcome: drafted | skipped (reason) | failed (reason)
- score: N (role_family: <family or none>)
- avoided-field match: none | <family + matched keyword>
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
- 3 credits spent on SerpAPI assembly validation tests (AND-join zero-result test, 6-site OR test, 3-site OR test), before the schedule existed.
- Month estimate: 3/250 used.
