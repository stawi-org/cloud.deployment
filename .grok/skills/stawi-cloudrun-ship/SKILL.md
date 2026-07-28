---
name: stawi-cloudrun-ship
description: >
  Ship container images to Stawi Cloud Run from antinvestor service repos via
  decentralized WIF (github-ship → cloudrun-ship SA): public GHCR only, europe-west1
  only, migrate job then service update, ignore OpenTofu image pins. Use when releasing
  a service version, wiring release.yaml / cloudrun-ship.yml, making GHCR public,
  rolling back a revision, bootstrapping ship IAM, or when the user runs
  /stawi-cloudrun-ship or asks how image deploys work without a cloud.deployment PR.
---

# Decentralized Cloud Run image ship

**Split of ownership**

| Concern | Owner | Cadence |
|---------|--------|---------|
| Project, SA, secrets, Neon, Pub/Sub, OIDC env, migrate **job definition** | `cloud.deployment` OpenTofu | Rare |
| Live container image + migrate **execution** | Service repo on `v*.*.*` tag | Every release |

Cloud Run does not auto-pull tags. Shipping is explicit: release → WIF → `gcloud run` update.

## Hard rules

| Rule | Value |
|------|--------|
| Registry | **Public `ghcr.io/antinvestor/...` only** |
| Region | **`europe-west1` only** (west9 rejected by workflow) |
| Artifact Registry | **Not used** for service images |
| OpenTofu | `lifecycle.ignore_changes` on service/job image — infra apply must not clobber ship |

Reusable workflow:

`antinvestor/common/.github/workflows/cloudrun-ship.yml`

## Release flow

```text
service repo tag v1.2.3
  ├─ docker-release → ghcr.io/antinvestor/<image>:v1.2.3  (public)
  └─ cloudrun-ship
       WIF: github-ship → cloudrun-ship@PROJECT
       1. update {app}-migrate job image
       2. execute migrate --wait
       3. update Cloud Run service image → new revision
```

## Caller contract (`release.yaml` in service repo)

```yaml
jobs:
  ship:
    uses: antinvestor/common/.github/workflows/cloudrun-ship.yml@main
    with:
      image: ghcr.io/antinvestor/service-profile:${{ github.ref_name }}
      service: identity-profile
      project_id: stawi-identity
      region: europe-west1          # default; do not pass west9
      migrate_job: identity-profile-migrate
      ship_service_account: cloudrun-ship@stawi-identity.iam.gserviceaccount.com
      workload_identity_provider: projects/721554040672/locations/global/workloadIdentityPools/github/providers/github-ship
```

Do **not** pass `*.pkg.dev` or `gcr.io` images.

## Known prod mappings

### Identity (`stawi-identity`)

| GitHub repo | Image | Service | Migrate job |
|-------------|-------|---------|-------------|
| service-profile | ghcr.io/antinvestor/service-profile | identity-profile | identity-profile-migrate |
| service-authentication | …/service-authentication | identity-authentication | identity-authentication-migrate |
| service-authentication | …/service-authentication-tenancy | identity-tenancy | identity-tenancy-migrate |
| service-fintech | …/service-fintech-identity | identity-identity | identity-identity-migrate |

```text
ship_service_account: cloudrun-ship@stawi-identity.iam.gserviceaccount.com
workload_identity_provider: projects/721554040672/.../providers/github-ship
```

### Platform (`stawi-platform`)

| Image | Service |
|-------|---------|
| service-profile-devices | platform-devices |
| service-profile-settings | platform-settings |
| service-profile-geolocation | platform-geolocation |
| service-files | platform-files |

```text
ship_service_account: cloudrun-ship@stawi-platform.iam.gserviceaccount.com
workload_identity_provider: projects/305282281906/.../providers/github-ship
```

Read live numbers from `config/gcp-accounts.yaml` when wiring a new project.

## Bootstrap ship IAM (once per project)

After runtime SAs exist (first OpenTofu apply):

```bash
./scripts/bootstrap-cloudrun-ship.sh \
  --project <GCP_PROJECT_ID> \
  --project-number <NUM> \
  --runtime-sa sa1,sa2 \
  --ship-repo antinvestor/service-foo,antinvestor/service-bar
```

- Does **not** widen `tofu-deploy` WIF (stays cloud.deployment-only).
- Grants ship SA `run.developer` + `actAs` on listed runtime SAs.
- Re-run to add new SAs/repos.

## GHCR must be public

Cloud Run pulls anonymously.

```bash
gh auth refresh -h github.com -s read:packages,write:packages
./scripts/make-ghcr-public.sh
```

New packages: ensure docker-release sets visibility public.

## Rollback

```bash
gcloud run services update-traffic <service> \
  --region=europe-west1 --project=<project> \
  --to-revisions=<PREVIOUS_REVISION>=100
```

Or re-run ship for an older `v*.*.*` tag.

## When you still need cloud.deployment apply

- First-time service create
- New env vars, secrets, scaling, Pub/Sub topics, Neon
- IAM / WIF / account bootstrap

Image-only releases **never** need a monorepo image pin PR.

## Failure modes

| Symptom | Check |
|---------|--------|
| WIF permission denied | Repo in github-ship attribute condition; SA has workloadIdentityUser |
| Image pull error | Package public? Image `ghcr.io/...`? |
| Workflow rejected region | Must be europe-west1 |
| Migrate fails | Direct DB secret, job exists, job SA roles |
| Apply overwrote image | Should not — if it did, lifecycle ignore missing on service module |

## Docs

- `docs/CLOUDRUN_SHIP.md`
- `docs/DEPLOY_IDENTITY.md` / `DEPLOY_PLATFORM.md` / `DEPLOY_OPERATIONS.md`
