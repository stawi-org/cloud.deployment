# Domain / account matrix

## Live prod accounts (typical)

| Account | GCP project | Neon org | Ship SA | WIF deploy | WIF ship |
|---------|-------------|----------|---------|------------|----------|
| identity | `stawi-identity` | org-rapid-mountain-41505493 | cloudrun-ship@… | github-actions | github-ship |
| platform | `stawi-platform` | org-calm-cell-68997035 | cloudrun-ship@… | github-actions | github-ship |
| operations | `stawi-operations` | (ops Neon org) | as bootstrapped | github-actions | optional |
| payments | `stawi-payments` | payments Neon | after bootstrap | after bootstrap | optional |

Registries (source of truth):

- `config/gcp-accounts.yaml`
- `config/neon-accounts.yaml`

SOPS credentials:

- `credentials/gcp/<account>/<env>/auth.yaml`
- `credentials/neon/<account>/auth.yaml`

## App naming

| Domain | Directory / Cloud Run name | Neon `allowed_app_prefixes` |
|--------|----------------------------|-----------------------------|
| identity | `identity-*` | `identity-` |
| platform | `platform-*` | `platform-` |
| operations | `operations-*` | `operations-` |
| payments | `payment-*`, `checkout-*`, … | see neon-accounts |

CI rejects apps whose name does not match the Neon account prefix list.

## Identity dependencies for non-identity apps

Ops/platform Frame services need:

| Dependency | Stable DNS / source |
|------------|---------------------|
| OIDC public | `https://oauth2.stawi.org` |
| OIDC admin | `https://oauth2-w.stawi.org` |
| Keto read | `https://authz.stawi.org` |
| Keto write | `https://authz-w.stawi.org` |
| PSK | SM `hydra-webhook-psk` in **their** project |
| Invoker on keto/hydra-admin | runtime SA of this app |

`tofu-deploy` in domain project needs `run.viewer` (or equivalent) on identity project for data sources when required.

## Product paths (prod inventory snapshot)

| Path | Service | Project |
|------|---------|---------|
| `/profile` | identity-profile | stawi-identity |
| `/tenancy` | identity-tenancy | stawi-identity |
| `/identity` | identity-identity | stawi-identity |
| `/devices` | platform-devices | stawi-platform |
| `/settings` | platform-settings | stawi-platform |
| `/geolocation` | platform-geolocation | stawi-platform |
| `/files` | platform-files | stawi-platform |
| `/audit` … | operations-* | stawi-operations |

Hosts: `accounts`, `oauth2`, `oauth2-w`, `authz`, `authz-w` → identity Cloud Run.

## Neon region

Module default: **`aws-eu-central-1`** (not GCP region string).
