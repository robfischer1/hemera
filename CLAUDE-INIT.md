Codebase orientation for AI sessions. Posture and governance live in AGENTS.md
(furnace-compiled); this file is the repo-specific map, read on demand.

## Overview

Hemera is a Forge **substrate star**: the constellation's observability plane —
five upstream Docker containers (no custom images, no build step): an OTel
Collector (single OTLP ingest point), Prometheus (metrics), Loki (logs), Tempo
(traces), and Grafana (dashboards).

> **The IaC root moved to `rob/infra` (Recentralization Wave 7, 2026-07-16,
> commit `f6e00dd`).** This repo no longer holds `main.tf` / `backend.tf` /
> `providers.tf` / `variables.tf` / `versions.tf` or the `config/` upload tree —
> they were deleted here and now live in `rob/infra` at
> `stacks/platform/observability`, deploying via `deploy-platform.yml`
> (`stack=observability`; PG state schema `hemera`, unchanged). This repo is
> **no longer a tofu root** — it keeps only the star manifest (`star.toml`),
> the admission gate, docs, and specs. The **Architecture / module map** and
> **Build / Test / Run** sections below describe that pre-Wave-7 module shape
> for orientation (it did not change shape when it moved) — do not expect to
> find those files in a clone of *this* repo.

Role in the fleet: every other star's `Settings.otel_endpoint` points at
`http://hemera-otelcol:4318`. Hemera fans each signal to its backend and exposes
query surfaces; it asserts no health/standing logic itself (`providers.tf`: "Tofu
only places containers; Nyx judges health"). Nyx queries Hemera's backends
directly over `hemera-net` — see `docs/nyx-telemetry-seam.md` for the exact
PromQL/LogQL contract Nyx's membership-standing engine binds to.

## Architecture / module map

This is IaC, not application code — there is no `src/`. Two layers, in two repos:

**What lives in *this* repo today (post-Wave-7):**

| Path | Responsibility |
| :-- | :-- |
| `star.toml` | Star manifest: identity (`name`, `cluster`), charter, interface (`sync = ["otlp"]`), observability (`exports = ["metrics"]`), and the `[governance]` policy-bundle pin (tag + digest) the admission gate verifies. `[logic].entrypoint = "main.tf"` is kept as a *historical* pointer — that file is not in this repo (see below) |
| `.forgejo/workflows/admit.yml` | PR admission gate (see below) |
| `.forgejo/versions.env` | Single source of truth for CI tool versions (`COSIGN_VERSION`, `CONFTEST_VERSION`, `SYFT_VERSION`, `ORAS_VERSION`) |
| `docs/nyx-telemetry-seam.md` | The Nyx query contract (F4): which backend, which HTTP surface, which query language, per signal — the seam a future Hemera wrapper (if ever built) would implement unchanged |
| `specs/001-signed-state-ops/` | Spec-Kit feature spec/plan/tasks for the signed-state ops surface (Golden Braid B3) — build artifact, not hand-edited |
| `cosign.pub` | Fleet cosign public key, used to verify the governance policy bundle and any signed image |
| `.copier-answers.yml` | Copier template lineage (`tofu-repo-template`) + the answers this repo was generated from |
| `.furnace/pin.toml` | `kit = "code-repo-sdd"`, `provider = "claude"` — furnace's pour metadata for this repo |
| `.specify/` | Spec-Kit scaffold (workflows, templates, `memory/constitution.md`) for AI-driven feature work in this repo |

**The Tofu module itself (relocated — now `rob/infra` at
`stacks/platform/observability`; shape unchanged by the move, shown here for
orientation since this repo's history and docs still refer to it):**

| Path | Responsibility |
| :-- | :-- |
| `main.tf` | All five `docker_container` resources + the private `hemera-net` docker network + the `ext_nets` local (`mnemosyne-net`, `pantheon`) attached by name, never declared. Resource shape: `docker_image` (pull, `keep_locally = true`) → `docker_container` (config via `upload` blocks baking file content into the container at apply — no bind mounts, no host paths, no rebuild) → `networks_advanced` |
| `backend.tf` | Tofu `pg` backend, `schema_name = "hemera"` — shared fleet Postgres state DB, distinct schema per star |
| `providers.tf` | `docker` provider, `host = var.docker_host` |
| `variables.tf` | Every tunable: image tags (`otelcol_image`, `prometheus_image`, `loki_image`, `tempo_image`, `grafana_image`), `metrics_retention` (730d), `otlp_tailnet_ip`, `grafana_admin_password` (sensitive), `grafana_domain`, `grafana_host_port` |
| `versions.tf` | `required_version >= 1.8.0`, `kreuzwerker/docker ~> 3.0` |
| `config/otel-collector.yaml` | Collector pipelines: `otlp` receiver (4317/4318) → `memory_limiter`+`batch` → per-signal exporters (`prometheusremotewrite`, `otlphttp/loki`, `otlp/tempo`); own telemetry on `:8888` |
| `config/prometheus.yml`, `loki-config.yaml`, `tempo.yaml` | Backend-native configs, uploaded verbatim into each container |
| `config/grafana/datasources.yaml`, `dashboards.yaml` | Grafana provisioning-as-code |
| `config/grafana/dashboards/*.json` | `fleet-overview.json`, `claude-usage.json`, plus later additions — dashboard JSON baked in at apply |

## Entry points

There is no CLI, no MCP server, no library API here. The two operational entry
points, post-Wave-7:

- **`rob/infra`'s `deploy-platform.yml`** (`stack=observability`) — the
  deployment entry point. The Tofu apply no longer runs against anything in
  *this* repo; `star.toml`'s `[logic].entrypoint = "main.tf"` is a historical
  pointer only (that file lives in `rob/infra` now).
- **`.forgejo/workflows/admit.yml`** — the CI entry point for *this* repo,
  triggered on `pull_request`, `runs-on: nas01`.

## Build / Test / Run

No build. No test suite. No local "run" in this repo — there is no `main.tf`
here to `tofu plan`/`tofu apply` against; that root (and the shared fleet PG
state, PG state schema `hemera`) now lives in `rob/infra` at
`stacks/platform/observability`, applied via `deploy-platform.yml`. See that
repo for the current deploy command.

Both TF_VARs the module needs are still **mandatory** and still resolve from
**Calypso** (Infisical): an apply without `TF_VAR_aether_monitor_password`
recreates `hemera-otelcol` with an empty postgresql-receiver password and the
collector crashloops on config validation (the 2026-07-15 incident that
surfaced this contract). The recipe below is the **pre-Wave-7** manual form —
kept for historical orientation on the Calypso secret-mapping only; it will
not run against this checked-out repo (no `main.tf` here):

```bash
# HISTORICAL (pre-Wave-7) — ran directly against this repo's own tofu root.
# one-time: init the pg backend (conn_str never committed)
tofu init -backend-config="conn_str=$PG_CONN_STR"

# every plan/apply — machine-identity login, then run with both secrets mapped
set -a; . ~/.config/infisical/nas01.env; set +a
export INFISICAL_TOKEN="$(infisical login --method=universal-auth \
  --client-id="$INFISICAL_UNIVERSAL_AUTH_CLIENT_ID" \
  --client-secret="$INFISICAL_UNIVERSAL_AUTH_CLIENT_SECRET" \
  --domain="$INFISICAL_API_URL" --silent --plain)"
infisical run --projectId "$INFISICAL_WORKSPACE_ID" --env prod --recursive --path / --silent -- \
  bash -c 'export TF_VAR_aether_monitor_password="$AETHER_MONITOR_PASSWORD" \
                  TF_VAR_grafana_admin_password="$HEMERA_GRAFANA_ADMIN_PASSWORD" \
                  TF_VAR_docker_host="unix:///var/run/docker.sock"; \
           tofu apply'
```

Calypso prod holds `AETHER_MONITOR_PASSWORD` under `/misc` and
`HEMERA_GRAFANA_ADMIN_PASSWORD` under `/hemera` (hence `--recursive --path /`)
— the same mapping `deploy-platform.yml` uses today.

CI (`admit.yml`) — this repo's only live automation — runs on every PR: installs `uv`/`conftest`/`cosign`/`syft`/`oras`,
pulls+verifies the pinned governance bundle from `star.toml`'s `[governance]`
block via `cosign verify --key cosign.pub`, builds `admission-input.json` via
`uv run --no-project --with constellation python -m constellation.gate`, then
`conftest test admission-input.json -p policy`. There is no Python project env in
this repo (`--no-project` is deliberate) — do not add one for tooling that can run
via `uv run --no-project`.

## Conventions and gotchas

- **This is IaC, not an app — and as of Wave 7, not even a tofu root in *this*
  repo.** Don't look for source files, tests, a package manifest, or `.tf`
  files here; `main.tf`/`backend.tf`/`providers.tf`/`variables.tf`/`versions.tf`
  and `config/` all live in `rob/infra` now (see Overview banner). This repo
  keeps `star.toml`, the admission gate, docs, and specs only.
- **Upstream images only.** Never add a `docker build`/`Dockerfile`; the charter
  is "all images are upstream." Version bumps go through the module's
  `variables.tf` defaults (Renovate-managed fleet-wide) — that file is in
  `rob/infra` now, not here.
- **Config via `upload` blocks, not volumes.** Editing collector/backend
  behavior means editing the YAML under the module's `config/` (in `rob/infra`
  now) — the file content is baked into the container at `tofu apply`, not
  bind-mounted. A running container won't pick up a `config/` edit without a
  re-apply.
- **No health assertions in Tofu.** The module's `providers.tf`/`main.tf` call
  this out explicitly: Tofu places containers, `restart = unless-stopped`
  covers crash loops, and Nyx (a separate star) is the health judge. Don't add
  Terraform health-check logic — it's an intentional non-goal.
- **No host ports except two deliberate exceptions.** (1) The OTel Collector
  binds `4317`/`4318` on the nas01 **tailnet IP** (`var.otlp_tailnet_ip`), never
  `0.0.0.0` — for off-fleet emitters (per-host Anvil otelcol agents). (2) Grafana
  binds `3000` on `127.0.0.1` only, for the host-net Caddy to reverse-proxy. Every
  other container is `hemera-net`-only. If you're adding a new port, ask why it
  isn't east-west first.
- **Grafana auth is header-trust, not a login form.** `GF_AUTH_PROXY_*` env vars
  trust `X-WEBAUTH-USER` from Caddy's tsauth Remote-User shim, whitelisted to the
  `hemera-net` subnet (`192.168.32.0/20`) — Grafana itself is deliberately off
  `mnemosyne-net` so nothing else on the fleet can spoof the header.
  `grafana_admin_password` is a break-glass local-admin fallback only; the real
  value comes from Calypso at apply (`HEMERA_GRAFANA_ADMIN_PASSWORD` →
  `TF_VAR_grafana_admin_password`), never committed.
- **State is shared, not per-repo.** The module's `backend.tf` (now in
  `rob/infra`) points at the fleet PG backend with `schema_name = "hemera"` —
  one schema in a shared `tofu` database on nas01, not an isolated backend.
  Never apply from an ephemeral worktree; it would race the parent's state.
- **`AGENTS.md`/`CLAUDE.md`/`.claude/` are gitignored.** They're
  furnace-provisioned locally at pour time and are not part of the committed
  tree — don't expect to find them in a fresh clone or a CI checkout.
- **`renovate.json` is not in this repo.** The module's `variables.tf` comments
  reference Renovate bumping image tags; that config lives fleet-wide, not
  per-star — don't go looking for it here.
- **Retention is deliberately long.** `metrics_retention` defaults to `730d`
  (2 years) — a 2026-07-02 measurement found 14d of full-fleet metrics costs
  ~5.3MiB against 340G free, so the storage-footprint concern that motivated a
  shorter window no longer holds (see the comment above `variable
  "metrics_retention"` in the module's `variables.tf`, in `rob/infra` now).

## Related repos

- **rob/infra** — the constellation IaC home (platform + services deploy
  lanes). Since Wave 7 this is where Hemera's actual tofu root lives
  (`stacks/platform/observability`), sharing the fleet PG state backend (the
  `tofu` DB, schema `hemera`, unchanged by the move) and deploying via
  `deploy-platform.yml` (`stack=observability`). Hemera is not in `rob/infra`'s
  *services* catalog (it's a platform-tier stack, not an app star) — but it is
  generated/applied from there, not manually from this repo anymore.
- **constellation** (`forgejo.notusmi.com/rob/constellation.git`) — supplies the
  `StarManifest` schema `star.toml` conforms to and the `constellation.gate` /
  `constellation.gate` policy-input builder the admission CI step runs.
- **furnace** — owns the `oci://forgejo.notusmi.com/furnace/policy` governance
  bundle this repo's `[governance]` block pins, and pours `.furnace/pin.toml` +
  the gitignored `AGENTS.md`/`CLAUDE.md`.
- **Nyx** — the sole documented consumer of Hemera's query surfaces (see
  `docs/nyx-telemetry-seam.md`); reads Prometheus/Loki/Tempo directly over
  `hemera-net`, never through a Hemera-owned API.
- **tofu-repo-template** (Copier source, `.copier-answers.yml`) — the template
  this repo was generated from; `copier update` pulls template changes forward.
