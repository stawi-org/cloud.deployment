---
name: stawi-cloud-deploy
description: >
  Deploy and operate Stawi Frame services on Cloud Run + Neon in cloud.deployment.
  Covers adding apps from _template, frame-cloudrun-app module wiring, account selection
  (gcp/neon), OpenTofu plan/apply CI, GHCR image policy, europe-west1 region, public edge
  paths on api.stawi.org, and post-deploy verification. Use when adding a Cloud Run app,
  deploying a service, wiring Neon, updating tfvars, running app-plan/app-apply, exposing
  a path on api.stawi.org, or when the user runs /stawi-cloud-deploy, /deploy-service,
  or asks how to deploy consistently on Cloud Run (not Kubernetes).
---

# Stawi Cloud Run + Neon deploy

Operate in **`stawi-org/cloud.deployment`**. This is **not** the K8s path
(`deployment.manifests` / Gateway HTTPRoute). Do not add HelmRelease, Flux, CNPG, or NATS here.

## Hard rules (never violate)

| Rule | Value |
|------|--------|
| Region | **`europe-west1` only** (west9 retired; domain mapping needs west1) |
| Images | **Public GHCR only** — `ghcr.io/antinvestor/...` (no `*.pkg.dev` for ships) |
| Frame stack | **`modules/frame-cloudrun-app`** for Frame apps |
| Messaging | **Cloud Pub/Sub** only (`{app}-events` + push OIDC) — never NATS |
| State | One R2 state key per **app/env** — never share state across apps |
| Secrets | SM + SOPS credentials — never commit Neon/GCP keys |
| Image bumps | **Service repo ship** on `v*.*.*` tags — not OpenTofu PRs for routine images |
| Prod-first | Default env list: **`stawi-prod` only** until dev is bootstrapped |

## Decision tree

```
New GCP/Neon domain project?
  → load skill stawi-bootstrap-domain

Routine image release / migrate?
  → load skill stawi-cloudrun-ship

New Frame service or infra change (env, secrets, Pub/Sub, Neon, first create)?
  → this skill (workflow below)

Public path / hostname / CORS / CF Worker?
  → read references/edge-exposure.md

Hydra / Keto / edge-lb special cases?
  → do NOT use frame-cloudrun-app; copy existing identity-oauth2-hydra or keto apps

Failure (R2 lock, IAM, Neon, 403, CORS)?
  → read references/troubleshooting.md
```

## Account selection

`app.yaml` chooses **independent** registries:

| Domain | `gcp.account` | `neon.account` | App name prefix |
|--------|---------------|----------------|-----------------|
| identity | `identity` | `identity` | `identity-` |
| platform | `platform` | `platform` | `platform-` |
| operations | `operations` | `operations` | `operations-` |
| payments | `payments` | `payments` | `payment-` / `checkout-` / … |
| api gateway | `api` | omit neon | `api-` |

- Never put platform apps on identity Neon (prefixes enforced).
- Omit `neon:` entirely for GCP-only apps (no DB).
- Resolve before PR: `./.github/scripts/resolve-app-context.sh <app> stawi-prod`

Full matrix: [references/domain-matrix.md](references/domain-matrix.md).

## Workflow: add a Frame service

### 1. Prerequisites

- GCP account bootstrapped (`credentials/gcp/<account>/stawi-prod/auth.yaml` + real WIF in `config/gcp-accounts.yaml`).
- Neon account bootstrapped if DB needed (`credentials/neon/<account>/auth.yaml`).
- Repo secrets: `R2_*`, `SOPS_AGE_KEY`.
- Image exists (or will) at public `ghcr.io/antinvestor/<image>:vX.Y.Z`.
- For ops/platform: identity stack already live (Hydra/Keto + `hydra-webhook-psk` in target project).

### 2. Scaffold

```bash
cp -a apps/_template apps/<domain>-<service>
```

Edit `apps/<domain>-<service>/app.yaml`:

```yaml
name: <domain>-<service>
owners: [platform]   # or domain team
envs:
  - stawi-prod
gcp:
  account: <domain>
neon:
  account: <domain>
runtime: cloudrun
```

### 3. Thin OpenTofu root

Keep `apps/<name>/cloudrun/main.tf` thin — **only** `module.frame` + app-only extras.

**Identity-domain** (`identity-*`): set `identity_project_id = null` and `identity_region = null` (or omit vars and pass null).

**Ops/platform**: keep defaults `identity_project_id = "stawi-identity"`, `identity_region = "europe-west1"`.

Required knobs:

| Input | Notes |
|-------|--------|
| `resource_path` | Path under `api.stawi.org` (e.g. `/settings`) — must match edge route |
| `requested_audience_paths` | Usually `["/profile", "/tenancy"]` |
| `image` in `envs/stawi-prod.tfvars` | Initial GHCR pin; ship may advance it later |
| `platform` | Must match env filename (`stawi-prod`) |

Escape hatches (use sparingly): see [references/frame-app.md](references/frame-app.md).

Do **not** hand-roll SA / Neon / Pub/Sub / migrate / Cloud Run — the composition module owns them.

### 4. Edge route (product APIs)

Most product services are **path-only** on `api.stawi.org` (no per-service hostname).

1. Add route in `edge/cloudflare-api-gateway/config/routes.prod.json`.
2. Deploy Worker: `gh workflow run edge-api-gateway.yml`.
3. After first apply, set `origin` to the live `*.run.app` URL if not already correct.

Details: [references/edge-exposure.md](references/edge-exposure.md).

### 5. Ship wiring (after first apply)

Once runtime SA exists, allowlist the service repo for WIF ship:

```bash
# project-level (idempotent) — include new runtime SA + ship repo
./scripts/bootstrap-cloudrun-ship.sh ...
```

Add `release.yaml` caller in the **service repo** (see skill `stawi-cloudrun-ship`).

### 6. PR → plan → apply

```bash
# Local sanity
./.github/scripts/resolve-app-context.sh <app> stawi-prod

# Open PR; CI runs app-plan for changed apps only
# Merge to main → app-apply.yml

# Manual single-app apply
gh workflow run app-apply.yml -f app=<app> -f env=stawi-prod
```

### 7. Verify

```bash
gcloud run services describe <app> --region=europe-west1 --project=<project> \
  --format='value(status.url,status.conditions)'

# Health via edge (if routed)
curl -sS -o /dev/null -w '%{http_code}\n' "https://api.stawi.org<path>/healthz" || true

# Neon: Secret Manager should have {app}-database-url (+ -direct)
gcloud secrets list --project=<project> --filter="name~<app>"
```

Checklist: [references/checklist.md](references/checklist.md).

## Workflow: infra change only

For env vars, secrets, scaling, Pub/Sub topics, Neon extensions:

1. Edit app `main.tf` / tfvars / `generated_secrets.tf` only.
2. PR → plan → apply.
3. Do **not** bump image in OpenTofu for routine releases (lifecycle ignores image).

## What not to do

- Do not deploy `_template`.
- Do not use `europe-west9` or Artifact Registry app mirrors.
- Do not share one Neon org across domains (prefix policies will fail CI).
- Do not put K8s manifests under `apps/`.
- Do not re-implement frame stack module by module in `main.tf`.
- Do not force-push or amend published apply commits without operator intent.
- Do not treat Owner IAM errors for external Gmail during bootstrap as fatal — fallback is by design (see `stawi-bootstrap-domain`).

## Canonical docs in repo

Prefer live repo docs when details drift:

- `docs/ADDING_AN_APP.md`
- `docs/FRAME_CLOUDRUN_APP.md`
- `docs/CLOUDRUN_SHIP.md`
- `docs/SERVICE_EXPOSURE.md`
- `docs/MODULES.md`
- `docs/GCP_BOOTSTRAP.md` / `docs/NEON_BOOTSTRAP.md`
- `docs/DEPLOY_{IDENTITY,PLATFORM,OPERATIONS}.md`
