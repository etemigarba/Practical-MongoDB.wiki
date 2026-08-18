# mongosh cheat sheet

Everything in one page. `mongosh "mongodb://127.0.0.1:27017/?replicaSet=rs0"`

## Navigating

```js
show dbs
use practical_mongodb
show collections
db.orders.countDocuments()
db.orders.findOne()
```

## Create

```js
db.books.insertOne({ title: "Dune", price: NumberDecimal("19.99") })
db.books.insertMany([{ ... }, { ... }], { ordered: false })
```

## Read

```js
db.books.find({ author: "Herbert" })
db.books.find({ stock: { $gt: 0 } }, { title: 1, price: 1, _id: 0 })
db.books.findOne({ _id: ObjectId("...") })
db.books.find({ "author.name": "Herbert" })     // nested
db.books.find({ tags: "scifi" })                // array contains
db.books.find({ tags: { $elemMatch: { ... } } })// same element, two conditions
```

| Group | Operators |
|---|---|
| Comparison | `$eq $ne $gt $gte $lt $lte` |
| Sets | `$in $nin` |
| Logic | `$and $or $not $nor` |
| Existence | `$exists $type` |
| Arrays | `$all $size $elemMatch` |
| Text | `$regex $text` |

## Update

```js
db.books.updateOne({ title: "Dune" }, { $set: { price: NumberDecimal("17.50") } })
db.books.updateOne({ title: "Dune" }, { $inc: { stock: -1 } })
db.books.updateOne({ title: "Dune" }, { $push: { tags: "sale" } })
db.books.updateOne({ title: "Dune" }, { $addToSet: { tags: "sale" } })   // idempotent
db.books.updateOne({ isbn: "978" }, { $set: { stock: 1 } }, { upsert: true })
db.books.updateMany({ stock: 0 }, { $set: { available: false } })
```

`replaceOne` overwrites the entire document. So does passing a plain object with no `$` operator.

## Delete

```js
db.books.deleteOne({ title: "Dune" })
db.books.deleteMany({ stock: 0 })
db.books.drop()
```

Run the filter through `countDocuments()` first. Every time.

## Cursor

```js
db.books.find().sort({ price: -1, title: 1 }).limit(10)
db.books.find().sort({ _id: 1 }).skip(40).limit(20)          // slow when deep
db.books.find({ _id: { $gt: lastId } }).sort({ _id: 1 }).limit(20)   // fast at any depth
db.books.distinct("author")
```

Execution order is always: filter → sort → skip → limit → projection.

## Indexes

```js
db.orders.createIndex({ status: 1, createdAt: 1 })
db.orders.createIndex({ isbn: 1 }, { unique: true })
db.orders.createIndex({ createdAt: 1 }, { expireAfterSeconds: 3600 })    // TTL
db.orders.getIndexes()
db.orders.dropIndex("status_1_createdAt_1")
db.orders.aggregate([{ $indexStats: {} }])                                // usage
```

**ESR** — order compound keys as Equality, Sort, Range.

## Explain and profile

```js
db.orders.find({ status: "new" }).explain("executionStats")
db.setProfilingLevel(1, { slowms: 100 })
db.system.profile.find().sort({ ts: -1 }).limit(5)
db.setProfilingLevel(0)
```

Read three numbers: `stage` (want `IXSCAN`), `totalDocsExamined`, `nReturned`.
Healthy means the last two are close.

## Aggregation

```js
db.orders.aggregate([
  { $match:   { status: "shipped" } },
  { $unwind:  "$items" },
  { $group:   { _id: "$region", revenue: { $sum: "$total" } } },
  { $sort:    { revenue: -1 } },
  { $limit:   5 },
  { $project: { _id: 0, region: "$_id", revenue: 1 } }
], { allowDiskUse: true })
```

`$match` first, always. Only a leading `$match` can use an index.

## Replica set and admin

```js
rs.status()
rs.conf()
db.hello()
db.serverStatus().connections
db.stats()
db.orders.stats()
```

## Shell tricks

```js
it                                  // next page of results
db.orders.find().pretty()
JSON.stringify(doc)
load("script.js")
exit
```
