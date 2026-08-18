# Setup

Ten minutes, most of it waiting for Docker.

## 1. Requirements

| Tool | Version | Needed for |
|---|---|---|
| Node.js | 20+ | everything |
| Docker + Compose | any recent | the local database |
| Python | 3.10+ | `src/python/` only |

## 2. Install

```bash
npm install
cp .env.example .env
```

One runtime dependency: the `mongodb` driver.

## 3. Start the database

```bash
docker compose up -d
docker compose ps          # wait for "healthy"
```

This starts a **single-node replica set** called `rs0`, not a standalone `mongod`.

The slides offer a plain `mongod` as a local option. Do not follow that here — a standalone
cannot run transactions (Part 2) or change streams (Part 3), and you would hit the wall
halfway through the course. The compose healthcheck runs `rs.initiate()` on first boot and
is a no-op afterwards.

## 4. Seed

```bash
npm run seed
npm run verify
```

`verify` prints a checklist. Everything green means you are ready.

## 5. Run something

```bash
node src/part1-beginner/01-connect-and-explore.js
npm run part1                       # or the whole part
```

## Using Atlas instead

Create a free M0 cluster, add a database user, allow your IP, then put the SRV string in
`.env`:

```
MONGODB_URI=mongodb+srv://user:password@cluster0.xxxxx.mongodb.net/
```

Atlas is always a replica set, so everything works. Two scripts behave differently:

| Script | Local | Atlas |
|---|---|---|
| `06-text-search.js` | falls back to a `text` index | uses `$search` if you create a search index named `default` |
| `07-vector-search.js` | falls back to brute-force cosine similarity | uses `$vectorSearch` if you create `vec_idx` |

Neither errors. They detect and degrade.

## The seed data

| Collection | Documents | Purpose |
|---|---|---|
| `books` | 24 | Part 1 — small enough to read in full |
| `products` | 60 | catalogue for referencing |
| `customers` | 500 | `$lookup` target |
| `orders` | 25,000 | Part 2 index and aggregation work |
| `reviews` | 2,000 | computed pattern |

Generated from a fixed PRNG seed, so your `explain()` numbers match the docs. Orders span
January 2025 to June 2026 — a fixed window, so date queries return the same rows whenever
you run them.

**No secondary indexes are created by the seed.** Part 2 creates them, which is the only way
`03-indexes.js` can measure the difference they make.

## Resetting

```bash
npm run reset && npm run seed     # back to a known state
docker compose down -v            # nuclear: deletes the volume too
```

Scripts that mutate data restore it, or work in `tmp_`-prefixed scratch collections. If a
script fails halfway and leaves the database odd, re-seed.

## Troubleshooting

See [`troubleshooting.md`](troubleshooting.md). Paste `npm run verify` output into any issue.
