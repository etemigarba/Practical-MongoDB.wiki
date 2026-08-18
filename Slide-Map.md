# Slide-to-source map

Every runnable file traced to the slide it implements. Slides with no code are marked.

## Part 1 — Absolute Beginners (slides 3–13)

| Slide | Topic | File |
|---|---|---|
| 3 | Part divider | — |
| 4 | What MongoDB is | `docs/01-part1-beginner.md` |
| 5 | SQL → MongoDB map | `docs/01-part1-beginner.md` |
| 6 | Setup and connect | `src/part1-beginner/01-connect-and-explore.js`, `docker-compose.yml` |
| 7 | Documents and BSON | `src/part1-beginner/02-documents-and-bson.js` |
| 8 | Create | `src/part1-beginner/03-create.js`, `src/python/01_crud.py` |
| 9 | Read | `src/part1-beginner/04-read-find-project.js` |
| 10 | Query operators | `src/part1-beginner/05-query-operators.js` |
| 11 | Update | `src/part1-beginner/06-update.js` |
| 12 | Delete, sort, paginate | `src/part1-beginner/07-delete.js`, `08-sort-paginate-count.js` |
| 13 | Practice 1 | `exercises/01-bookstore.md` |

## Part 2 — Intermediate (slides 14–25)

| Slide | Topic | File |
|---|---|---|
| 14 | Part divider | — |
| 15 | Embed vs reference | `src/part2-intermediate/01-embed-vs-reference.js` |
| 16 | One-to-N rules | `src/part2-intermediate/02-one-to-n-patterns.js` |
| 17 | Indexes | `src/part2-intermediate/03-indexes.js`, `src/python/03_indexes_explain.py` |
| 18 | Index types and ESR | `src/part2-intermediate/04-esr-rule.js` |
| 19 | Pipeline basics | `src/part2-intermediate/05-aggregation-basics.js`, `src/python/02_aggregation.py` |
| 20 | Working stages | `src/part2-intermediate/06-aggregation-stages.js` |
| 21 | `$lookup` | `src/part2-intermediate/07-lookup-joins.js` |
| 22 | Schema validation | `src/part2-intermediate/08-schema-validation.js` |
| 23 | Transactions | `src/part2-intermediate/09-transactions.js`, `src/python/04_transactions.py` |
| 24 | Drivers | `src/lib/db.js`, `src/python/_db.py` |
| 25 | Practice 2 | `exercises/02-sales-report.md` |

## Part 3 — Advanced (slides 26–35)

| Slide | Topic | File |
|---|---|---|
| 26 | Part divider | — |
| 27 | Replica sets | `src/part3-advanced/01-replica-set-status.js` |
| 28 | Concerns and preferences | `src/part3-advanced/02-write-read-concerns.js` |
| 29 | Sharding | `src/part3-advanced/03-shard-key-analyser.js` |
| 30 | Tuning | `src/part3-advanced/04-explain-and-profiler.js` |
| 31 | Change streams | `src/part3-advanced/05-change-streams.js`, `src/python/05_change_streams.py` |
| 32 | Search | `src/part3-advanced/06-text-search.js`, `07-vector-search.js` |
| 33 | Schema patterns | `08-pattern-bucket.js`, `09-pattern-computed.js`, `10-pattern-outlier-and-versioning.js` |
| 34 | Production checklist | `src/part3-advanced/11-production-audit.js` |
| 35 | Capstone | `exercises/03-capstone.md` |

## Deliberate divergences from the slides

| # | Slide | Divergence | Reason |
|---|---|---|---|
| 1 | 6 | Repo requires a replica set; slide offers a standalone | A standalone cannot run slides 23 or 31. Following the slide strands the learner mid-course. |
| 2 | 17 | The 100× figure is measured, not asserted | Teaching an unverified number inside a lesson about `explain()` is self-defeating. |
| 3 | 18 | ESR is tested against wrong key orders | The rule is more memorable as a result than as a bullet. |
| 4 | 21 | `$lookup` timed with and without the index | The slide gives the advice without the evidence. |
| 5 | 22 | Rejected writes are shown | The error shape is the useful part. |
| 6 | 33 | All four patterns implemented | The slide is bullets only — the largest code gap in the deck. |
| 7 | 32 | Self-hosted fallbacks added | The slide is Atlas-only with no alternative. |
| 8 | 12 | `skip()` vs range pagination benchmarked | The slide prescribes without showing. |

## Additions with no slide

| Topic | File | Why |
|---|---|---|
| `$merge` / `$out` | `06-aggregation-stages.js` | Materialised reports are a routine intermediate need |
| `maxTimeMS` | `02-write-read-concerns.js` | Every production query should carry a deadline |
| Duplicate-key handling | `03-create.js` | Beginners meet E11000 early |
| `$indexStats` | `04-explain-and-profiler.js` | Finding dead indexes closes the loop on slide 17's trade-off |
| Connection lifecycle | `src/lib/db.js` | Slide 24 omits `client.close()` |
