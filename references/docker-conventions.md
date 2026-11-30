# Docker & Docker Compose Conventions

> **Enforced rules are linked here, never restated.** Any rule with an automated check in `lucos_repos` is defined in `lucos_repos/conventions/*.go` and rendered into the generated [convention catalogue](https://github.com/lucas42/lucos_repos/blob/main/docs/conventions.md). That catalogue is the single source of truth; this page links it. Everything below the enforced-conventions table is hand-written guidance with **no** enforcement counterpart — gotchas, templates, wiring narrative, runbooks, incident history.
>
> **Editing this page?** If the rule has (or gains) a convention check, link its catalogue entry — do not paraphrase it. If it has no check, write it in the guidance half. Rationale: `lucos_repos` ADR-0007 — a hand-written copy of an enforced rule drifts silently from the check, and agents trust the doc over the source.

## Enforced conventions — link, don't restate

| Topic | Catalogue entry |
|---|---|
| The *pattern* of a `container_name`, where one is set | [`container-naming`](https://github.com/lucas42/lucos_repos/blob/main/docs/conventions.md#container-naming) |
| A `healthcheck:` on every service with a `build:` key | [`docker-healthcheck-on-built-services`](https://github.com/lucas42/lucos_repos/blob/main/docs/conventions.md#docker-healthcheck-on-built-services) |
| Env vars read by code are passed through in compose | [`env-var-passthrough`](https://github.com/lucas42/lucos_repos/blob/main/docs/conventions.md#env-var-passthrough), [`standard-env-vars-in-compose`](https://github.com/lucas42/lucos_repos/blob/main/docs/conventions.md#standard-env-vars-in-compose) |
| `ARG`/`ENV VERSION` in the Dockerfile + `${VERSION:-latest}` image tag | [`dockerfile-exposes-version`](https://github.com/lucas42/lucos_repos/blob/main/docs/conventions.md#dockerfile-exposes-version) |
| `COPY --from=<external-image>` must be backed by a named `FROM` stage | [`dockerfile-copy-from-dependabot-blind`](https://github.com/lucas42/lucos_repos/blob/main/docs/conventions.md#dockerfile-copy-from-dependabot-blind) |
| A Dependabot `docker` updater entry per built-service Dockerfile directory | [`docker-dependabot-updater-present`](https://github.com/lucas42/lucos_repos/blob/main/docs/conventions.md#docker-dependabot-updater-present) |

Each entry carries the rule, its rationale and the suggested fix, generated from the check itself. Read the entry — and `lucos_repos/conventions/<id>.go` behind it — before acting on a naming or compose change; the check is what actually gates the audit, not any prose on this page.

Two things you might expect to be enforced and are **not**, so they live in the guidance half below: **explicit volume declaration** (including `lucos_configy/config/volumes.yaml` registration) and **image naming**. There is no volume-related convention in the registry, and `container-naming` inspects `container_name` only — it never looks at `image:`.

---

The rest of this page is guidance. None of it has an automated check.

## Container naming

`container_name` must be set on every container. Its *pattern* is enforced ([`container-naming`](https://github.com/lucas42/lucos_repos/blob/main/docs/conventions.md#container-naming)) and so is not restated here — but that check skips a service with no `container_name` at all, treating the Compose-generated name as out of scope. Setting it explicitly is what makes `docker ps` output correlate with the source repo, and nothing audits it.

## Image naming (built containers only)

- Set `image:` on any container built from a Dockerfile
- **Multi-container services:** `lucas42/lucos_<project>_<role>` (e.g. `lucas42/lucos_photos_api`)
- **Single-container services:** `lucas42/lucos_<project>` with no suffix (e.g. `lucas42/lucos_aithne`)

The tag on that image *is* enforced — see [`dockerfile-exposes-version`](https://github.com/lucas42/lucos_repos/blob/main/docs/conventions.md#dockerfile-exposes-version).

## Environment variables in compose

**Do not use `env_file`** — it breaks the CI build step.

Instead, declare every environment variable explicitly in the `environment` section using **array syntax**. This makes it clear which containers use which variables, and allows pass-through vars (sourced from the host environment / `.env` file) without specifying their values:

```yaml
environment:
  - SYSTEM                          # pass-through from host env
  - POSTGRES_PASSWORD               # pass-through from host env
  - POSTGRES_USER=photos            # hardcoded value
  - REDIS_URL=redis://redis:6379    # hardcoded value
```

Dictionary syntax cannot express pass-through vars without a value, so always use array syntax in `environment`.

Note: Docker Compose still reads `.env` for **compose-level** variable substitution (e.g. `${PORT}` in `ports:`) even without `env_file` — this is a separate mechanism and is fine to use.

*Which* variables must appear in that block is enforced — see [`env-var-passthrough`](https://github.com/lucas42/lucos_repos/blob/main/docs/conventions.md#env-var-passthrough) and [`standard-env-vars-in-compose`](https://github.com/lucas42/lucos_repos/blob/main/docs/conventions.md#standard-env-vars-in-compose).

## Build context

When multiple services share code (e.g. a shared Python package), set the build context to the repo root and specify the Dockerfile path explicitly:

```yaml
build:
  context: .
  dockerfile: api/Dockerfile
```

The Dockerfile can then `COPY shared/ /shared/` from the repo root.

## Volumes

Always declare every volume explicitly — both in the service's `volumes:` mount and in the top-level `volumes:` section. Never rely on anonymous volumes created implicitly by a Docker image's `VOLUME` directive.

Anonymous volumes don't receive Docker Compose project labels, which breaks `lucos_backups` monitoring. The same labels also govern whether compose will adopt a volume at all — see [Recreating compose-managed resources by hand](#recreating-compose-managed-resources-by-hand).

```yaml
services:
  redis:
    image: redis:7-alpine
    volumes:
      - redis_data:/data        # explicit mount — never omit this

volumes:
  redis_data:                   # always declare at top level
```

Every named volume must also be added to **`lucos_configy/config/volumes.yaml`** with a description and `recreate_effort`. Docker Compose names volumes as `<project>_<volume_name>` (e.g. `lucos_photos_redis_data`). Valid `recreate_effort` values:

| Value | Meaning |
|---|---|
| `automatic` | Can be fully regenerated automatically |
| `small` | Small technical effort to recreate |
| `tolerable` | Loss would be tolerable |
| `considerable` | Considerable effort to recreate |
| `huge` | Huge effort / primary source data |
| `remote` | Remote mount from elsewhere — set `skip_backup: true` |

## Recreating compose-managed resources by hand

**Compose will not adopt a resource it did not create.** It matches networks and volumes on its own `com.docker.compose.*` labels, not on name or configuration, so a resource recreated with a bare `docker network create` / `docker volume create` is invisible to it. The next `docker compose up` exits 1:

```
a network with name <name> exists but was not created by compose.
network <name> was found but has incorrect label com.docker.compose.network set to ""
(expected: "default")
```

Prefer letting CI redeploy the service, which recreates and labels the resource correctly — and note there is no on-host compose file to fall back on ([ADR-0008](https://github.com/lucas42/lucos/blob/main/docs/adr/0008-no-onhost-source-of-truth-for-compose-managed-state.md)). Where a manual recreate is unavoidable — a rollback mid-outage, where the recorded config is in hand and waiting for CI is not an option — apply the labels explicitly:

```bash
docker network create \
  --label com.docker.compose.network=default \
  --label com.docker.compose.project=<project_name> \
  --label com.docker.compose.version=<compose_version> \
  --subnet <recorded_subnet> <network_name>
```

Network **ID** does not matter — compose reattaches by name, so a replacement with a new ID is fine.

The volume case is the same rule and is documented in depth, including a degraded-mode path for when the image cannot be pulled: [`lucos_backups/docs/restore-runbook.md`](https://github.com/lucas42/lucos_backups/blob/main/docs/restore-runbook.md). Follow that procedure for volumes rather than improvising.

## Networking

- HTTP traffic is proxied through a shared Nginx reverse proxy; TLS is terminated externally
- Services are exposed on `${PORT}`, configured per-environment via lucos_creds
- Containers on the same Docker Compose network communicate via service name as hostname

### An existing network silently ignores changed `networks:` config — so neither the file nor the live state is evidence on its own

**A Docker network that already exists does not pick up changed configuration when its compose project is redeployed.** The declared config is ignored, the deploy reports success, `docker compose config` renders clean, and nothing detects the divergence. Three estate networks ran with `EnableIPv6=false` for **ten weeks** while declaring `enable_ipv6: true` (merged 2026-05-22), because they were created in 2024 and never recreated. Applying such a change requires **recreating** the network, which stops every attached container.

Two opposite misreadings follow, and the estate has made **both** within ten weeks. Before citing either source, say which question you are answering:

- **The compose file tells you what was *declared*, never what is *live*.** Do not cite `enable_ipv6: true` (or any network attribute) in a compose file as evidence the running network has it. Check with `docker network inspect <net> --format '{{.EnableIPv6}}'`, and for reachability run an actual probe from inside a container with a control alongside.
- **`docker network inspect` tells you the *live state*, never the *intent*.** An accurate observation that a network is IPv4-only is not a record that IPv4-only was chosen. Do not let "verified live" harden into "documented" or "by design" — that inversion is what kept the ten-week divergence looking deliberate.

There is no on-host compose file to consult ([ADR-0008](https://github.com/lucas42/lucos/blob/main/docs/adr/0008-no-onhost-source-of-truth-for-compose-managed-state.md)); compose files are deployed transiently by CI and gone afterwards. Deploy-time detection of declared-vs-live divergence is tracked at lucas42/lucos#279.

## Restart policy

Always set `restart: always` on persistent service containers. Without it, containers stay down after a host reboot or Docker daemon restart. One-shot/batch containers (e.g. ingestors that run to completion) should use `restart: no`. Note that `always` also revives a container that was *manually stopped* (`docker stop` / `docker compose stop`) on the next daemon restart; only removing it (`docker compose down` / `docker rm`) keeps it down. This matters for development copies that hold production credentials (lucos#333).

## Healthchecks

> **`Healthy` ≠ end-to-end working.** Docker's status only proves the healthcheck command returned 0 — not that the service is reachable or its dependencies are up. See [`references/healthcheck-depth.md`](healthcheck-depth.md) for the two failure modes, author-side guidance (probe real dependencies, not just loopback), and verifier-side rules (external `curl /_info`).

Whether a healthcheck must be *present* is enforced — see [`docker-healthcheck-on-built-services`](https://github.com/lucas42/lucos_repos/blob/main/docs/conventions.md#docker-healthcheck-on-built-services). How to write one that works is not checked by anything:

- **Always use `CMD-SHELL`** for healthchecks that need env var expansion (e.g. `${PORT}`). `CMD` array form skips the shell — `${PORT}` stays as a literal string.
- **Never use `localhost` in healthcheck probe URLs — always use `127.0.0.1`.** Alpine's musl libc resolves `localhost` to `::1` (IPv6) first. Services typically bind only `0.0.0.0:PORT` (IPv4), so the healthcheck gets "Connection refused" on `::1` and reports `(unhealthy)` even though the service is externally functional. This is a silent false-negative — the container stays "Up" but shows unhealthy, accumulating thousands of consecutive failures. Seen in production: [lucos_arachne#91](https://github.com/lucas42/lucos_arachne/issues/91), [lucos_contacts#534](https://github.com/lucas42/lucos_contacts/issues/534).
- Correct form: `test: ["CMD-SHELL", "wget -qO- http://127.0.0.1:${PORT}/_info"]`
- The probe binary (`wget`, `curl`, …) must actually exist in the image — the healthcheck runs inside the container, not on the host.

## `FROM scratch` runtime images — CA bundle requirement

If the runtime stage uses `FROM scratch` (or a distroless variant that does **not** include a CA bundle), and the binary makes **any outbound HTTPS call**, the final build stage **MUST** copy the CA certificate bundle:

```dockerfile
COPY --from=builder /etc/ssl/certs/ca-certificates.crt /etc/ssl/certs/ca-certificates.crt
```

Without this, Go's TLS client has no trust roots and will reject every valid Let's Encrypt cert with `x509: certificate signed by unknown authority`. The failure is **latent** — it only fires when the outbound-HTTPS path is first exercised, and `/_info` stays green in the meantime because the check probe doesn't touch the outbound path.

If the binary uses `time.LoadLocation`, also copy:

```dockerfile
COPY --from=builder /usr/share/zoneinfo /usr/share/zoneinfo
```

**Also applies to:** any image used only to ship static assets (`FROM scratch` as an export/artifact stage) is exempt — this rule only applies when the runtime executable runs inside the scratch stage.

**Note:** `gcr.io/distroless/static-debian12` already ships a CA bundle and tzdata, so services using that base are covered without an explicit `COPY`. See `lucos_root` for an example.

Incident history: `lucos_aithne` 2026-06-12 — a deploy adding the first `contacts.Get()` call surfaced a latent missing-CA-bundle gap; ~1h55m admin-only degradation. Fixed in lucas42/lucos_aithne#107.

## Alpine DNS gotcha

Docker service names with underscores may fail DNS resolution in Alpine containers (musl libc — RFC non-compliant hostname rejection). Workaround: set `hostname:` with a hyphenated name in docker-compose and map it in SSH config / application config.

## Three-stage env-var wiring

Every new environment variable requires three steps. Missing any one causes silent failures in production:

1. **Code reads it** — the application reads the variable.
2. **Compose passes it through** — the variable is declared in `docker-compose.yml`'s `environment:` block so the container sees it.
3. **lucos_creds stores the value** — the actual value is stored in lucos_creds for the relevant environments.

Doing only stage 1 is the failure mode from the 2026-05-13 scheduled-jobs monitoring blackout: inside the container the value was empty, the fetcher logged `{no_scheme}` warnings once per minute, and all monitoring went dark for ~7h 20m.

Stage 2 is now audited by [`env-var-passthrough`](https://github.com/lucas42/lucos_repos/blob/main/docs/conventions.md#env-var-passthrough) (that entry also documents the `# lucos_repos: noenv MY_VAR` escape hatch for a variable that genuinely isn't a compose concern). **Stages 1→3 have no automated guard**, and the audit is a sweep, not a pre-merge gate — so before opening a PR that introduces a new env var: (a) confirm it's in the `environment:` block in docker-compose.yml, (b) confirm a value has been written to lucos_creds for `development` at minimum, (c) update `.env.example` if present.

**Beware empty-string defaults masking wiring failures.** A `getenv("X", "")` followed by an HTTP call fails quietly (e.g. `{no_scheme}` warnings) rather than crashing at startup. Prefer a startup crash over silent degradation when config is missing — quiet warnings delay detection.

## Reproducible builds — package installs must honour the lockfile

A Dockerfile step that re-resolves dependencies at build time (e.g. plain `RUN pipenv install` without `--deploy`, `npm install` without `ci`) silently ignores the committed lockfile. The build installs whatever the freshest matching version is *today*, regardless of what `Pipfile.lock`/`package-lock.json` pins — so the lockfile stops describing what's actually deployed, and reverting/pinning the dependency bump that "must have" caused a break can be a complete no-op if a same-day *unrelated* commit triggered the rebuild instead. Use the frozen/deploy install mode (`pipenv install --deploy`, `npm ci`) so the build fails loudly on a lock/manifest mismatch instead of silently drifting. See `docs/incidents/2026-08-17-backups-python-alpha-charset-normalizer.md` for the incident this was found in.

**Corollary for diagnosis:** don't reason about "what's deployed" from the commit log alone on a repo with this gap — read the lockfile and the installed package versions out of the actual running/built image.

## CI deploy failure does not mean production is unchanged

`docker compose up` recreates the container and only *then* waits on the healthcheck. If the healthcheck never passes, the deploy step reports failure — but the previous, working container is already gone. A red CircleCI deploy job therefore does not mean "nothing happened"; it can mean "the working container was just destroyed, and we're telling you by failing the build." Treat a red `deploy-avalon`/`deploy-xwing`/`deploy-salvare` job as itself a signal to check whether the target container is now down, not just as "the new version didn't ship."

## Live-restore: recovering missing built-in networks

When a host has `live-restore: true` in `daemon.json` and Docker's network database has been flushed (e.g. during a `fixed-cidr-v6` repair), the daemon restart will **not** recreate the built-in `bridge`/`host`/`none` networks if any containers are running. Docker emits:

```
there are running containers, updated network configuration will not take affect
```

and skips all network initialisation to protect live-restored workloads. Subsequent restarts hit the same wall — as long as containers are running, the built-ins won't come back.

### Diagnostic

```bash
docker network ls          # bridge/host/none absent = this failure mode
# Confirm with daemon logs (requires sudo):
sudo journalctl -u docker --since "5 minutes ago" | grep "take affect"
```

### Recovery sequence

1. Send a `plannedMaintenance` Loganne event before stopping anything.
2. `docker stop` all running containers — no sudo required.
3. `sudo systemctl restart docker` — with no running containers, Docker initialises fully and recreates `bridge`/`host`/`none`.
4. Retrigger CI redeploys for every service that was running. Each `docker compose up -d` recreates its declared user-defined network and reattaches its container. **Do not use `docker network create` manually here** — lucos compose files are deployed transiently via CI and are not present on the host after deploy, so there is no on-host source of truth for what to recreate (see [ADR-0008](https://github.com/lucas42/lucos/blob/main/docs/adr/0008-no-onhost-source-of-truth-for-compose-managed-state.md)). Where the config *is* in hand and CI is not an option, see [Recreating compose-managed resources by hand](#recreating-compose-managed-resources-by-hand) — a bare `docker network create` produces a network compose refuses to adopt.
5. Verify: `docker network ls` shows all built-ins + user-defined networks; `curl https://<domain>/_info` returns HTTP 200 for each service. See [`references/healthcheck-depth.md`](healthcheck-depth.md) for the full verifier-side checklist.

The planned brief outage (step 2) is the unavoidable cost of a clean restart. On lucos, where all compose files are CI-managed and CI deploys are fast, the downtime window is typically under 10 minutes.
