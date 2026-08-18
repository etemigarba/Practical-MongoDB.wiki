# Part 3 — Advanced

Availability, scale, and keeping it healthy.

| Script | Slide | What it demonstrates |
|---|---|---|
| `01-replica-set-status.js` | 27 | `hello`, member states, replication lag, the oplog |
| `02-write-read-concerns.js` | 28 | Each concern timed; how `w: 0` hides errors |
| `03-shard-key-analyser.js` | 29 | Scores candidate shard keys against real data |
| `04-explain-and-profiler.js` | 30 | Profiler, `explain()`, covered queries, `$indexStats` |
| `05-change-streams.js` | 31 | Filtered watch, resume tokens, resuming |
| `06-text-search.js` | 32 | `$search`, falling back to a text index |
| `07-vector-search.js` | 32 | `$vectorSearch`, falling back to brute-force cosine |
| `08-pattern-bucket.js` | 33 | Bucket pattern, storage and query cost measured |
| `09-pattern-computed.js` | 33 | Computed pattern, incremental maintenance |
| `10-pattern-outlier-and-versioning.js` | 33 | Outlier overflow docs; lazy schema migration |
| `11-production-audit.js` | 34 | The checklist, as a script you can run |

## Replica sets

Three members minimum — an odd number is needed to win an election. Secondaries tail the
**oplog**, a capped collection of every write, and replay it. Failover typically completes
in under twelve seconds and the driver reconnects on its own, which is why it runs `hello`
continuously.

Replicas are not backups. A `deleteMany` replicates in milliseconds.

## Concerns

| Setting | Question it answers |
|---|---|
| `writeConcern` | How many nodes must acknowledge before the driver returns? |
| `readConcern` | May I see data that a rollback could later erase? |
| `readPreference` | Which node answers this read? |

`w: "majority"` has been the default since 5.0 and is right for most applications.
`02-write-read-concerns.js` shows why `w: 0` is dangerous: a duplicate-key insert raises
nothing in application code while failing on the server.

Reading from secondaries buys capacity and costs consistency. Never use it for
read-your-own-write flows.

**`maxTimeMS`** appears in no slide and belongs on every production query. An unbounded query
is an outage waiting for enough data.

## Sharding

You cannot shard a single-node dev database, and guessing at shard keys is how people end up
resharding under load. `03-shard-key-analyser.js` scores candidates on the three properties
that matter:

- **Cardinality** — how many distinct values exist
- **Distribution** — what fraction sits in the largest bucket
- **Monotonicity** — does every new write land at one end

Monotonic keys (`_id`, `createdAt`) send all new writes to a single shard. Hashed keys fix
that and destroy range queries in exchange. There is no free option, only a chosen one.

Before sharding: a bigger machine, better indexes, and archiving are all cheaper.

## Tuning

```
db.setProfilingLevel(1, { slowms: 100 })    # catch
.explain("executionStats")                  # diagnose
createIndex(...)                            # fix
```

Read three numbers: `stage` (want `IXSCAN`), `totalDocsExamined`, `nReturned`. Healthy means
the last two are close. `totalDocsExamined: 0` means a **covered query** — the index answered
it without touching a document.

Anti-patterns, all reproduced in `04-explain-and-profiler.js`: unanchored `$regex`, deep
`skip()`, unbounded arrays, and indexes nobody uses.

Never leave profiling level 2 on in production.

## Change streams

Built on the oplog, so they need a replica set. Filter in the pipeline and the server never
ships events you do not want.

The **resume token** is the whole difference between a demo and a production consumer.
Persist it alongside the work it triggered — ideally in the same transaction. Stored
separately, a crash either loses events or replays them.

Uses: cache invalidation, search index sync, notifications, ETL, audit trails. No polling,
no triggers table, no dual writes.

## Search

Both features are Atlas-managed. The scripts detect their absence and fall back:

- `$search` → a self-hosted `text` index. No fuzziness, no synonyms, no highlighting, one
  text index per collection.
- `$vectorSearch` → brute-force cosine similarity in an aggregation pipeline. Correct, and
  O(n) on every query. That gap — exact scan versus approximate-nearest-neighbour index — is
  precisely what the managed service sells.

## Schema patterns

The slide lists four with no code. All four are implemented.

**Bucket** — one document per sensor per hour instead of per reading. Fewer documents,
dramatically smaller indexes. Consider native time series collections (5.0+) first.

**Computed** — store the aggregate beside the source. The real win is not read speed, it is
that you can *index and sort by it*, which is impossible for a value you compute on the fly.
Guard against drift with a transaction, a change stream, or a reconciliation job.

**Outlier** — most users have ten followers, one has ten million. A `hasOverflow` flag plus
spillover documents means only the rare giant pays the extra round trips.

**Schema versioning** — stamp `schemaVersion` on every document and migrate on read. No
downtime, no maintenance window. When `distinct("schemaVersion")` returns a single value, the
old branches can go.

## Production

`11-production-audit.js` is read-only and safe to point at a real cluster. It checks
authentication, role scope, TLS, network exposure, redundancy, index hygiene and connection
saturation.

Most MongoDB breaches are unauthenticated instances reachable from the internet. An untested
backup is a hypothesis, not a backup.

## Capstone

[`exercises/03-capstone.md`](../exercises/03-capstone.md).
