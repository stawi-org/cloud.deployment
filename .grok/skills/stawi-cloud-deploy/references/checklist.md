# Deploy checklist

## Before first PR

- [ ] Copied from `apps/_template`, not K8s YAML
- [ ] Name is DNS-safe lowercase hyphens; matches domain prefix
- [ ] `app.yaml`: `gcp.account` (+ `neon.account` if DB) valid and allowed
- [ ] `./.github/scripts/resolve-app-context.sh <app> stawi-prod` succeeds
- [ ] `envs/stawi-prod.tfvars`: GHCR image; no west9
- [ ] `main.tf` uses `module.frame` only (unless special-cased app)
- [ ] `resource_path` chosen and unique under `api.stawi.org`
- [ ] Identity knobs correct (null for identity domain; stawi-identity for others)
- [ ] No HelmRelease / Flux / NATS / CNPG under `apps/`
- [ ] Edge route added (or documented host exception)
- [ ] Repo secrets `R2_*` + `SOPS_AGE_KEY` present
- [ ] SOPS credential files exist for selected accounts

## After merge / apply

- [ ] Cloud Run service Ready in `europe-west1`
- [ ] Migrate job exists (`{app}-migrate`); image ship executes it
- [ ] SM secrets: `{app}-database-url`, `{app}-database-url-direct` (if DB)
- [ ] Pub/Sub topic `{app}-events` + push subscription
- [ ] Edge origin points at live `*.run.app` (west1 / `ew`)
- [ ] `curl` or browser hits `api.stawi.org<path>` as expected
- [ ] Ship WIF allowlists service repo + runtime SA (`bootstrap-cloudrun-ship.sh`)
- [ ] Service repo `release.yaml` points at correct project/region/service/migrate job

## Image release (service repo)

- [ ] Tag `v*.*.*`
- [ ] Image on public GHCR
- [ ] Ship workflow: region `europe-west1`, image `ghcr.io/...`
- [ ] Migrate job ran before traffic revision

## Rollback

```bash
gcloud run services update-traffic <service> \
  --region=europe-west1 --project=<project> \
  --to-revisions=<PREVIOUS_REVISION>=100
```

Or re-ship previous semver tag from service repo.
