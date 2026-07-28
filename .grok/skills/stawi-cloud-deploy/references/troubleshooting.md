# Deploy troubleshooting

## Bootstrap: Owner IAM ERROR for Gmail

```
SOLO_MUST_INVITE_OWNERS / ORG_MUST_INVITE_EXTERNAL_OWNERS
could not bind roles/owner … falling back to Editor + …
```

**Expected.** Org policy blocks Owner for external Gmail via binding API. Script falls back to Editor + projectIamAdmin + admin suite. Continue; only fail if fallback roles also fail.

True Owner requires Console **invite** as owner.

## R2 / OpenTofu state lock 412

```
Error acquiring the state lock … 412
```

Clear lock (operator):

```bash
gh workflow run r2-clear-state-lock.yml -f app=<app> -f env=stawi-prod
# or docs/scripts for r2-clear-state-lock
```

Do not delete state objects casually. Confirm no other apply is running.

## Secret Manager 409 already exists

Import existing secret into state or use app-prefixed secret names. Bootstrap/seed scripts are idempotent where possible; OpenTofu may need `import` for pre-created secrets.

## Domain mapping TLS EOF / not Ready

Wait for Google-managed cert. Re-check:

```bash
gcloud beta run domain-mappings describe --domain=<host> \
  --region=europe-west1 --project=<project>
```

## Cloud Run 403

| Cause | Fix |
|-------|-----|
| Authenticated exposure, no ID token | Grant invoker or send Google ID token with audience = service URL / custom audience |
| Wrong host to IAM service | CF Host rewrite must present `*.run.app` Host that Cloud Run expects |
| Pub/Sub push | Runtime SA needs run.invoker + token creator for Pub/Sub agent |

## CORS browser failures

OPTIONS must be answered at **edge** (Worker). Do not rely on Cloud Run for preflight when IAM would 401/403. Gateway CORS currently reflects any Origin.

## Neon auth / org mismatch

- Wrong `neon.account` → CI decrypts wrong key or prefix deny.
- Org switch: apply rebinds when refresh fails; orphan projects in old org need manual Neon console delete.
- Always pass `--org-id` when re-bootstrapping Neon.

## Image pull failures

GHCR package must be **public**. Fix:

```bash
./scripts/make-ghcr-public.sh
# or common repo make-ghcr-public workflow
```

Ship rejects non-`ghcr.io` images and non-`europe-west1` regions.

## Plan applies wrong project

`resolve-app-context.sh` must show correct project/WIF from registry. Placeholder `PROJECT_NUMBER` means GCP bootstrap PR not merged or incomplete.

## Cross-project identity data source failures

Domain `tofu-deploy` needs permission to view identity Cloud Run services. Ensure identity is applied first and IAM grants exist.

## Flux / cluster apps still running

Services fully on Cloud Run should be scaled down in `deployment.manifests` (replicaCount 0 / KEDA 0) **without** suspending Flux app reconciliation if scale-down is the desired steady state. Do not leave dual traffic unless intentional.

## OpenTofu ForceNew on region

Region change recreates Cloud Run services. Always set `europe-west1` from day one; do not toggle regions in place without a migration plan (`docs/REGION_MIGRATION_EUROPE_WEST1.md`).
