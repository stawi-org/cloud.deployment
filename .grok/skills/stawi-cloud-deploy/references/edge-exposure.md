# Cloud Run public edge exposure

## Two front doors

| Front door | Hosts | How |
|------------|-------|-----|
| **Product path gateway** | `api.stawi.org/<path>` | Cloudflare Worker (`edge/cloudflare-api-gateway`) |
| **Stable identity hosts** | `accounts`, `oauth2`, `oauth2-w`, `authz`, `authz-w` | CF orange CNAME → Cloud Run (Host rewrite / domain mapping) |

Policy: no product hostnames like `profile.stawi.org`. Path convention matches old K8s Gateway: client hits `https://api.stawi.org/profile/...`; Worker **strips** `/profile` so the service sees `/...`.

OAuth audience remains `https://api.stawi.org/profile` (`OAUTH2_RESOURCE_AUDIENCE` / `resource_path`).

## Product path route

Edit `edge/cloudflare-api-gateway/config/routes.prod.json`:

```json
{
  "id": "settings",
  "prefix": "/settings",
  "service": "platform-settings",
  "project": "stawi-platform",
  "origin": "https://platform-settings-XXXXX-ew.a.run.app",
  "strip_prefix": true,
  "enabled": true,
  "public": true,
  "docs": {
    "enabled": true,
    "title": "Settings",
    "openapi_path": "/openapi.yaml"
  }
}
```

Deploy:

```bash
gh workflow run edge-api-gateway.yml
# or from edge/cloudflare-api-gateway: npm test && ./scripts/deploy.sh
```

CORS on the gateway is open (`allow_origins: ["*"]`) for browser SPAs. Preflight is handled at the edge so OPTIONS never hits Cloud Run IAM.

## Direct host CNAMEs

For identity control plane hosts, keep `direct_cnames` in `routes.prod.json` in sync with live `*.run.app` URLs. gRPC hosts (`authz*`) need CF Origin Rules Host rewrite to the run.app host (Worker cannot fall back gRPC cleanly).

Cloud Run **domain mappings** (west1) or CF Host rewrite: prefer stable DNS so origins can rotate without client DNS changes. See `docs/STABLE_DNS.md`.

## Exposure modes (IAM)

| Mode | Anonymous invoker | Use |
|------|-------------------|-----|
| **public** | yes (`allUsers`) | Product APIs, Hydra public, accounts UI |
| **authenticated** | no — Google ID token / invoker SA | Keto, Hydra admin |
| **private** | VPC only | After Shared VPC/PSC |

Frame product services default **public** at Cloud Run; authorization is OAuth/ReBAC in-app.

Cross-project callers of Keto/Hydra admin need `roles/run.invoker` on those services for each domain runtime SA. See `docs/SERVICE_EXPOSURE.md`.

## Domain mapping helper

```bash
./scripts/create-domain-mappings.sh   # when used for CR custom domains in west1
```

TLS Ready can take minutes after map create; EOF during first probe is often still-provisioning.

## Registry

Canonical inventory: `config/public-edge.yaml` + `routes.prod.json`.

## Not this skill path

Cluster Gateway API / HTTPRoute / Colony chart → old skill `antinvestor-service-exposure` and `deployment.manifests`. New services go Cloud Run + this edge.
