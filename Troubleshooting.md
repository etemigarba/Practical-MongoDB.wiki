# Troubleshooting

Start here: `npm run verify`. Paste its output into any issue you open.

## MongoServerSelectionError / ECONNREFUSED

The server is not reachable.

```bash
docker compose ps          # is it running and healthy?
docker compose logs mongo
docker compose up -d
```

If `ps` shows `starting` for more than a minute, the replica set never initiated:

```bash
docker compose down -v && docker compose up -d
```

## "Transaction numbers are only allowed on a replica set member or mongos"

You are on a standalone `mongod`. The slides suggest this is fine for local work; it is not
for Parts 2 and 3. Use `docker compose up -d`, or point `MONGODB_URI` at Atlas.

Check: `npm run verify` reports the deployment type.

## "The $changeStream stage is only supported on replica sets"

Same cause, same fix.

## MongoParseError on the connection string

`replicaSet` and `directConnection=true` are mutually exclusive. Use the string from
`.env.example` unmodified:

```
MONGODB_URI=mongodb://127.0.0.1:27017/?replicaSet=rs0
```

If you changed the compose file to bind a different host, the replica set config must use the
same host the driver connects to, or discovery loops.

## "Unrecognized pipeline stage name: '$search'"

Expected on a self-hosted server — Atlas Search is a managed service. The script falls back
automatically and says so.

On Atlas: you must create the search index in the UI first, named `default` for
`06-text-search.js` and `vec_idx` for `07-vector-search.js`.

## E11000 duplicate key error

Usually a re-run of a script that creates a unique index. Re-seed:

```bash
npm run reset && npm run seed
```

## The script prints its output and then hangs

Something opened a `MongoClient` without closing it. Use the `run()` helper in
`src/lib/db.js`, which closes in a `finally` block. This is the single most common bug when
adapting the slide snippets, which omit `client.close()`.

## Numbers do not match the docs

Expected, within reason. Timings depend on your hardware and cache state. Document counts
should match exactly — if they do not, re-seed. `explain()` stages (`IXSCAN` vs `COLLSCAN`)
should always match.

## Part 2 scripts report COLLSCAN when you expected an index

Scripts drop indexes deliberately to demonstrate the before state. Run them in order, or
re-seed and start the part again.

## "Sort exceeded memory limit of 33554432 bytes"

An in-memory sort that no index could serve — exactly the failure `04-esr-rule.js`
demonstrates. Fix the index key order (Equality, Sort, Range), or pass
`{ allowDiskUse: true }` to an aggregation.

## Python: ModuleNotFoundError: _db

Run from inside the directory, or add it to the path:

```bash
cd src/python && python 01_crud.py
```

## Permission denied on Docker

Add yourself to the `docker` group and log out and in again, or prefix with `sudo`.

## Port 27017 already in use

Another MongoDB is running. Stop it, or change the host port in `docker-compose.yml` to
`27018:27017` and update `MONGODB_URI`.
