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
- results: N new, N seen-before, N rejected (stale N, spam N, non-remote N)
- drafted: N (cap 8, target 6)
- capability changes: domain -> mode (reason), or none
- notes: anything odd worth remembering
```

## Entries

(no runs yet)
