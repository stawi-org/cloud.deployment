# Frame app composition (`modules/frame-cloudrun-app`)

## In scope

Identity / operations / platform **Frame** services.

## Out of scope (hand-rolled)

- `identity-oauth2-hydra`
- `identity-authorization-keto`
- `edge-lb-*`
- `api-gateway` (special LB module)

## What the module provisions

1. Hydra (+ Keto) data sources (same- or cross-project)
2. `edge-contract` public edge env defaults
3. Runtime service account
4. Neon project + SM pooled/direct DB URLs (if `has_database`)
5. `hydra-webhook-psk` accessor (unless app owns secret)
6. Pub/Sub `{app}-events` + push OIDC suite
7. Migrate Cloud Run job (`execute=false` by default; argv `["setup"]`)
8. Cloud Run service: **h2c**, public invoker, OAuth/Keto env
9. Optional keep-warm
10. Pub/Sub token creator + run.invoker for push

## Canonical `main.tf`

```hcl
provider "neon"  { api_key = var.neon_api_key }
provider "google" { project = var.project_id; region = var.region }

module "frame" {
  source     = "../../../modules/frame-cloudrun-app"
  app_name   = var.app_name
  project_id = var.project_id
  region     = var.region
  platform   = var.platform
  image      = var.image
  labels     = var.labels

  # ops/platform:
  identity_project_id = var.identity_project_id
  identity_region     = var.identity_region
  # identity domain: both null

  neon_org_id    = var.neon_org_id
  neon_region_id = var.neon_region_id

  resource_path            = "/my-path"
  requested_audience_paths = ["/profile", "/tenancy"]
  app_env                  = {}
}
```

## Defaults (do not re-litigate)

| Knob | Default |
|------|---------|
| `use_http2` | `true` |
| `public_invoker` | `true` |
| `min_instance_count` | `0` |
| `migrate_execute` | `false` |
| OTEL exporters on service | disabled |
| Region | `europe-west1` |
| Neon region | `aws-eu-central-1` |
| OAuth/Keto prod hosts | `oauth2`, `oauth2-w`, `authz`, `authz-w` `.stawi.org` |

## Escape hatches

| Need | How |
|------|-----|
| Owned secrets | `generated_secrets.tf` + `extra_secret_*` / `secret_env_extra` |
| Multi-topic queues | `messaging_topics` + `messaging_subscriptions` (e.g. trustage) |
| Always-on | `min_instance_count = 1` (schedulers) |
| Keep-warm | `enable_keep_warm = true`, probes on `/healthz` |
| No database | `has_database = false` |
| Extra jobs | sibling modules (e.g. tenancy `sync_job`) |
| Skip PSK accessor | `grant_oauth_signer_accessor = false` when app owns PSK |

## Messaging contract

```
publish  → gcppubsub://{project}/{app}-events
receive  → push://{app}-events?protocol=gcppubsub
GCP push → POST /_frame/queue/{app}-events  (OIDC as runtime SA)
```

Migrate jobs: `EVENTS_QUEUE_URL=mem://frame.events.migrate`.

Service code needs Frame ≥ **v2.0.10** and blank-import  
`_ "gocloud.dev/pubsub/gcppubsub"`.

## Database URLs

| Consumer | Secret / source |
|----------|-----------------|
| Cloud Run service | Neon **pooled** URL (`{app}-database-url`) |
| Migrate job | Neon **direct** URL (`{app}-database-url-direct`) |

## Shared secret: `hydra-webhook-psk`

| Project | Owner of value | Consumers |
|---------|----------------|-----------|
| stawi-identity | hydra app | identity runtimes |
| stawi-operations | operations-audit (copy) | ops runtimes |
| stawi-platform | seeded OOB (same value) | platform runtimes |

## State backend

Do not change R2 pattern. Key:

```
cloud-deployment/apps/<app>/<env>/terraform.tfstate
```

See `docs/BACKEND.md`.

## First apply after module migration

Use `moved.tf` so resources relocate, not recreate. Delete `moved.tf` after green apply on all envs.
