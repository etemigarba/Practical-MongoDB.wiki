# Part 2 — Intermediate

Model for your queries, then make them fast.

| Script | Slide | What it demonstrates |
|---|---|---|
| `01-embed-vs-reference.js` | 15 | Both shapes, timed; why an order embeds *and* references |
| `02-one-to-n-patterns.js` | 16 | One-to-few, one-to-many, one-to-squillions; extended reference |
| `03-indexes.js` | 17 | **Measures** the speedup the slide asserts |
| `04-esr-rule.js` | 18 | Builds wrong and right key orders and compares plans |
| `05-aggregation-basics.js` | 19 | `$match` `$group` `$sort` `$project`; why `$match` goes first |
| `06-aggregation-stages.js` | 20 | `$unwind` `$facet` `$set`, plus `$merge`/`$out` |
| `07-lookup-joins.js` | 21 | `$lookup`, timed with and without a foreign-field index |
| `08-schema-validation.js` | 22 | Validator, and what a rejection actually looks like |
| `09-transactions.js` | 23 | Commit, abort, `withTransaction` |
| `10-pagination-benchmark.js` | 12 | `skip()` vs range pagination, measured |

## Modelling

The rule: **embed what you read together, reference what you reuse.**

| Cardinality | Approach | Example |
|---|---|---|
| One-to-few (< ~100) | Embed the array | Addresses on a user |
| One-to-many (< ~10k) | Child holds the parent id | Parts of a product |
| One-to-squillions | Child holds the id; query children directly | Log lines per host |

Hard limits that decide it for you: a document cannot exceed **16 MB**, and an unbounded
array will eventually reach it.

`01-embed-vs-reference.js` makes a point the slides skip. The seeded order stores
`items[].price` *and* `products.price` holds a current price. These are not redundant — one
is the price at time of sale, the other is today's price. They are different facts.
Duplication is a design tool, provided you can say when each copy changes.

## Indexes

The slide claims a typical 100× speedup. `03-indexes.js` refuses to repeat that; it drops
the index, times the query, creates it, times it again, and prints your machine's number.
At 25,000 documents you will usually see less than 100×. The ratio grows with collection
size — which is the honest version of the claim.

**ESR** — order compound index keys as **E**quality, **S**ort, **R**ange.

`04-esr-rule.js` tests it rather than asserting it, building three key orders for one query.
The failure mode is specific: a range key placed before the sort key means the index can no
longer serve the sort, so the server sorts in memory. That is capped at 32 MB, past which
the query **fails outright**. Wrong key order shows up as an outage, not as slowness.

The trade-off: every index is paid for on every insert, update and delete, and costs RAM.
Create indexes from observed slow queries, never from guesses. `$indexStats` tells you which
ones nobody uses.

## Aggregation

Documents in, documents out, one stage at a time.

`$match` first, always — only a leading `$match` can use an index.
`05-aggregation-basics.js` runs the same logic with the stages swapped so you can see what
the ordering costs.

Stages worth memorising: `$match`, `$group`, `$project`/`$set`, `$unwind`, `$lookup`,
`$sort`/`$limit`, `$facet`. Add `$merge` for incremental materialised reports — the slides
omit it and every reporting job eventually needs it.

Money survives the pipeline: `$sum` over `Decimal128` returns `Decimal128`.

## Validation and transactions

Validation is opt-in structure on an otherwise flexible collection. Start with
`validationAction: "warn"` on anything live; existing documents are never re-checked.

Before reaching for a transaction, ask whether you need one — a single-document write is
already atomic, and good modelling removes most of the cases. When you do need one, it
requires a replica set, holds locks, and defaults to a 60-second limit. Use
`withTransaction`: it retries transient errors for you.

## Checkpoint

[`exercises/02-sales-report.md`](../exercises/02-sales-report.md) — about 30 minutes.
