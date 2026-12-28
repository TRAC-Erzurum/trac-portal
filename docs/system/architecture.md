# Architecture

Components, repositories, and the production runtime topology of the TRAC Portal program.

## Components

| Component | Repo | Stack | Role |
|-----------|------|-------|------|
| API | `trac-portal-api` (submodule) | Node 20, NestJS 11, TypeORM, PostgreSQL | REST API under `/api`, auth (JWT cookie, Google OAuth), OIDC provider at `/api/oidc`, uploads under `/uploads` |
| UI | `trac-portal-ui` (submodule) | Node 20 (build), Vue 3, Vite, shadcn-vue, Tailwind, vue-i18n, Pinia | Single-page web app, served by nginx in its container |
| MMDVM link | `mmdvm-link` (submodule) | Python 3.11+, MQTT | Proof of concept: server and Pi-Star client for MMDVM link traffic. Not part of the web runtime below |
| Root | `trac-portal` | Docker Compose, shell scripts | Issues, production compose file, deployment helper scripts, docs |

Each submodule is its own GitHub repository. Each one's CI builds a Docker image and pushes it to GHCR.

## Runtime topology (production)

Defined in the root `docker-compose.yml`.

- **`api` container** (`trac-portal-api`, image `ghcr.io/trac-erzurum/trac-portal-api:${API_TAG}`).
  - Networks: `internal` (shared with `ui`) and external `data` (PostgreSQL).
  - Listens on `PORT` (default 8000). It is not published through Traefik; the UI container's nginx proxies `/api/` and `/uploads/` to `http://api:8000`.
  - Healthcheck: `wget` against `http://localhost:8000/api/health`, every 10 s, 5 s timeout, 5 retries, 40 s start period.
  - Memory limit: 768 MB.
  - Host volumes: `/opt/stacks/trac-portal/volumes/uploads` mapped to `/app/uploads`, and `/opt/stacks/trac-portal/volumes/backups` mapped to `/app/backup`.
  - `extra_hosts`: `afet.yerlisu.com:host-gateway` (see below).
- **`ui` container** (`trac-portal-ui`, image `ghcr.io/trac-erzurum/trac-portal-ui:${UI_TAG}`).
  - Networks: `internal` and external `edge` (Traefik).
  - Starts only after `api` reports healthy (`depends_on: condition: service_healthy`).
  - Healthcheck: `wget` against `http://127.0.0.1:80/`, every 30 s.
  - Memory limit: 512 MB.
  - Traefik labels: router `trac` matches `Host(${DOMAIN})` on entrypoint `websecure`, service port 80, network `edge`.
- **Traefik** runs on the host and terminates TLS for `DOMAIN`. It is not defined in this repo; it is external and shared with other services on the same host. The `edge` network is external and must exist.
- **PostgreSQL** runs on the host as a shared service, reachable on the external `data` network. It is not defined in this repo. `DB_HOST` points at it.
- Both services use `restart: unless-stopped`.

Request path in production: browser → Traefik (TLS, `DOMAIN`) → `ui` nginx → `/api/*` and `/uploads/*` proxied to `api:8000` → PostgreSQL over `data`.

## Client IP and proxy hops

Production traffic reaches the API through three proxy hops: Cloudflare → Traefik → UI nginx → API. Cloudflare's ranges are trusted by Traefik on the server (outside this repo), so Traefik keeps Cloudflare's `X-Forwarded-For` and appends its own address. nginx appends Traefik's address and is the API's socket peer.

- The API sets Express `trust proxy` to exactly `3`, the number of hops above (issue #199, D206).
- The client IP is read only from `req.ip`. Do not read `CF-Connecting-IP`, `X-Real-IP`, or the leftmost `X-Forwarded-For` entry; a client can set those.
- The number must change if a proxy is added to or removed from the path. Too few hops makes every visitor appear as a proxy address (which also collapses per-IP throttling and the audit IP). Too many lets a client choose its own IP.

## Outbound APRS-IS connection

The API holds one outbound, receive-only TCP connection to the APRS-IS network. Source of truth: issue [TRAC-Erzurum/trac-portal#211](https://github.com/TRAC-Erzurum/trac-portal/issues/211) (D237–D249). The contract is in [contracts.md](contracts.md#aprs).

- **Where it runs:** inside the `api` container, as a TCP client (`node:net`) to `rotate.aprs2.net:14580`. There is no new container and no environment variable.
- **When it runs:** only when a super admin has set the login call sign (and SSID) in `/admin/aprs`, and at least one eligible user has consented. Eligible here means a linked operator with a verified call sign who is volunteer or above. While the login call sign is empty, nothing connects, and users see no notice.
- **Login line:** `user <CALL[-SSID]> pass -1 vers trac-portal 1.0 filter b/CALL1*/CALL2*`. `pass -1` makes the connection receive-only. The filter has one `CALL*` entry per consenting eligible user, whether or not they have devices.
- **Extra connections:** a login line is at most 512 bytes, including CRLF. When the next entry does not fit, another connection opens with the same call and SSID `L1`, `L2`, and so on, skipping the configured SSID.
- **Filter upkeep:** the filter is recomputed at startup, when a consent or the settings change (debounced 10 s), and every 5 minutes. Only connections whose login line changed reconnect. A user who stops being eligible is removed from the filter at the periodic recheck. Nothing is deleted: devices stay, and positions age out.
- **Liveness:** reconnect after 90 s without any line, including `#` comments. Back off from 5 s to 5 min, with jitter; the backoff resets once a connection has stayed up for 60 s.
- **Accepted traffic:** a packet is stored only if its source is exactly `CALL` or `CALL-SSID` of a user in the filter. Everything else is dropped, including longer calls matched by the wildcard. Objects, items and third-party packets are ignored. The first packet from a new SSID creates its device. No device is created without a consent row.
- **Storage:** at most one position per device every 30 s. If the device moved less than 25 m, at most one every 10 min. `lastHeardAt` updates on every accepted packet.
- **Retention:** a daily cron (03:45 `Europe/Istanbul`) deletes positions older than 90 days, and clears the `last*` fields of devices not heard for 90 days.
- **Logging:** raw packets and positions are not logged.

## Images and versions

- Images come from GHCR. Tags `v0.x.y` trigger image builds in each submodule's CI.
- Production uses the tags pinned in the server's `.env` (`UI_TAG`, `API_TAG`). Version changes are made by product owners during manual deployment.
- `update.sh` and `build.sh` run on the server from the deployment directory (the one containing `docker-compose.yml`). They are not part of the application runtime.

## The afet.yerlisu.com host mapping

The API's `extra_hosts` entry maps `afet.yerlisu.com` to `host-gateway`. Observation sharing posts to the Afet Haberleşme Portalı, which runs on the same host behind the same Traefik. Requests that go out through Cloudflare receive a bot-challenge 403 for server-originated traffic. Resolving the name to the host sends them straight to Traefik. TLS remains valid because Traefik holds the same certificate. Do not remove this entry without checking the observation-sharing feature.

## Local development

Local development runs the API and UI separately, outside Docker. Each submodule's README describes its setup. The UI dev server proxies `/api` to `http://127.0.0.1:8000`. The root `docker-compose.yml` is production-only; it expects the external `edge` and `data` networks.
