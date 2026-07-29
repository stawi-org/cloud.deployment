# Deploy opportunities (Cloud Run + Neon single database)

Customer-facing **discovery** and **matching** run on **Cloud Run**.  
**All structured data** (product catalog + crawl/ingest tables) lives on **one Neon project**.  
Cluster still hosts optional crawl workers (when enabled) that connect to Neon — **no CNPG dual-DB**.

| Plane | Account key | Project / org |
|-------|-------------|----------------|
| GCP | `opportunities` | `stawi-opportunities` (europe-west1) |
| Neon | `opportunities` | org via `bootstrap-neon-account.sh` (SOPS present) |

## Applications (Cloud Run)

| App directory | Role | Neon | Public path |
|---------------|------|------|-------------|
| `opportunities-matching` | Candidates, matches, CV/chat, billing webhooks; **owns Neon project** | yes (owner) | `/matching` |
| `opportunities-api` | Public search + detail; attaches matching DB URL | same Neon | **`/opportunities`** |

**Optional on cluster (same Neon `DATABASE_URL`):** crawler, frontier-worker, worker-*, writer, materializer, NATS.

## Database (single Neon)

**One Postgres database** holds everything for now:

| Domain | Tables (examples) |
|--------|-------------------|
| Product / matching | `opportunities`, candidates, matches, placement, saved jobs, billing caches |
| Crawl / ingest | `sources`, `source_recipes`, `crawl_*`, `job_ingest_queue`, `job_ingest_events`, frontier |

Later: split into separate Neon databases/branches within the same org if cost or isolation requires it.

Search uses **`lakebase_text`** (BM25), **not** `pg_search`.

**Do not set `PRODUCT_DATABASE_URL`** in production — that dual-DB path is retired.  
Workers use a single `DATABASE_URL` pointing at Neon.

## Path migration

| Old | New (canonical) |
|-----|-----------------|
| `/jobs` | **`/opportunities`** |
| OAuth resource `/jobs` | **`/opportunities`** |
| `/matching` | `/matching` (unchanged) |

## Prerequisites

1. GCP + Neon onboard for `opportunities` (merged).
2. **Lakebase Search** enabled so `CREATE EXTENSION lakebase_text` succeeds.
3. Seed SM in `stawi-opportunities`:
   - `hydra-webhook-psk`, `billing-webhook-secret`, `checkout-internal-token`
   - `opportunities-matching-database-url` (+ optional `-direct`)
4. Images in AR `ghcr-mirror` (or public GHCR).

## Apply order

```text
1. opportunities-matching   # Neon + product/matching migrations + Pub/Sub
2. opportunities-api        # same DATABASE_URL
3. Crawler capability migrate against Neon (DO_DATABASE_MIGRATE once)
4. Edge routes /opportunities + /matching
5. Cluster workers (optional): DATABASE_URL from Neon secret only
```

```bash
# Neon URL into cluster for crawl workers + migrate jobs
URL=$(gcloud secrets versions access latest \
  --secret=opportunities-matching-database-url \
  --project=stawi-opportunities)
kubectl -n product-opportunities create secret generic product-neon-credentials-opportunities \
  --from-literal=DATABASE_URL="$URL" \
  --from-literal=PRODUCT_DATABASE_URL="$URL" \
  --dry-run=client -o yaml | kubectl apply -f -
```

## Extensions (Neon)

```hcl
neon_extensions = [
  "uuid-ossp", "pg_stat_statements", "pg_trgm",
  "btree_gin", "btree_gist", "vector",
  "lakebase_text", "timescaledb",
]
```

Timescale hypertables/policies soft-fail on Apache Neon editions (migration notices).

## Smoke

```bash
curl -sS "https://api.stawi.org/opportunities/api/search?q=golang&limit=3"
curl -sS "https://api.stawi.org/matching/candidates/match-kinds"
```
