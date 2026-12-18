# GEO Microservice

A self-hostable **geocoding + routing gateway**: it bundles
[Photon](https://github.com/komoot/photon) (forward/reverse geocoding and
autocomplete) and [OSRM](https://project-osrm.org/) (address-to-address routing)
behind **one unified HTTP API**, built on PHP / Symfony / API Platform 4 and
served by [FrankenPHP](https://frankenphp.dev/).

You set **one knob — `REGION`** — and the stack downloads the Photon index and
builds the OSRM graph for that area automatically on first boot. No database, no
manual data import, no third-party API keys.

It exposes three things over a clean JSON API:

1. **Geocoding** — address → coordinates
2. **Autocomplete** — search-as-you-type, location-biased
3. **Routing** — route between two addresses (or coordinates), with geometry,
   distance and duration

---

## Quickstart

```bash
cp .env.dist .env.local      # optional: change REGION or other defaults
docker compose up            # first boot imports data — see "First boot" below
```

That's it. The default `REGION=de` brings up the whole stack for Germany. Once
the gateway is healthy:

```bash
curl 'http://localhost:8080/health'
open http://localhost:8080/docs        # interactive API reference
```

To enable Redis caching instead of the filesystem, set `ENABLE_REDIS=true` (see
[Configuration](#configuration)) and run `docker compose up` again — the bundled
`redis` service starts automatically.

> **Note on the bundled `API_KEY`.** The committed `.env` ships `API_KEY=1234`
> for local development, so every endpoint except `/health` requires the
> `X-API-Key` header. Send `-H 'X-API-Key: 1234'` with the curl examples below,
> or clear `API_KEY` to run the API open. The `.env.dist` template leaves it
> empty (open) by default.

---

## First boot, hardware & disk (read before deploying)

The first `docker compose up` does the slow, one-time data import. The `gateway`
deliberately **waits until both backends are healthy**, so the first start sits
for a while before serving — that is expected, not a hang. Watch progress with:

```bash
docker compose logs -f photon osrm-init
```

What happens: **Photon** downloads a *prebuilt* index for the region, and
**OSRM** (the one-shot `osrm-init` container) downloads the Geofabrik
`.osm.pbf` extract and then **builds** the routing graph (`osrm-extract` →
`osrm-partition` → `osrm-customize`). The OSRM build is the **RAM and CPU peak
of the whole stack** — and it is **one-time**. Size the box for that peak; once
the data volumes are populated the service runs comfortably on far less.

### Server sizing (default `REGION=de`, Germany)

| Resource | First boot (one-time build) | Steady-state serving |
|---|---|---|
| **RAM** | **~24 GB recommended.** The `osrm-init` build peaked at **~17 GB** for Germany; leave headroom — nothing sets a `mem_limit`, so the host must really have it. 16 GB is marginal. | ~2–4 GB (Photon JVM + OSRM graph + PHP/Caddy) |
| **CPU** | 2 cores minimum; `osrm-extract`/`osrm-partition` use all cores, so more cores shorten the (still lengthy) build. | 1–2 cores handle modest traffic |
| **Disk** | **~40 GB free.** Photon index (low tens of GB) + the OSRM `.osm.pbf` (kept after the build, ~1.5 GB for DE) + the built `.osrm*` graph (a few GB) + images. | grows only with the Redis cache, if enabled |

Only the **~17 GB RAM peak is measured**; the other figures are recommended
headroom — treat them as a floor, not a ceiling.

> **Reference build.** On a 14-core Apple Silicon host with 48 GB RAM, the
> Germany (`REGION=de`) first boot finished in **~30 minutes** (RAM peaked
> ~17 GB). The build is CPU- and I/O-bound; the GPU is **not** used by Photon or
> OSRM, so GPU core count is irrelevant. Expect longer on fewer/slower cores or
> a slower download link.

**Larger regions cost much more.** Small countries (AT, CH, BE, …) are lighter
than Germany; a continent (`europe`) or `planet` needs **far more — tens of GB
of RAM for the build and 100 GB+ of disk** — so provision a much bigger box and
expect a much longer first boot. See [the coverage rule](#the-coverage-rule-region-drives-both-backends)
for what each `REGION` pulls in.

The build is **skipped on every later boot** (the `osrm-init` container writes a
`.osrm-build-complete` marker), so a smaller steady-state box is fine once the
volumes exist. Changing `REGION` re-triggers the full peak — see the rebuild
note below.

**Serving and building are separate sizing problems.** Serving needs ~2–4 GB
RAM; only the one-time OSRM build peaks at ~17 GB for DE. A host below the
peak can serve a graph built elsewhere — see
[Building the OSRM graph on another machine](#building-the-osrm-graph-on-another-machine).

Both datasets are stored in named volumes (`photon_data`, `osrm_data`), so
**subsequent boots are fast** — the import is skipped. To rebuild for a new
`REGION`, remove the volumes first:

```bash
docker compose down
docker volume rm geo-microservice_photon_data geo-microservice_osrm_data
docker compose up
```

### ARM hosts (Apple Silicon, Hetzner CAX, …)

All images run natively on `arm64`: the pinned upstream tags
(`rtuszik/photon-docker:2.5.0`, `ghcr.io/project-osrm/osrm-backend:v26.11.0-debian`)
publish `amd64` and `arm64`, and the gateway image on GHCR is built for both by
`.github/workflows/release.yml`. When bumping a tag, check it still has `arm64`:

```bash
docker buildx imagetools inspect rtuszik/photon-docker:2.5.0
docker buildx imagetools inspect ghcr.io/project-osrm/osrm-backend:v26.11.0-debian
```

The OSRM tag must be the same in `osrm-init` and `osrm` (in every compose file):
a graph only loads in the OSRM version that built it. Bumping the tag means
rebuilding `osrm_data`.

### Photon download mirror

The `rtuszik/photon-docker` image defaults its index download to a community
mirror. For production, point it at the official GraphHopper server or a dump
you host yourself (set `BASE_URL` on the `photon` service in `compose.yaml`).

---

## Self-hosting from images

`compose.selfhost.yaml` runs the stack from published images only: no checkout
needed on the server, no build, no host ports, no bind mounts for the serving
services. The gateway image is `ghcr.io/lucasboerner/geo-microservice:${IMAGE_TAG}`
(`linux/amd64` + `linux/arm64`; tags `latest` from `main`, `sha-<short>`, and the
semver of `v*` git tags).

On the server you need `compose.selfhost.yaml` (plus `compose.traefik.yaml` if
you use Traefik) and a `.env` made from `.env.dist`. Set at least:

- `APP_SECRET` — required; generate with `openssl rand -hex 16`.
- `IMAGE_TAG` — pin a released version in production instead of `latest`.
- `REGION`, `API_KEY`, `CORS_ALLOW_ORIGIN`, … as in [Configuration](#configuration).
- Keep the `COMPOSE_PROFILES=${ENABLE_REDIS:-false}` line from `.env.dist`.

```bash
docker compose -f compose.selfhost.yaml up -d
```

The file publishes **no port**: put a reverse proxy in front (see
[Behind Traefik](#behind-traefik)) or add your own override with a `ports:`
entry for `gateway`. The app settings are passed to the gateway explicitly,
because the prod image otherwise falls back to the committed dev `.env` baked
into it (e.g. `API_KEY=1234`).

**OSRM graph.** The serving path never builds the graph. `osrm` serves whatever
`osrm_data` holds and refuses to start (clear log line, restart loop) until the
volume contains a finished graph (the `.osrm-build-complete` marker). Fill it in
one of two ways:

- **Build in place** — needs the build RAM (~17 GB for DE) and `osrm/build.sh`
  next to the compose file (the only repo file this needs; the bind mount fails
  if it is missing). `osrm-init` sits in the `osrm-build` profile, so it only runs
  when asked for:

  ```bash
  docker compose -f compose.selfhost.yaml run --rm osrm-init
  docker compose -f compose.selfhost.yaml up -d
  ```

- **Import** a graph built on a bigger machine — see below.

Photon downloads its prebuilt index on first boot as usual; it needs no build.

### Behind Traefik

`compose.traefik.yaml` is an overlay on `compose.selfhost.yaml` for a Traefik
(v2/v3) that discovers containers via Docker labels:

```bash
docker compose -f compose.selfhost.yaml -f compose.traefik.yaml up -d
```

What it adds to `gateway` only (photon, osrm and redis stay internal):

- joins the external Docker network `${TRAEFIK_NETWORK:-traefik}` in addition to
  the stack's default network; the network must already exist;
- Caddy serves plain HTTP on `:80` with `auto_https off` — TLS is Traefik's job;
- `SYMFONY_TRUSTED_PROXIES=PRIVATE_SUBNETS` plus `X-Forwarded-*` headers, so the
  app sees the client's `https` scheme, host and IP;
- labels: router rule ``Host(`${GEO_DOMAIN}`)``, entrypoint
  `${TRAEFIK_ENTRYPOINT:-websecure}`, cert resolver
  `${TRAEFIK_CERTRESOLVER:-letsencrypt}`, service port `80`.

`GEO_DOMAIN` is required; the `TRAEFIK_*` variables must match your Traefik's
static configuration. The router and service are named `geo`; rename them in the
overlay if that name is already taken on your Traefik.

### Building the OSRM graph on another machine

The graph build peaks far above what serving needs (~17 GB RAM for DE vs.
~2–4 GB to serve), so a small server can serve a graph built on a bigger
machine. Rules:

- Same OSRM image tag on both sides (`v26.11.0-debian`) — graphs are not portable
  across OSRM versions.
- Same `REGION`, `GEOFABRIK_URL` and `OSRM_PROFILE` as the server's `.env`.
- Build on the same CPU architecture as the server (e.g. Apple Silicon → `arm64`
  server). OSRM does not promise its graph files are portable across
  architectures.

**1. Build** on the big machine, in a checkout of this repo (the dev
`compose.yaml` uses the same pinned tag):

```bash
REGION=de docker compose run --rm osrm-init
```

**2. Export** the `osrm_data` volume through a throwaway container (the pinned
OSRM image has `tar`). The source `.osm.pbf` is not needed to serve, so it is
dropped; the `.osrm-build-complete` marker must stay — `osrm` refuses to start
without it. The volume is `<compose project>_osrm_data`; the project name is the
directory name unless set with `-p` / `COMPOSE_PROJECT_NAME` (`docker volume ls`
shows it):

```bash
OSRM_IMAGE=ghcr.io/project-osrm/osrm-backend:v26.11.0-debian
docker run --rm -v geo-microservice_osrm_data:/data:ro -v "$PWD":/backup "$OSRM_IMAGE" \
  tar -C /data --exclude=region.osm.pbf -czf /backup/osrm_data.tar.gz .
tar -tzf osrm_data.tar.gz | grep -F .osrm-build-complete   # marker must be listed
```

**3. Copy** it to the server, e.g. `scp osrm_data.tar.gz <user>@<server>:<stack-dir>/`.

**4. Import** on the server, in the directory holding `compose.selfhost.yaml`.
`create` makes the volume under the stack's project name without starting
anything; import into an **empty** volume (to replace a graph, `docker compose
… down` and `docker volume rm <project>_osrm_data` first):

```bash
OSRM_IMAGE=ghcr.io/project-osrm/osrm-backend:v26.11.0-debian
docker compose -f compose.selfhost.yaml create osrm
docker volume ls --filter name=osrm_data                     # -> <project>_osrm_data
docker run --rm -v <project>_osrm_data:/data -v "$PWD":/backup:ro "$OSRM_IMAGE" \
  tar -C /data -xzf /backup/osrm_data.tar.gz
docker compose -f compose.selfhost.yaml up -d                # add -f compose.traefik.yaml if used
```

---

## The coverage rule (`REGION` drives both backends)

`REGION` selects **two** things from one value: the Photon prebuilt index *and*
the Geofabrik extract that the OSRM graph is built from (mapped in
`osrm/build.sh`). They are tied together on purpose, because of:

> **OSRM coverage must be ⊇ Photon coverage.** The routing graph has to cover **at
> least** the same area as the geocoder. Otherwise an address can be geocoded but
> not routed — Photon finds a city that OSRM's graph doesn't contain. **Never
> point OSRM at a smaller extract than Photon.** (OSRM larger than Photon is
> wasteful but safe.)

With a single `REGION`, both backends are built for the same country, so they
match by construction. If you set `GEOFABRIK_URL` to override the OSRM extract
for a region not in the built-in map, make sure that extract still covers at
least the Photon area.

Built-in `REGION` map (extend in `osrm/build.sh`):

| `REGION`           | Photon region | Geofabrik extract    |
|--------------------|---------------|----------------------|
| `de` / `germany`   | `de`          | `europe/germany`     |
| `at` / `austria`   | `at`          | `europe/austria`     |
| `fr` / `france`    | `fr`          | `europe/france`      |
| `nl` / `netherlands` | `nl`        | `europe/netherlands` |
| `es` / `spain`     | `es`          | `europe/spain`       |
| `it` / `italy`     | `it`          | `europe/italy`       |
| `ch` / `switzerland` | `ch`        | `europe/switzerland` |
| `be` / `belgium`   | `be`          | `europe/belgium`     |
| `pl` / `poland`    | `pl`          | `europe/poland`      |
| `europe`           | `europe`      | `europe`             |

For any other region, set both a Photon-supported `REGION` value and a matching
`GEOFABRIK_URL`.

---

## Configuration

Everything has a working default — `REGION=de docker compose up` runs with no
extra config. Set values in `.env.local` (or `.env`). See `.env.dist` for the
annotated template.

| Variable            | Default                | Purpose                                                                                  |
|---------------------|------------------------|------------------------------------------------------------------------------------------|
| `REGION`            | `de`                   | **The one knob.** Selects the Photon index and the OSRM graph (see the coverage rule).   |
| `DEFAULT_LANG`      | `de`                   | Default result language (Photon `lang`).                                                 |
| `OSRM_PROFILE`      | `car`                  | OSRM routing profile: `car`, `bicycle` or `foot`. Changing it needs a graph rebuild.     |
| `GEOFABRIK_URL`     | *(unset)*              | Override the auto-derived `.osm.pbf` extract URL for a region not in the built-in map.   |
| `CACHE_TTL`         | `86400`                | Cache lifetime in seconds for geocoding and routing lookups.                             |
| `ENABLE_REDIS`      | `false`                | **The only Redis knob.** `true` starts the bundled `redis` service and caches there; otherwise a filesystem cache is used (no extra service). |
| `API_KEY`           | *(unset)*              | If set, every request except `/health` must send it via `X-API-Key`. Empty = open.       |
| `CORS_ALLOW_ORIGIN` | `*`                    | CORS origin(s) allowed for browser autocomplete.                                         |
| `FRANKENPHP_WORKERS` | `32`                  | PHP workers in the gateway = max. requests in flight. Each one waits on Photon/OSRM, so raise this (not CPUs) for throughput. A few MB RAM each. |
| `FRANKENPHP_MAX_WAIT_TIME` | `10s`           | Reject a request that waited this long for a free worker, instead of queueing until the client times out. |
| `PHOTON_URL`        | `http://photon:2322`   | Internal Photon URL. Set automatically under Compose; only change for bare-metal setups. |
| `OSRM_URL`          | `http://osrm:5000`     | Internal OSRM URL. Set automatically under Compose; only change for bare-metal setups.   |

Only for [`compose.selfhost.yaml`](#self-hosting-from-images) / [`compose.traefik.yaml`](#behind-traefik):

| Variable               | Default       | Purpose                                                                                 |
|------------------------|---------------|-----------------------------------------------------------------------------------------|
| `APP_SECRET`           | *(required)*  | Symfony secret for the prod image. `openssl rand -hex 16`.                              |
| `IMAGE_TAG`            | `latest`      | Gateway image tag on GHCR (`latest`, a release version, `sha-<short>`). Pin in production. |
| `GEO_DOMAIN`           | *(required)*  | Traefik only: host name of the router rule ``Host(`…`)``.                              |
| `TRAEFIK_NETWORK`      | `traefik`     | Traefik only: external Docker network shared with Traefik.                              |
| `TRAEFIK_ENTRYPOINT`   | `websecure`   | Traefik only: entrypoint the router listens on.                                         |
| `TRAEFIK_CERTRESOLVER` | `letsencrypt` | Traefik only: certificate resolver for the router's TLS.                                |

`COMPOSE_PROFILES` in `.env` is **plumbing** that maps `ENABLE_REDIS` onto a
Compose profile — leave it as-is; toggle Redis via `ENABLE_REDIS`.

---

## API reference

Base URL: `http://localhost:8080`. Add `-H 'Accept: application/json'` for plain
JSON (otherwise API Platform negotiates JSON:API / JSON-LD). If `API_KEY` is set,
add `-H 'X-API-Key: <key>'` (the bundled dev value is `1234`). The interactive
reference with every parameter lives at **`/docs`**.

> **Parameter naming.** The search term for `/geocode` and `/autocomplete` is
> **`query`** (not `q`). The build spec's `?q=` examples are aspirational; the
> implementation uses `?query=`, which is what the examples below and the smoke
> test use.

### `GET /geocode` — address → coordinates

| Param   | Required | Default | Notes                  |
|---------|----------|---------|------------------------|
| `query` | yes      | —       | Address or place name. |
| `limit` | no       | `5`     | Max results.           |
| `lang`  | no       | `DEFAULT_LANG` | Result language. |

```bash
curl -G 'http://localhost:8080/geocode' \
  -H 'Accept: application/json' -H 'X-API-Key: 1234' \
  --data-urlencode 'query=Webergasse 1 Dresden'
```

```json
[
  {
    "label": "Webergasse 1, 01067 Dresden, Germany",
    "lat": 51.0578,
    "lon": 13.7237,
    "street": "Webergasse",
    "houseNumber": "1",
    "postCode": "01067",
    "city": "Dresden",
    "countryCode": "DE"
  }
]
```

### `GET /autocomplete` — search-as-you-type, location-biased

| Param   | Required | Default | Notes                              |
|---------|----------|---------|------------------------------------|
| `query` | yes      | —       | Partial address or place name.     |
| `lat`   | no       | —       | Latitude to bias results towards.  |
| `lon`   | no       | —       | Longitude to bias results towards. |
| `limit` | no       | `8`     | Max results.                       |
| `lang`  | no       | `DEFAULT_LANG` | Result language.            |

```bash
curl -G 'http://localhost:8080/autocomplete' \
  -H 'Accept: application/json' -H 'X-API-Key: 1234' \
  --data-urlencode 'query=Marschner' \
  --data-urlencode 'lat=51.05' --data-urlencode 'lon=13.74'
```

Returns the same `Place` shape as `/geocode`.

### `GET /reverse` — coordinates → address

| Param  | Required | Default | Notes               |
|--------|----------|---------|---------------------|
| `lat`  | yes      | —       | Latitude.           |
| `lon`  | yes      | —       | Longitude.          |
| `lang` | no       | `DEFAULT_LANG` | Result language. |

```bash
curl -G 'http://localhost:8080/reverse' \
  -H 'Accept: application/json' -H 'X-API-Key: 1234' \
  --data-urlencode 'lat=51.0504' --data-urlencode 'lon=13.7373'
```

Returns a single `Place`.

### `GET /route` — A → B route

`from` and `to` each accept either an address (geocoded to its best match) or a
`"lat,lon"` coordinate pair.

| Param  | Required | Default | Notes                                       |
|--------|----------|---------|---------------------------------------------|
| `from` | yes      | —       | Origin: address or `lat,lon`.               |
| `to`   | yes      | —       | Destination: address or `lat,lon`.          |
| `lang` | no       | `DEFAULT_LANG` | Language used when geocoding addresses. |

```bash
# by address
curl -G 'http://localhost:8080/route' \
  -H 'Accept: application/json' -H 'X-API-Key: 1234' \
  --data-urlencode 'from=Webergasse 1 Dresden' \
  --data-urlencode 'to=Peschelstr 33 Dresden'

# by coordinates
curl -G 'http://localhost:8080/route' \
  -H 'Accept: application/json' -H 'X-API-Key: 1234' \
  --data-urlencode 'from=51.05,13.74' \
  --data-urlencode 'to=51.06,13.75'
```

```json
{
  "from": { "lat": 51.0578, "lon": 13.7237 },
  "to":   { "lat": 51.0719, "lon": 13.7869 },
  "distanceInMeters": 5421.3,
  "durationInSeconds": 612.7,
  "geometry": { "type": "LineString", "coordinates": [ [13.7237, 51.0578], "…" ] }
}
```

### `GET /health` — readiness

Returns `200` only when **both** upstreams are reachable, `503` otherwise. Not
protected by `API_KEY`.

```bash
curl 'http://localhost:8080/health'
# {"status":"ok","photon":true,"osrm":true}
```

### `GET /docs` — interactive API reference

OpenAPI-backed interactive docs (Scalar), listing every endpoint with its query
parameters.

### Error shape

Errors use API Platform's RFC 7807 problem responses: `400` for missing
parameters, `422` when an address can't be geocoded, `502` when an upstream
fails.

---

## Smoke test

With the stack running, check the three core endpoints end-to-end:

```bash
make smoke                 # against http://localhost:8080
make smoke API_KEY=1234    # if the deployment requires an API key
BASE_URL=http://host:8080 API_KEY=secret make smoke
```

It exits non-zero if `/health`, `/geocode` or `/route` is down or returns the
wrong shape. The script is `bin/smoke.sh`.

---

## Architecture

- **Stateless proxy — no database, no ORM.** API Platform resources are plain
  DTOs (`src/ApiResource/`) served by custom state providers (`src/State/`) that
  call Photon/OSRM via Symfony HttpClient. The gateway boots with zero DB.
- **lon/lat ordering** (Photon returns `[lon,lat]`; OSRM URLs are `lon,lat`) is
  encapsulated in the clients, not leaked to responses.
- **Caching** wraps the Photon and OSRM clients (`src/Cache/`, `src/Client/`):
  filesystem by default, Redis when `ENABLE_REDIS=true`.
- **Data import lives in `osrm/build.sh`** (idempotent), never in PHP.

Services: `gateway` (this app), `photon`, `osrm` (+ one-shot `osrm-init`), and an
optional `redis`. Compose files:

- `compose.yaml` (+ `compose.override.yaml`, auto-loaded) — local development, builds the gateway and the OSRM graph.
- `compose.prod.yaml` — overlay on `compose.yaml` that builds the prod image locally.
- `compose.selfhost.yaml` — production from published images, no build, no ports ([Self-hosting](#self-hosting-from-images)).
- `compose.traefik.yaml` — overlay on `compose.selfhost.yaml` for Traefik ([Behind Traefik](#behind-traefik)).

---

## License

[MIT](LICENSE) © 2026 Lucas Börner.
