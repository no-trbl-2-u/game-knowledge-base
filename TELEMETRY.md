# TELEMETRY.md — corpus scan log

Appended by the deterministic scripts (via `scripts/telemetry-log.mjs`):
validate-okf (full-corpus runs only — the per-file post-write hook does
not log), check-links, generate-index, and the sidecar generator. Newest
rows last; the writer keeps the most recent 400 rows.

`complete` means the scan covered its whole intended scope; `findings`
counts whatever that pass flags (schema findings, dead links, ...).
Rows are point-in-time data — do not edit by hand, do not treat as a
work queue. The AI passes (scout/librarian/patterns/audit) have their
own logs (`patterns/RUNLOG.md`, run issues); this file is the
deterministic tier's.

| when (UTC) | pass | scope | scanned | findings | complete | note |
|---|---|---|---|---|---|---|
| 2026-07-17T15:52:20Z | validate-okf | full corpus + index/sidecar freshness | 2420 files | 0 | yes | - |
| 2026-07-17T15:52:20Z | generate-index | games/**/*.okf.md frontmatter | 53 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-07-18T13:14:10Z | generate-index | games/**/*.okf.md frontmatter | 54 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-07-18T13:14:11Z | validate-okf | full corpus + index/sidecar freshness | 2432 files | 0 | yes | - |
| 2026-07-19T06:03:47Z | generate-index | games/**/*.okf.md frontmatter | 55 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-07-19T06:03:48Z | validate-okf | full corpus + index/sidecar freshness | 2443 files | 2 | yes | - |
| 2026-07-19T06:05:02Z | generate-index | games/**/*.okf.md frontmatter | 55 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-07-19T06:05:03Z | validate-okf | full corpus + index/sidecar freshness | 2444 files | 0 | yes | - |
| 2026-07-19T06:05:22Z | validate-okf | full corpus + index/sidecar freshness | 2444 files | 0 | yes | - |
| 2026-07-19T07:52:00Z | validate-okf | full corpus + index/sidecar freshness | 2470 files | 0 | yes | - |
| 2026-07-19T07:53:13Z | generate-index | games/**/*.okf.md frontmatter | 55 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-07-19T07:53:14Z | validate-okf | full corpus + index/sidecar freshness | 2470 files | 0 | yes | - |
| 2026-07-20T06:04:14Z | validate-okf | full corpus + index/sidecar freshness | 2482 files | 0 | yes | - |
| 2026-07-20T06:04:14Z | generate-index | games/**/*.okf.md frontmatter | 57 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-07-20T07:04:34Z | generate-index | games/**/*.okf.md frontmatter | 57 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-07-20T07:04:35Z | validate-okf | full corpus + index/sidecar freshness | 2482 files | 0 | yes | - |
| 2026-07-20T07:04:51Z | validate-okf | full corpus + index/sidecar freshness | 2482 files | 0 | yes | - |
| 2026-07-22T15:49:40Z | validate-okf | full corpus + index/sidecar freshness | 2482 files | 0 | yes | - |
| 2026-07-22T20:15:16Z | validate-okf | full corpus + index/sidecar freshness | 2495 files | 0 | yes | - |
| 2026-07-22T20:15:16Z | generate-index | games/**/*.okf.md frontmatter | 59 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-07-22T20:15:43Z | validate-okf | full corpus + index/sidecar freshness | 2495 files | 0 | yes | - |
| 2026-07-22T20:16:23Z | validate-okf | full corpus + index/sidecar freshness | 2495 files | 0 | yes | - |
| 2026-07-23T02:01:14Z | generate-index | games/**/*.okf.md frontmatter | 61 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-07-23T02:01:14Z | validate-okf | full corpus + index/sidecar freshness | 2508 files | 0 | yes | - |
| 2026-07-23T02:02:01Z | validate-okf | full corpus + index/sidecar freshness | 2508 files | 0 | yes | - |
| 2026-07-23T02:03:01Z | validate-okf | full corpus + index/sidecar freshness | 2508 files | 0 | yes | - |
| 2026-07-23T02:04:46Z | validate-okf | full corpus + index/sidecar freshness | 2508 files | 0 | yes | - |
| 2026-07-23T02:05:23Z | validate-okf | full corpus + index/sidecar freshness | 2508 files | 0 | yes | - |
| 2026-07-23T06:05:26Z | validate-okf | full corpus + index/sidecar freshness | 2519 files | 1 | yes | - |
| 2026-07-23T06:05:26Z | generate-index | games/**/*.okf.md frontmatter | 62 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-07-23T06:06:43Z | generate-index | games/**/*.okf.md frontmatter | 62 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-07-23T06:06:44Z | validate-okf | full corpus + index/sidecar freshness | 2520 files | 1 | yes | - |
| 2026-07-23T06:07:09Z | validate-okf | full corpus + index/sidecar freshness | 2520 files | 0 | yes | - |
| 2026-07-23T06:07:09Z | generate-index | games/**/*.okf.md frontmatter | 62 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-07-23T06:07:30Z | validate-okf | full corpus + index/sidecar freshness | 2520 files | 0 | yes | - |
| 2026-07-23T20:23:58Z | generate-index | games/**/*.okf.md frontmatter | 62 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-07-23T20:23:59Z | validate-okf | full corpus + index/sidecar freshness | 2529 files | 0 | yes | - |
| 2026-07-24T06:05:42Z | generate-index | games/**/*.okf.md frontmatter | 63 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-07-24T06:05:42Z | validate-okf | full corpus + index/sidecar freshness | 2541 files | 0 | yes | - |
| 2026-07-24T06:05:57Z | validate-okf | full corpus + index/sidecar freshness | 2541 files | 0 | yes | - |
| 2026-07-26T06:38:12Z | validate-okf | full corpus + index/sidecar freshness | 2571 files | 202 | yes | - |
| 2026-07-26T06:38:12Z | generate-index | games/**/*.okf.md frontmatter | 76 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-07-26T06:41:30Z | generate-index | games/**/*.okf.md frontmatter | 75 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-07-26T06:41:30Z | validate-okf | full corpus + index/sidecar freshness | 2581 files | 0 | yes | - |
| 2026-07-26T06:45:50Z | check-links | all frontmatter url: in KnowledgeBase/ | 1944 unique  | 88 | yes | 14 dead, 74 suspect |
| 2026-07-26T06:48:55Z | generate-index | games/**/*.okf.md frontmatter | 75 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-07-26T06:48:56Z | validate-okf | full corpus + index/sidecar freshness | 2581 files | 0 | yes | - |
| 2026-07-26T06:50:56Z | check-links | all frontmatter url: in KnowledgeBase/ | 1944 unique  | 82 | yes | 3 dead, 79 suspect |
| 2026-07-26T06:51:16Z | validate-okf | full corpus + index/sidecar freshness | 2581 files | 0 | yes | - |
| 2026-07-27T06:08:56Z | generate-index | games/**/*.okf.md frontmatter | 76 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-07-27T06:08:57Z | validate-okf | full corpus + index/sidecar freshness | 2593 files | 0 | yes | - |
| 2026-07-27T07:04:17Z | generate-index | games/**/*.okf.md frontmatter | 76 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-07-27T07:04:18Z | validate-okf | full corpus + index/sidecar freshness | 2593 files | 0 | yes | - |
| 2026-07-28T06:05:25Z | validate-okf | full corpus + index/sidecar freshness | 2605 files | 0 | yes | - |
| 2026-07-28T06:05:25Z | generate-index | games/**/*.okf.md frontmatter | 77 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-07-30T12:03:17Z | generate-index | games/**/*.okf.md frontmatter | 77 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-07-30T12:03:17Z | validate-okf | full corpus + index/sidecar freshness | 2605 files | 0 | yes | - |
| 2026-07-30T13:06:11Z | validate-okf | full corpus + index/sidecar freshness | 2605 files | 8 | yes | - |
| 2026-07-30T13:06:53Z | validate-okf | full corpus + index/sidecar freshness | 2605 files | 0 | yes | - |
| 2026-07-30T13:22:42Z | generate-index | games/**/*.okf.md frontmatter | 77 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-07-30T13:22:42Z | generate-sidecars | dawncaster/cards/*.okf.md | 1692 cards | 0 | yes | wrote 3 sidecar files |
| 2026-07-30T13:22:42Z | validate-okf | full corpus + index/sidecar freshness | 2605 files | 0 | yes | - |
| 2026-07-30T13:24:40Z | validate-okf | full corpus + index/sidecar freshness | 2605 files | 0 | yes | - |
| 2026-07-30T13:38:19Z | generate-sidecars | dawncaster/cards/*.okf.md | 1692 cards | 0 | yes | wrote 3 sidecar files |
| 2026-07-30T13:38:19Z | generate-index | games/**/*.okf.md frontmatter | 77 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-07-30T13:38:19Z | validate-okf | full corpus + index/sidecar freshness | 2605 files | 8 | yes | - |
| 2026-07-30T13:39:33Z | generate-sidecars | dawncaster/cards/*.okf.md | 1692 cards | 0 | yes | wrote 3 sidecar files |
| 2026-07-30T13:39:33Z | validate-okf | full corpus + index/sidecar freshness | 2605 files | 0 | yes | - |
| 2026-07-30T13:39:33Z | generate-index | games/**/*.okf.md frontmatter | 77 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-07-30T13:41:49Z | validate-okf | full corpus + index/sidecar freshness | 2605 files | 0 | yes | - |
| 2026-07-30T13:52:18Z | generate-index | games/**/*.okf.md frontmatter | 77 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-07-30T13:52:18Z | validate-okf | full corpus + index/sidecar freshness | 2605 files | 0 | yes | - |
| 2026-07-30T13:52:18Z | generate-sidecars | dawncaster/cards/*.okf.md | 1692 cards | 0 | yes | wrote 3 sidecar files |
| 2026-07-31T00:38:46Z | validate-okf | full corpus + index/sidecar freshness | 2605 files | 0 | yes | - |
| 2026-07-31T00:40:05Z | generate-index | games/**/*.okf.md frontmatter | 77 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-07-31T00:40:05Z | validate-okf | full corpus + index/sidecar freshness | 2605 files | 0 | yes | - |
| 2026-07-31T05:25:15Z | validate-okf | full corpus + index/sidecar freshness | 2605 files | 0 | yes | - |
| 2026-07-31T05:25:15Z | generate-index | games/**/*.okf.md frontmatter | 77 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-07-31T06:09:40Z | generate-index | games/**/*.okf.md frontmatter | 77 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-07-31T06:09:41Z | validate-okf | full corpus + index/sidecar freshness | 2611 files | 0 | yes | - |
| 2026-07-31T07:14:55Z | validate-okf | full corpus + index/sidecar freshness | 2620 files | 0 | yes | - |
| 2026-07-31T07:14:55Z | generate-index | games/**/*.okf.md frontmatter | 77 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-07-31T07:15:57Z | validate-okf | full corpus + index/sidecar freshness | 2620 files | 0 | yes | - |
| 2026-07-31T07:15:57Z | generate-index | games/**/*.okf.md frontmatter | 77 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-07-31T07:44:51Z | validate-okf | full corpus + index/sidecar freshness | 2620 files | 0 | yes | - |
| 2026-07-31T07:44:51Z | generate-index | games/**/*.okf.md frontmatter | 77 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-07-31T08:15:35Z | generate-index | games/**/*.okf.md frontmatter | 77 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-07-31T08:15:35Z | validate-okf | full corpus + index/sidecar freshness | 2620 files | 0 | yes | - |
| 2026-07-31T08:43:50Z | validate-okf | full corpus + index/sidecar freshness | 2620 files | 0 | yes | - |
| 2026-07-31T08:43:50Z | generate-index | games/**/*.okf.md frontmatter | 77 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-07-31T16:44:35Z | validate-okf | full corpus + index/sidecar freshness | 2611 files | 0 | yes | - |
| 2026-07-31T16:44:35Z | generate-index | games/**/*.okf.md frontmatter | 77 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-07-31T20:40:26Z | generate-index | games/**/*.okf.md frontmatter | 77 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-07-31T20:40:26Z | validate-okf | full corpus + index/sidecar freshness | 2611 files | 0 | yes | - |
| 2026-07-31T22:40:10Z | validate-okf | full corpus + index/sidecar freshness | 2611 files | 0 | yes | - |
| 2026-07-31T22:51:13Z | validate-okf | full corpus + index/sidecar freshness | 2611 files | 0 | yes | - |
| 2026-08-01T00:40:31Z | validate-okf | full corpus + index/sidecar freshness | 2611 files | 0 | yes | - |
| 2026-08-01T00:58:57Z | validate-okf | full corpus + index/sidecar freshness | 2611 files | 0 | yes | - |
| 2026-08-01T01:10:13Z | validate-okf | full corpus + index/sidecar freshness | 2611 files | 0 | yes | - |
| 2026-08-01T01:23:04Z | validate-okf | full corpus + index/sidecar freshness | 2611 files | 0 | yes | - |
| 2026-08-01T01:40:16Z | validate-okf | full corpus + index/sidecar freshness | 2611 files | 0 | yes | - |
| 2026-08-01T01:51:32Z | validate-okf | full corpus + index/sidecar freshness | 2611 files | 0 | yes | - |
| 2026-08-01T03:50:31Z | validate-okf | full corpus + index/sidecar freshness | 2611 files | 0 | yes | - |
| 2026-08-01T07:33:32Z | generate-index | games/**/*.okf.md frontmatter | 77 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-08-01T07:33:32Z | validate-okf | full corpus + index/sidecar freshness | 2620 files | 0 | yes | - |
| 2026-08-01T08:07:55Z | validate-okf | full corpus + index/sidecar freshness | 2616 files | 0 | yes | - |
| 2026-08-01T08:33:48Z | validate-okf | full corpus + index/sidecar freshness | 2625 files | 0 | yes | - |
| 2026-08-01T08:44:51Z | generate-index | games/**/*.okf.md frontmatter | 77 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-08-01T08:44:52Z | validate-okf | full corpus + index/sidecar freshness | 2629 files | 0 | yes | - |
| 2026-08-01T09:20:13Z | validate-okf | full corpus + index/sidecar freshness | 2625 files | 2 | yes | - |
| 2026-08-01T09:21:34Z | validate-okf | full corpus + index/sidecar freshness | 2625 files | 0 | yes | - |
| 2026-08-01T09:59:15Z | generate-index | games/**/*.okf.md frontmatter | 77 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-08-01T09:59:16Z | validate-okf | full corpus + index/sidecar freshness | 2625 files | 0 | yes | - |
| 2026-08-01T10:00:19Z | generate-index | games/**/*.okf.md frontmatter | 77 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-08-01T10:00:20Z | validate-okf | full corpus + index/sidecar freshness | 2625 files | 0 | yes | - |
| 2026-08-01T10:07:54Z | validate-okf | full corpus + index/sidecar freshness | 2625 files | 0 | yes | - |
| 2026-08-01T10:21:19Z | generate-index | games/**/*.okf.md frontmatter | 78 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-08-01T10:21:20Z | validate-okf | full corpus + index/sidecar freshness | 2637 files | 0 | yes | - |
| 2026-08-01T10:21:37Z | generate-index | games/**/*.okf.md frontmatter | 78 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-08-01T10:21:38Z | validate-okf | full corpus + index/sidecar freshness | 2637 files | 0 | yes | - |
| 2026-08-01T10:35:30Z | validate-okf | full corpus + index/sidecar freshness | 2637 files | 0 | yes | - |
| 2026-08-02T13:05:31Z | validate-okf | full corpus + index/sidecar freshness | 2637 files | 0 | yes | - |
| 2026-08-02T15:11:10Z | generate-index | games/**/*.okf.md frontmatter | 78 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-08-02T15:11:11Z | validate-okf | full corpus + index/sidecar freshness | 2646 files | 0 | yes | - |
| 2026-08-02T15:19:06Z | validate-okf | full corpus + index/sidecar freshness | 2637 files | 0 | yes | - |
| 2026-08-02T15:19:06Z | generate-index | games/**/*.okf.md frontmatter | 78 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-08-02T15:33:21Z | validate-okf | full corpus + index/sidecar freshness | 2637 files | 0 | yes | - |
| 2026-08-02T15:36:59Z | generate-index | games/**/*.okf.md frontmatter | 78 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-08-02T15:37:00Z | validate-okf | full corpus + index/sidecar freshness | 2646 files | 0 | yes | - |
| 2026-08-02T15:37:03Z | generate-index | games/**/*.okf.md frontmatter | 78 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-08-02T15:37:03Z | validate-okf | full corpus + index/sidecar freshness | 2637 files | 0 | yes | - |
| 2026-08-02T15:39:57Z | generate-index | games/**/*.okf.md frontmatter | 78 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-08-02T15:39:57Z | validate-okf | full corpus + index/sidecar freshness | 2637 files | 0 | yes | - |
| 2026-08-02T16:51:57Z | generate-index | games/**/*.okf.md frontmatter | 78 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-08-02T16:51:59Z | validate-okf | full corpus + index/sidecar freshness | 2646 files | 0 | yes | - |
| 2026-08-02T16:52:05Z | generate-index | games/**/*.okf.md frontmatter | 78 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-08-02T16:52:05Z | validate-okf | full corpus + index/sidecar freshness | 2637 files | 0 | yes | - |
| 2026-08-03T15:37:56Z | generate-index | games/**/*.okf.md frontmatter | 78 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-08-03T15:37:57Z | validate-okf | full corpus + index/sidecar freshness | 2637 files | 0 | yes | - |
| 2026-08-04T14:10:21Z | validate-okf | full corpus + index/sidecar freshness | 2637 files | 0 | yes | - |
| 2026-08-04T16:10:31Z | validate-okf | full corpus + index/sidecar freshness | 2637 files | 0 | yes | - |
| 2026-08-04T16:10:31Z | generate-index | games/**/*.okf.md frontmatter | 78 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-08-04T17:52:45Z | generate-sidecars | dawncaster/cards/*.okf.md | 1692 cards | 0 | yes | wrote 3 sidecar files |
| 2026-08-04T17:52:45Z | generate-index | games/**/*.okf.md frontmatter | 78 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-08-04T17:52:46Z | validate-okf | full corpus + index/sidecar freshness | 2637 files | 0 | yes | - |
| 2026-08-04T18:29:20Z | validate-okf | full corpus + index/sidecar freshness | 2637 files | 0 | yes | - |
| 2026-08-04T18:29:20Z | generate-index | games/**/*.okf.md frontmatter | 78 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-08-04T21:48:59Z | validate-okf | full corpus + index/sidecar freshness | 2649 files | 0 | yes | - |
| 2026-08-04T21:48:59Z | generate-index | games/**/*.okf.md frontmatter | 79 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-08-04T21:49:26Z | validate-okf | full corpus + index/sidecar freshness | 2649 files | 0 | yes | - |
| 2026-08-04T21:49:26Z | generate-index | games/**/*.okf.md frontmatter | 79 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-08-05T00:04:40Z | generate-index | games/**/*.okf.md frontmatter | 79 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-08-05T00:04:41Z | validate-okf | full corpus + index/sidecar freshness | 2649 files | 0 | yes | - |
| 2026-08-05T00:05:17Z | generate-index | games/**/*.okf.md frontmatter | 79 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-08-05T00:05:17Z | validate-okf | full corpus + index/sidecar freshness | 2658 files | 0 | yes | - |
| 2026-08-05T02:09:39Z | generate-index | games/**/*.okf.md frontmatter | 80 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-08-05T02:09:39Z | validate-okf | full corpus + index/sidecar freshness | 2661 files | 0 | yes | - |
| 2026-08-05T02:10:03Z | generate-index | games/**/*.okf.md frontmatter | 80 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-08-05T02:10:04Z | validate-okf | full corpus + index/sidecar freshness | 2661 files | 0 | yes | - |
| 2026-08-08T01:20:18Z | generate-index | games/**/*.okf.md frontmatter | 80 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-08-08T01:22:35Z | validate-okf | full corpus + index/sidecar freshness | 2670 files | 0 | yes | - |
| 2026-08-08T06:19:39Z | generate-index | games/**/*.okf.md frontmatter | 80 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-08-08T06:19:39Z | validate-okf | full corpus + index/sidecar freshness | 2670 files | 0 | yes | - |
| 2026-08-08T09:03:18Z | generate-index | games/**/*.okf.md frontmatter | 80 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-08-08T09:03:49Z | generate-index | games/**/*.okf.md frontmatter | 80 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-08-08T09:03:50Z | validate-okf | full corpus + index/sidecar freshness | 2678 files | 0 | yes | - |
| 2026-08-10T15:38:26Z | generate-index | games/**/*.okf.md frontmatter | 81 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-08-10T15:38:27Z | validate-okf | full corpus + index/sidecar freshness | 2682 files | 0 | yes | - |
| 2026-08-10T15:38:49Z | generate-index | games/**/*.okf.md frontmatter | 81 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-08-10T15:38:49Z | validate-okf | full corpus + index/sidecar freshness | 2682 files | 0 | yes | - |
| 2026-08-10T18:22:56Z | generate-index | games/**/*.okf.md frontmatter | 81 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-08-10T18:23:37Z | generate-index | games/**/*.okf.md frontmatter | 81 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-08-10T18:24:12Z | validate-okf | full corpus + index/sidecar freshness | 2690 files | 0 | yes | - |
| 2026-08-10T18:24:12Z | generate-index | games/**/*.okf.md frontmatter | 81 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-08-10T19:39:18Z | validate-okf | full corpus + index/sidecar freshness | 2690 files | 0 | yes | - |
| 2026-08-10T19:39:18Z | generate-index | games/**/*.okf.md frontmatter | 81 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-08-10T19:40:33Z | generate-index | games/**/*.okf.md frontmatter | 81 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-08-10T19:41:04Z | validate-okf | full corpus + index/sidecar freshness | 2718 files | 0 | yes | - |
| 2026-08-10T19:51:57Z | generate-index | games/**/*.okf.md frontmatter | 81 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-08-10T19:52:01Z | validate-okf | full corpus + index/sidecar freshness | 2718 files | 0 | yes | - |
| 2026-08-10T20:02:18Z | validate-okf | full corpus + index/sidecar freshness | 2718 files | 0 | yes | - |
| 2026-08-10T20:02:18Z | generate-index | games/**/*.okf.md frontmatter | 81 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-08-10T20:13:00Z | validate-okf | full corpus + index/sidecar freshness | 2718 files | 0 | yes | - |
| 2026-08-10T20:13:00Z | generate-index | games/**/*.okf.md frontmatter | 81 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-08-11T06:19:38Z | generate-index | games/**/*.okf.md frontmatter | 81 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-08-11T06:19:42Z | validate-okf | full corpus + index/sidecar freshness | 2718 files | 0 | yes | - |
| 2026-08-12T13:26:18Z | generate-index | games/**/*.okf.md frontmatter | 81 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-08-12T13:26:27Z | validate-okf | full corpus + index/sidecar freshness | 2718 files | 0 | yes | - |
| 2026-08-12T13:28:51Z | generate-index | games/**/*.okf.md frontmatter | 81 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-08-12T13:28:52Z | validate-okf | full corpus + index/sidecar freshness | 2718 files | 0 | yes | - |
| 2026-08-12T21:57:04Z | generate-index | games/**/*.okf.md frontmatter | 81 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-08-12T21:57:05Z | validate-okf | full corpus + index/sidecar freshness | 2718 files | 0 | yes | - |
| 2026-08-12T21:58:13Z | validate-okf | full corpus + index/sidecar freshness | 2718 files | 0 | yes | - |
| 2026-08-12T21:58:13Z | generate-index | games/**/*.okf.md frontmatter | 81 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-08-12T22:07:41Z | generate-index | games/**/*.okf.md frontmatter | 81 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-08-12T22:07:42Z | validate-okf | full corpus + index/sidecar freshness | 2718 files | 0 | yes | - |
| 2026-08-13T06:11:35Z | generate-index | games/**/*.okf.md frontmatter | 81 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-08-13T06:11:35Z | validate-okf | full corpus + index/sidecar freshness | 2718 files | 0 | yes | - |
| 2026-08-13T06:15:02Z | generate-index | games/**/*.okf.md frontmatter | 81 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-08-13T06:15:02Z | validate-okf | full corpus + index/sidecar freshness | 2718 files | 0 | yes | - |
| 2026-08-13T06:15:53Z | generate-index | games/**/*.okf.md frontmatter | 81 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-08-13T06:15:54Z | validate-okf | full corpus + index/sidecar freshness | 2718 files | 0 | yes | - |
| 2026-08-13T17:05:19Z | generate-index | games/**/*.okf.md frontmatter | 81 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-08-13T17:05:20Z | validate-okf | full corpus + index/sidecar freshness | 2726 files | 0 | yes | - |
| 2026-08-14T06:06:59Z | generate-index | games/**/*.okf.md frontmatter | 81 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-08-14T06:06:59Z | validate-okf | full corpus + index/sidecar freshness | 2718 files | 0 | yes | - |
| 2026-08-14T23:07:26Z | validate-okf | full corpus + index/sidecar freshness | 2726 files | 0 | yes | - |
| 2026-08-15T06:08:42Z | validate-okf | full corpus + index/sidecar freshness | 2726 files | 0 | yes | - |
| 2026-08-15T06:08:42Z | generate-index | games/**/*.okf.md frontmatter | 81 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-08-16T06:11:51Z | generate-index | games/**/*.okf.md frontmatter | 81 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-08-16T06:11:52Z | validate-okf | full corpus + index/sidecar freshness | 2726 files | 0 | yes | - |
| 2026-08-16T06:12:09Z | generate-index | games/**/*.okf.md frontmatter | 81 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-08-16T06:12:12Z | validate-okf | full corpus + index/sidecar freshness | 2726 files | 0 | yes | - |
| 2026-08-16T09:05:20Z | generate-index | games/**/*.okf.md frontmatter | 82 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-08-16T09:05:20Z | validate-okf | full corpus + index/sidecar freshness | 2738 files | 0 | yes | - |
| 2026-08-16T09:05:48Z | generate-index | games/**/*.okf.md frontmatter | 82 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-08-16T09:05:49Z | validate-okf | full corpus + index/sidecar freshness | 2738 files | 0 | yes | - |
| 2026-08-19T10:08:55Z | validate-okf | full corpus + index/sidecar freshness | 2718 files | 0 | yes | - |
| 2026-08-19T22:03:23Z | generate-index | games/**/*.okf.md frontmatter | 82 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-08-19T22:03:23Z | validate-okf | full corpus + index/sidecar freshness | 2738 files | 0 | yes | - |
| 2026-08-19T22:05:54Z | generate-index | games/**/*.okf.md frontmatter | 82 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-08-19T22:05:55Z | validate-okf | full corpus + index/sidecar freshness | 2738 files | 0 | yes | - |
| 2026-08-19T05:46:08Z | validate-okf | full corpus + index/sidecar freshness | 2738 files | 0 | yes | - |
| 2026-08-19T05:59:42Z | generate-index | games/**/*.okf.md frontmatter | 82 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-08-19T05:59:42Z | validate-okf | full corpus + index/sidecar freshness | 2738 files | 0 | yes | - |
| 2026-08-19T06:04:02Z | validate-okf | full corpus + index/sidecar freshness | 2738 files | 0 | yes | - |
| 2026-08-19T06:04:02Z | generate-index | games/**/*.okf.md frontmatter | 82 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-08-19T06:04:02Z | validate-okf | full corpus + index/sidecar freshness | 2738 files | 0 | yes | - |
| 2026-08-23T06:16:19Z | generate-index | games/**/*.okf.md frontmatter | 82 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-08-23T06:16:20Z | validate-okf | full corpus + index/sidecar freshness | 2738 files | 0 | yes | - |
| 2026-08-25T06:06:41Z | generate-index | games/**/*.okf.md frontmatter | 82 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-08-25T06:06:41Z | validate-okf | full corpus + index/sidecar freshness | 2738 files | 0 | yes | - |
| 2026-08-25T06:06:55Z | validate-okf | full corpus + index/sidecar freshness | 2738 files | 0 | yes | - |
| 2026-08-25T06:08:05Z | generate-index | games/**/*.okf.md frontmatter | 82 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-08-25T06:08:05Z | validate-okf | full corpus + index/sidecar freshness | 2738 files | 0 | yes | - |
| 2026-08-26T06:05:46Z | generate-index | games/**/*.okf.md frontmatter | 82 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-08-26T06:05:46Z | validate-okf | full corpus + index/sidecar freshness | 2738 files | 0 | yes | - |
| 2026-08-26T06:06:20Z | validate-okf | full corpus + index/sidecar freshness | 2738 files | 0 | yes | - |
| 2026-08-26T09:04:22Z | generate-index | games/**/*.okf.md frontmatter | 84 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-08-26T09:04:23Z | validate-okf | full corpus + index/sidecar freshness | 2750 files | 0 | yes | - |
| 2026-08-26T09:04:52Z | validate-okf | full corpus + index/sidecar freshness | 2750 files | 0 | yes | - |
| 2026-08-28T06:05:01Z | generate-index | games/**/*.okf.md frontmatter | 84 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-08-28T06:05:02Z | validate-okf | full corpus + index/sidecar freshness | 2750 files | 0 | yes | - |
| 2026-08-28T09:04:30Z | generate-index | games/**/*.okf.md frontmatter | 86 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-08-28T09:04:30Z | validate-okf | full corpus + index/sidecar freshness | 2762 files | 0 | yes | - |
| 2026-08-28T09:05:00Z | generate-index | games/**/*.okf.md frontmatter | 86 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-08-28T09:05:00Z | validate-okf | full corpus + index/sidecar freshness | 2762 files | 0 | yes | - |
| 2026-08-28T12:16:39Z | validate-okf | full corpus + index/sidecar freshness | 2762 files | 0 | yes | - |
| 2026-08-29T06:15:15Z | generate-index | games/**/*.okf.md frontmatter | 86 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-08-30T06:04:07Z | generate-index | games/**/*.okf.md frontmatter | 86 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-08-30T06:04:11Z | validate-okf | full corpus + index/sidecar freshness | 2762 files | 0 | yes | - |
| 2026-08-31T06:07:07Z | generate-index | games/**/*.okf.md frontmatter | 86 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-08-31T06:07:44Z | generate-index | games/**/*.okf.md frontmatter | 86 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-08-31T06:07:45Z | validate-okf | full corpus + index/sidecar freshness | 2762 files | 0 | yes | - |
| 2026-08-31T06:08:20Z | generate-index | games/**/*.okf.md frontmatter | 86 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-08-31T06:08:21Z | validate-okf | full corpus + index/sidecar freshness | 2762 files | 0 | yes | - |
| 2026-08-31T14:28:26Z | validate-okf | full corpus + index/sidecar freshness | 2762 files | 0 | yes | - |
| 2026-08-31T14:52:28Z | validate-okf | full corpus + index/sidecar freshness | 2762 files | 0 | yes | - |
| 2026-08-31T18:31:41Z | validate-okf | full corpus + index/sidecar freshness | 2762 files | 0 | yes | - |
| 2026-08-31T18:41:06Z | generate-index | games/**/*.okf.md frontmatter | 86 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-08-31T18:41:06Z | validate-okf | full corpus + index/sidecar freshness | 2762 files | 0 | yes | - |
| 2026-08-31T18:43:56Z | generate-index | games/**/*.okf.md frontmatter | 86 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-08-31T18:43:57Z | validate-okf | full corpus + index/sidecar freshness | 2762 files | 0 | yes | - |
| 2026-08-31T19:01:47Z | generate-index | games/**/*.okf.md frontmatter | 86 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-08-31T19:01:47Z | validate-okf | full corpus + index/sidecar freshness | 2762 files | 0 | yes | - |
| 2026-08-31T18:33:34Z | validate-okf | full corpus + index/sidecar freshness | 2762 files | 0 | yes | - |
| 2026-08-31T18:59:38Z | validate-okf | full corpus + index/sidecar freshness | 2762 files | 0 | yes | - |
| 2026-08-31T19:30:37Z | validate-okf | full corpus + index/sidecar freshness | 2762 files | 0 | yes | - |
| 2026-08-31T19:40:42Z | validate-okf | full corpus + index/sidecar freshness | 2762 files | 0 | yes | - |
| 2026-08-31T20:10:39Z | validate-okf | full corpus + index/sidecar freshness | 2762 files | 0 | yes | - |
| 2026-08-31T20:24:40Z | validate-okf | full corpus + index/sidecar freshness | 2762 files | 0 | yes | - |
| 2026-09-01T02:40:20Z | generate-index | games/**/*.okf.md frontmatter | 86 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-09-01T02:40:21Z | validate-okf | full corpus + index/sidecar freshness | 2762 files | 0 | yes | - |
| 2026-09-01T02:55:34Z | validate-okf | full corpus + index/sidecar freshness | 2762 files | 0 | yes | - |
| 2026-09-01T06:03:23Z | generate-index | games/**/*.okf.md frontmatter | 86 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-09-01T06:03:57Z | validate-okf | full corpus + index/sidecar freshness | 2762 files | 0 | yes | - |
| 2026-09-01T09:06:16Z | generate-index | games/**/*.okf.md frontmatter | 87 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-09-01T09:06:17Z | validate-okf | full corpus + index/sidecar freshness | 2774 files | 0 | yes | - |
| 2026-09-01T09:12:24Z | validate-okf | full corpus + index/sidecar freshness | 2774 files | 0 | yes | - |
| 2026-09-02T06:16:36Z | generate-index | games/**/*.okf.md frontmatter | 87 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-09-02T06:16:36Z | validate-okf | full corpus + index/sidecar freshness | 2774 files | 0 | yes | - |
| 2026-09-02T21:51:27Z | generate-index | games/**/*.okf.md frontmatter | 87 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-09-02T21:51:28Z | validate-okf | full corpus + index/sidecar freshness | 2774 files | 0 | yes | - |
| 2026-09-02T21:52:57Z | generate-index | games/**/*.okf.md frontmatter | 87 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-09-02T21:52:58Z | validate-okf | full corpus + index/sidecar freshness | 2774 files | 0 | yes | - |
| 2026-09-02T22:01:50Z | generate-index | games/**/*.okf.md frontmatter | 88 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-09-02T22:01:51Z | validate-okf | full corpus + index/sidecar freshness | 2786 files | 0 | yes | - |
| 2026-09-02T22:02:27Z | generate-index | games/**/*.okf.md frontmatter | 88 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-09-02T22:02:28Z | validate-okf | full corpus + index/sidecar freshness | 2786 files | 0 | yes | - |
| 2026-09-03T00:15:10Z | generate-index | games/**/*.okf.md frontmatter | 88 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-09-03T00:15:11Z | validate-okf | full corpus + index/sidecar freshness | 2786 files | 0 | yes | - |
| 2026-09-03T03:06:06Z | generate-index | games/**/*.okf.md frontmatter | 89 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-09-03T03:06:07Z | validate-okf | full corpus + index/sidecar freshness | 2798 files | 0 | yes | - |
| 2026-09-03T03:06:07Z | validate-okf | full corpus + index/sidecar freshness | 2798 files | 0 | yes | - |
| 2026-09-03T06:13:17Z | generate-index | games/**/*.okf.md frontmatter | 89 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-09-03T06:13:17Z | validate-okf | full corpus + index/sidecar freshness | 2798 files | 0 | yes | - |
| 2026-09-03T06:14:50Z | generate-index | games/**/*.okf.md frontmatter | 89 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-09-03T06:14:50Z | validate-okf | full corpus + index/sidecar freshness | 2798 files | 0 | yes | - |
| 2026-09-04T00:04:19Z | validate-okf | full corpus + index/sidecar freshness | 2798 files | 0 | yes | - |
| 2026-09-04T06:04:16Z | generate-index | games/**/*.okf.md frontmatter | 89 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-09-04T06:04:17Z | validate-okf | full corpus + index/sidecar freshness | 2798 files | 0 | yes | - |
| 2026-09-04T12:47:40Z | validate-okf | full corpus + index/sidecar freshness | 2798 files | 0 | yes | - |
| 2026-09-04T12:30:16Z | validate-okf | full corpus + index/sidecar freshness | 2798 files | 0 | yes | - |
| 2026-09-04T12:42:02Z | generate-index | games/**/*.okf.md frontmatter | 89 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-09-04T12:42:02Z | validate-okf | full corpus + index/sidecar freshness | 2798 files | 0 | yes | - |
| 2026-09-04T14:14:42Z | validate-okf | full corpus + index/sidecar freshness | 2798 files | 0 | yes | - |
| 2026-09-05T00:03:59Z | generate-index | games/**/*.okf.md frontmatter | 89 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-09-05T00:04:00Z | validate-okf | full corpus + index/sidecar freshness | 2798 files | 0 | yes | - |
| 2026-09-05T03:22:13Z | generate-index | games/**/*.okf.md frontmatter | 89 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-09-05T03:22:20Z | validate-okf | full corpus + index/sidecar freshness | 2798 files | 0 | yes | - |
| 2026-09-05T03:23:30Z | generate-index | games/**/*.okf.md frontmatter | 89 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-09-05T03:23:30Z | validate-okf | full corpus + index/sidecar freshness | 2798 files | 0 | yes | - |
| 2026-09-05T06:01:56Z | generate-index | games/**/*.okf.md frontmatter | 89 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-09-05T06:01:56Z | validate-okf | full corpus + index/sidecar freshness | 2798 files | 0 | yes | - |
| 2026-09-06T00:02:19Z | generate-index | games/**/*.okf.md frontmatter | 89 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-09-06T00:02:19Z | validate-okf | full corpus + index/sidecar freshness | 2798 files | 0 | yes | - |
| 2026-09-06T00:03:04Z | generate-index | games/**/*.okf.md frontmatter | 89 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-09-06T00:03:04Z | validate-okf | full corpus + index/sidecar freshness | 2798 files | 0 | yes | - |
| 2026-09-06T06:01:50Z | generate-index | games/**/*.okf.md frontmatter | 89 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-09-06T06:01:51Z | validate-okf | full corpus + index/sidecar freshness | 2798 files | 0 | yes | - |
| 2026-09-06T06:03:24Z | generate-index | games/**/*.okf.md frontmatter | 89 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-09-06T06:03:25Z | validate-okf | full corpus + index/sidecar freshness | 2798 files | 0 | yes | - |
| 2026-09-28T06:04:18Z | generate-index | games/**/*.okf.md frontmatter | 89 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-09-28T06:04:19Z | validate-okf | full corpus + index/sidecar freshness | 2798 files | 0 | yes | - |
| 2026-09-29T00:03:32Z | generate-index | games/**/*.okf.md frontmatter | 89 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-09-29T00:03:35Z | validate-okf | full corpus + index/sidecar freshness | 2798 files | 0 | yes | - |
| 2026-09-30T00:05:01Z | validate-okf | full corpus + index/sidecar freshness | 2798 files | 0 | yes | - |
| 2026-09-30T06:03:59Z | generate-index | games/**/*.okf.md frontmatter | 89 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-09-30T06:04:35Z | validate-okf | full corpus + index/sidecar freshness | 2798 files | 0 | yes | - |
| 2026-10-13T10:30:12Z | validate-okf | full corpus + index/sidecar freshness | 2798 files | 0 | yes | - |
| 2026-10-14T00:08:28Z | generate-index | games/**/*.okf.md frontmatter | 89 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-10-14T00:08:30Z | validate-okf | full corpus + index/sidecar freshness | 2798 files | 0 | yes | - |
| 2026-10-14T03:03:13Z | generate-index | games/**/*.okf.md frontmatter | 91 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-10-14T03:03:13Z | validate-okf | full corpus + index/sidecar freshness | 2810 files | 0 | yes | - |
| 2026-10-14T03:03:37Z | validate-okf | full corpus + index/sidecar freshness | 2810 files | 0 | yes | - |
| 2026-10-14T06:08:37Z | generate-index | games/**/*.okf.md frontmatter | 91 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-10-14T06:08:58Z | validate-okf | full corpus + index/sidecar freshness | 2810 files | 0 | yes | - |
| 2026-10-15T00:03:33Z | validate-okf | full corpus + index/sidecar freshness | 2810 files | 0 | yes | - |
| 2026-10-15T00:04:47Z | validate-okf | full corpus + index/sidecar freshness | 2810 files | 0 | yes | - |
| 2026-10-15T03:02:54Z | generate-index | games/**/*.okf.md frontmatter | 92 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-10-15T03:02:55Z | validate-okf | full corpus + index/sidecar freshness | 2822 files | 0 | yes | - |
| 2026-10-15T03:03:19Z | validate-okf | full corpus + index/sidecar freshness | 2822 files | 0 | yes | - |
| 2026-10-15T06:06:53Z | generate-index | games/**/*.okf.md frontmatter | 92 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-10-15T06:06:54Z | validate-okf | full corpus + index/sidecar freshness | 2822 files | 0 | yes | - |
| 2026-10-15T06:07:39Z | validate-okf | full corpus + index/sidecar freshness | 2822 files | 0 | yes | - |
| 2026-10-15T09:04:46Z | generate-index | games/**/*.okf.md frontmatter | 93 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-10-15T09:04:46Z | validate-okf | full corpus + index/sidecar freshness | 2834 files | 0 | yes | - |
| 2026-10-15T09:05:15Z | validate-okf | full corpus + index/sidecar freshness | 2834 files | 0 | yes | - |
| 2026-10-16T00:06:28Z | validate-okf | full corpus + index/sidecar freshness | 2834 files | 0 | yes | - |
| 2026-10-16T03:03:06Z | generate-index | games/**/*.okf.md frontmatter | 96 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-10-16T03:03:06Z | validate-okf | full corpus + index/sidecar freshness | 2846 files | 0 | yes | - |
| 2026-10-16T03:03:07Z | generate-index | games/**/*.okf.md frontmatter | 96 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-10-16T03:03:08Z | validate-okf | full corpus + index/sidecar freshness | 2846 files | 0 | yes | - |
| 2026-10-16T03:03:42Z | validate-okf | full corpus + index/sidecar freshness | 2846 files | 0 | yes | - |
| 2026-10-17T00:10:37Z | generate-index | games/**/*.okf.md frontmatter | 96 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-10-17T00:10:50Z | validate-okf | full corpus + index/sidecar freshness | 2846 files | 0 | yes | - |
| 2026-10-17T06:02:58Z | validate-okf | full corpus + index/sidecar freshness | 2846 files | 0 | yes | - |
| 2026-10-17T09:02:32Z | generate-index | games/**/*.okf.md frontmatter | 97 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-10-17T09:02:33Z | validate-okf | full corpus + index/sidecar freshness | 2858 files | 0 | yes | - |
| 2026-10-17T09:03:00Z | validate-okf | full corpus + index/sidecar freshness | 2858 files | 0 | yes | - |
| 2026-10-18T00:07:46Z | generate-index | games/**/*.okf.md frontmatter | 97 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-10-18T00:07:47Z | validate-okf | full corpus + index/sidecar freshness | 2858 files | 0 | yes | - |
| 2026-10-18T06:09:44Z | generate-index | games/**/*.okf.md frontmatter | 97 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-10-18T06:09:45Z | validate-okf | full corpus + index/sidecar freshness | 2858 files | 0 | yes | - |
| 2026-10-18T06:10:24Z | generate-index | games/**/*.okf.md frontmatter | 97 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-10-18T06:10:24Z | validate-okf | full corpus + index/sidecar freshness | 2858 files | 0 | yes | - |
| 2026-10-18T09:02:51Z | generate-index | games/**/*.okf.md frontmatter | 98 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-10-18T09:02:52Z | validate-okf | full corpus + index/sidecar freshness | 2870 files | 0 | yes | - |
| 2026-10-18T09:03:19Z | validate-okf | full corpus + index/sidecar freshness | 2870 files | 0 | yes | - |
| 2026-10-19T00:09:48Z | generate-index | games/**/*.okf.md frontmatter | 98 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-10-19T00:09:57Z | validate-okf | full corpus + index/sidecar freshness | 2870 files | 0 | yes | - |
| 2026-10-19T03:03:38Z | generate-index | games/**/*.okf.md frontmatter | 99 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-10-19T03:03:38Z | validate-okf | full corpus + index/sidecar freshness | 2882 files | 0 | yes | - |
| 2026-10-19T03:04:10Z | validate-okf | full corpus + index/sidecar freshness | 2882 files | 0 | yes | - |
| 2026-10-19T06:09:29Z | generate-index | games/**/*.okf.md frontmatter | 99 table row | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-10-19T06:09:30Z | validate-okf | full corpus + index/sidecar freshness | 2882 files | 0 | yes | - |
| 2026-10-19T06:09:52Z | validate-okf | full corpus + index/sidecar freshness | 2882 files | 0 | yes | - |
| 2026-10-19T09:05:59Z | generate-index | games/**/*.okf.md frontmatter | 100 table ro | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-10-19T09:06:00Z | validate-okf | full corpus + index/sidecar freshness | 2894 files | 0 | yes | - |
| 2026-10-19T09:06:23Z | generate-index | games/**/*.okf.md frontmatter | 100 table ro | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-10-19T09:06:23Z | validate-okf | full corpus + index/sidecar freshness | 2894 files | 0 | yes | - |
| 2026-10-20T00:06:55Z | generate-index | games/**/*.okf.md frontmatter | 100 table ro | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-10-20T00:06:57Z | validate-okf | full corpus + index/sidecar freshness | 2894 files | 0 | yes | - |
| 2026-10-20T00:07:04Z | validate-okf | full corpus + index/sidecar freshness | 2894 files | 0 | yes | - |
| 2026-10-20T03:03:37Z | generate-index | games/**/*.okf.md frontmatter | 101 table ro | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-10-20T03:03:38Z | validate-okf | full corpus + index/sidecar freshness | 2906 files | 0 | yes | - |
| 2026-10-20T03:04:05Z | validate-okf | full corpus + index/sidecar freshness | 2906 files | 0 | yes | - |
| 2026-10-21T00:11:48Z | generate-index | games/**/*.okf.md frontmatter | 101 table ro | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-10-21T00:11:48Z | validate-okf | full corpus + index/sidecar freshness | 2906 files | 0 | yes | - |
| 2026-10-21T00:15:04Z | validate-okf | full corpus + index/sidecar freshness | 2906 files | 0 | yes | - |
| 2026-10-21T06:02:08Z | generate-index | games/**/*.okf.md frontmatter | 101 table ro | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-10-21T06:02:09Z | validate-okf | full corpus + index/sidecar freshness | 2906 files | 0 | yes | - |
| 2026-10-21T09:03:43Z | generate-index | games/**/*.okf.md frontmatter | 102 table ro | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-10-21T09:03:43Z | validate-okf | full corpus + index/sidecar freshness | 2918 files | 0 | yes | - |
| 2026-10-21T09:04:11Z | validate-okf | full corpus + index/sidecar freshness | 2918 files | 0 | yes | - |
| 2026-12-12T06:15:55Z | generate-index | games/**/*.okf.md frontmatter | 102 table ro | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-12-12T06:15:56Z | validate-okf | full corpus + index/sidecar freshness | 2918 files | 0 | yes | - |
| 2026-12-12T09:04:27Z | generate-index | games/**/*.okf.md frontmatter | 103 table ro | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-12-12T09:04:28Z | validate-okf | full corpus + index/sidecar freshness | 2930 files | 0 | yes | - |
| 2026-12-12T09:05:29Z | validate-okf | full corpus + index/sidecar freshness | 2930 files | 0 | yes | - |
| 2026-12-13T06:14:15Z | validate-okf | full corpus + index/sidecar freshness | 2930 files | 0 | yes | - |
| 2026-12-13T06:16:07Z | validate-okf | full corpus + index/sidecar freshness | 2930 files | 0 | yes | - |
| 2026-12-13T06:16:35Z | generate-index | games/**/*.okf.md frontmatter | 103 table ro | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-12-13T06:18:12Z | generate-index | games/**/*.okf.md frontmatter | 103 table ro | 0 | yes | wrote KnowledgeBase/BoardGames/INDEX.okf.md |
| 2026-12-13T06:18:12Z | validate-okf | full corpus + index/sidecar freshness | 2930 files | 0 | yes | - |
