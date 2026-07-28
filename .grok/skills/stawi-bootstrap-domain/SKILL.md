---
name: stawi-bootstrap-domain
description: >
  Bootstrap a new Stawi domain for Cloud Run deploys: GCP project (APIs, tofu-deploy WIF,
  operator IAM, gcp-accounts.yaml + SOPS auth), independent Neon org credentials
  (neon-accounts.yaml + SOPS), and optional cloudrun-ship WIF for service-repo image ships.
  Use when onboarding a new GCP/Neon account, running bootstrap-gcp-account.sh,
  bootstrap-neon-account.sh, bootstrap-cloudrun-ship.sh, fixing Owner/SOLO_MUST_INVITE_OWNERS
  IAM fallbacks, or when the user runs /stawi-bootstrap-domain or asks how to bootstrap
  another account/project for payments, api, labs, or a new domain.
---

# Bootstrap domain accounts (GCP + Neon + ship)

GCP, Neon, and ship are **independent**. Only GCP is required to start OpenTofu applies. Neon is required when apps set `neon.account`. Ship is required for decentralized image releases from service repos.

Always use region **`europe-west1`**.

## Prerequisites

- `gcloud` authenticated with rights on the target project
- `sops`, `yq`, `jq`, `git`, `curl`
- Public age key already in repo `.sops.yaml` (encrypt does not need private key)
- `GITHUB_TOKEN` for push/PR from Cloud Shell or CI-less machine
- Repo secrets already on `stawi-org/cloud.deployment`: `R2_*`, `SOPS_AGE_KEY`

## 1. GCP (required)

```bash
export GITHUB_TOKEN=ghp_xxx

./scripts/bootstrap-gcp-account.sh \
  --account <KEY> \
  --env stawi-prod \
  --project <GCP_PROJECT_ID> \
  --region europe-west1 \
  --repo-path "$PWD"
```

Examples:

```bash
./scripts/bootstrap-gcp-account.sh \
  --account payments --env stawi-prod \
  --project stawi-payments --region europe-west1

./scripts/bootstrap-gcp-account.sh \
  --account api --env stawi-prod \
  --project stawi-api --region europe-west1
```

### What it does

1. Enables Run, SM, Pub/Sub, IAM, STS, etc.
2. Creates `tofu-deploy@PROJECT` + WIF pool/provider for `stawi-org/cloud.deployment` only
3. Grants deploy SA roles (Run, SM, Pub/Sub, SA admin/user, …)
4. Grants operator `bwire517@gmail.com` full control (Owner preferred)
5. Updates `config/gcp-accounts.yaml` (auto-creates account/env if missing)
6. Writes SOPS `credentials/gcp/<account>/<env>/auth.yaml`
7. Opens a PR

### Owner IAM ERROR (expected)

```
SOLO_MUST_INVITE_OWNERS
falling back to Editor + project IAM admin + domain admin roles
roles/editor → user:bwire517@gmail.com
```

**Not fatal.** Org policy blocks Owner binding for external Gmail. Fallback suite is sufficient for operate + deploy. Continue until `GCP ready for cloud.deployment…` and the PR section.

IAM-only refresh (no git):

```bash
./scripts/bootstrap-gcp-account.sh \
  --account <KEY> --env stawi-prod --project <ID> \
  --region europe-west1 --iam-only
```

### After GCP PR

1. Merge PR.
2. Confirm registry has real project number / WIF resource (not `PROJECT_NUMBER` placeholder).
3. Smoke: `./.github/scripts/resolve-app-context.sh <app> stawi-prod` once an app exists.

## 2. Neon (optional, independent)

Create org + API key in Neon console first. Then:

```bash
export API_KEY=napi_xxx
export GITHUB_TOKEN=ghp_xxx

./scripts/bootstrap-neon-account.sh \
  --account <KEY> \
  --api-key "$API_KEY" \
  --org-hint "Stawi <Domain>" \
  --org-id org-xxxx \
  --repo-path "$PWD"
```

Writes:

- `credentials/neon/<account>/auth.yaml` (SOPS)
- `config/neon-accounts.yaml` metadata (`sops_auth_path`, org hint/id, prefixes)

Set `allowed_app_prefixes` appropriately (e.g. `payment-`, `operations-`) so wrong-domain apps fail closed.

Apps link via `app.yaml` → `neon.account` only. Never pass Neon keys into the GCP bootstrap script.

## 3. Cloud Run ship (optional, after runtime SAs exist)

Creates `cloudrun-ship@PROJECT` + WIF provider `github-ship` allowlisting **service repos** (not cloud.deployment).

```bash
PROJECT_NUM=$(gcloud projects describe <GCP_PROJECT_ID> --format='value(projectNumber)')

./scripts/bootstrap-cloudrun-ship.sh \
  --project <GCP_PROJECT_ID> \
  --project-number "$PROJECT_NUM" \
  --runtime-sa sa1,sa2,sa3 \
  --ship-repo antinvestor/service-foo,antinvestor/service-bar
```

Then ensure `config/gcp-accounts.yaml` env has:

```yaml
ship_workload_identity_provider: projects/<NUM>/locations/global/workloadIdentityPools/github/providers/github-ship
ship_service_account: cloudrun-ship@<project>.iam.gserviceaccount.com
```

Service repo callers: skill **`stawi-cloudrun-ship`**.

## 4. Domain-specific follow-ups

| Domain | Notes |
|--------|--------|
| ops/platform | Seed `hydra-webhook-psk` into project SM (same value as identity) |
| ops/platform | Grant runtime SAs invoker on identity keto + hydra-admin if they call them |
| Domain → identity | Grant domain `tofu-deploy` `run.viewer` on `stawi-identity` if data sources need it |
| api | May omit Neon; path LB / Worker config separate |

## Safety

- Bootstrap scripts are **idempotent** and **additive** (no project/service deletes).
- Scripts hard-reset clone to `origin/main` (stash dirty trees first).
- Never put API keys in `config/*-accounts.yaml`.

## Docs

- `docs/GCP_BOOTSTRAP.md`
- `docs/NEON_BOOTSTRAP.md`
- `docs/CLOUDRUN_SHIP.md`
- `docs/GITHUB_SECRETS.md`
