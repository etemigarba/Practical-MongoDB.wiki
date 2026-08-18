# Part 1 — Absolute Beginners

Get data in, get data out. Nothing else yet.

Run in order: `npm run part1`, or one script at a time.

| Script | Slide | What it demonstrates |
|---|---|---|
| `01-connect-and-explore.js` | 6 | Connection, deployment type, listing databases and collections |
| `02-documents-and-bson.js` | 7 | BSON types, ObjectId timestamps, the Decimal128 trap |
| `03-create.js` | 8 | `insertOne`/`insertMany`, result shapes, ordered vs unordered |
| `04-read-find-project.js` | 9 | Filters, projection, dot notation, cursors |
| `05-query-operators.js` | 10 | Every operator group, executed |
| `06-update.js` | 11 | `$set` `$inc` `$unset` `$push` `$pull`, upsert, `replaceOne` |
| `07-delete.js` | 12 | `deleteOne`/`deleteMany`/`drop`, safe deletion habits |
| `08-sort-paginate-count.js` | 12 | Sorting, paging, counting, `distinct` |

## The mental model

A **document** is the unit of work. Reads and writes are atomic at document level — this
single fact explains most of MongoDB's design, and most of the modelling advice in Part 2.

| Relational | MongoDB |
|---|---|
| Database | Database |
| Table | Collection |
| Row | Document |
| Column | Field |
| Primary key | `_id` (auto `ObjectId`) |
| JOIN | `$lookup`, or embedding |
| GROUP BY | `$group` |

The trap for SQL migrants is porting a normalised schema one-to-one. In SQL you model to
avoid duplication. In MongoDB you model around the queries your application actually runs,
and duplication is sometimes the correct answer.

## Three things the slides state that are worth dwelling on

**`_id` is generated client-side.** The driver creates the `ObjectId` before the write leaves
your process, which is why `insertOne` can tell you the id without a round trip. `ObjectId`
embeds a timestamp, so sorting by `_id` approximates sorting by insertion time.

**Money is `Decimal128`, never `Double`.** `02-documents-and-bson.js` shows the part the slide
omits: the driver hands you a `Decimal128` *object*, so `price + 1` performs string
concatenation, silently. Convert explicitly.

**Types are never coerced in a query.** `{ value: { $gt: 40 } }` does not match the string
`"42"`. This surprises people arriving from loosely typed query languages.

## Habits worth forming now

- Run every `deleteMany` filter through `countDocuments()` first.
- Prefer `$addToSet` over `$push` when the operation must be safely re-runnable.
- Never pass a plain object to `updateOne` without an operator — that is a full replacement.
- `find()` returns a cursor. `.toArray()` pulls everything into memory; fine for 24 books,
  not for 25,000 orders.

## Checkpoint

[`exercises/01-bookstore.md`](../exercises/01-bookstore.md) — about 20 minutes.
