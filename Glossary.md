# Glossary

**Aggregation pipeline** — an ordered list of stages, each taking documents in and emitting
documents out.

**Atlas** — MongoDB's managed cloud service. Always a replica set. Hosts Atlas Search and
Vector Search.

**BSON** — the binary format documents are stored in. JSON plus `Date`, `ObjectId`,
`Decimal128`, `Int32`, binary and others.

**Bucket pattern** — collapsing many small documents into one per time window.

**Capped collection** — fixed-size, insertion-ordered, oldest entries overwritten. The oplog
and `system.profile` are capped.

**Change stream** — a subscription to writes on a collection, database or deployment, built
on the oplog. Requires a replica set.

**Chunk** — a contiguous range of shard-key values. The unit sharding balances between shards.

**COLLSCAN** — a plan stage meaning every document was read. Usually the problem.

**Collection** — a group of documents. The rough analogue of a table.

**Compound index** — an index over two or more fields. Key order matters; see ESR.

**Computed pattern** — storing an aggregate alongside its source so it can be read, indexed
and sorted without recomputation.

**Covered query** — one answered entirely from an index, with `totalDocsExamined: 0`.

**Cursor** — a pointer to a result set. `find()` returns one; it does no work until consumed.

**Decimal128** — the 128-bit decimal type. The only correct choice for money.

**Document** — one record. The unit of atomicity: reads and writes are atomic at document
level. Maximum 16 MB.

**Election** — the process by which remaining replica set members choose a new primary.

**ESR** — Equality, Sort, Range: the correct ordering of compound index keys.

**Extended reference** — deliberately duplicating one or two fields from a referenced document
to avoid a join.

**`$facet`** — a stage running several independent pipelines over the same input in one round
trip.

**Index** — an ordered structure that lets the server seek instead of scan. Paid for on every
write.

**IXSCAN** — a plan stage meaning an index was used.

**`$lookup`** — a left outer join between collections. Always returns an array.

**Monotonic key** — one whose values always increase (`_id`, `createdAt`). A poor shard key:
every new write lands on one shard.

**Multikey index** — what an index on an array field automatically becomes.

**ObjectId** — the default `_id`: 12 bytes, embedding a creation timestamp.

**Oplog** — a capped collection of every write on the primary. Secondaries tail it; change
streams read it.

**Outlier pattern** — a flag plus overflow documents so one enormous record does not dictate
the shape of all the ordinary ones.

**Partial index** — one covering only documents matching a filter expression.

**Primary** — the replica set member accepting writes. Exactly one at a time.

**Projection** — the specification of which fields to return. `1` includes, `0` excludes;
do not mix, except for `_id`.

**Read concern** — how much consistency a read requires: `local`, `majority`, `snapshot`.

**Read preference** — which member serves a read: `primary`, `secondaryPreferred`, `nearest`.

**Replica set** — a group of `mongod` processes holding the same data, with automatic
failover. Required for transactions and change streams.

**Resume token** — the cursor position in a change stream. Persist it or a restart loses or
repeats events.

**Schema versioning pattern** — stamping documents with a version and migrating them on read.

**Secondary** — a member replicating from the primary. Can serve reads if you accept staleness.

**Shard key** — the field(s) determining how documents distribute across shards. Effectively
permanent.

**Sharding** — splitting one collection across many machines. The last resort, not the first.

**TTL index** — an index that deletes documents a set time after a date field.

**Transaction** — an atomic multi-document, multi-collection operation. Needs a replica set;
default limit 60 seconds.

**Upsert** — an update that inserts when nothing matches the filter.

**Write concern** — how many nodes must acknowledge a write: `w: 0`, `w: 1`, `w: "majority"`,
optionally `j: true` for a journal flush.
