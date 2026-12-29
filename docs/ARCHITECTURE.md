# System architecture (as built)

The current shape of the whole system: which services exist, what each owns, how they talk to each other,
and the conventions every repo follows. **Keep it true:** when a change alters anything here, update this file
in the same task (and add a row to the change log in `PLAN.md`). Plans and phases live in `PLAN.md`.

Last updated: 2026-12-29 (`send` live: history write, ✓ = `result`; frame limit 520 KiB, §5.2, §5.6).

---

## 1. Repositories (GitHub org `jzviagin-chat-app`, all public)

| Repo | What | Status |
|---|---|---|
| `chat-infra` | Terraform (Oracle Cloud), Kubernetes manifests (`k8s/`, deployed by Argo CD), hand-run jobs (`manual/`), **all system docs (`docs/`)**, the shared Claude Code workflow plugin (`plugins/chat-workflow/`) | live |
| `auth-service` | Phone + SMS-code signup/login, devices, tokens. Python 3.14 / async FastAPI / Postgres | live: sign-up/login (`otp/request`, `otp/verify`, `register`), sessions (`token/refresh`, `logout`, `devices`), `jwks.json`; device lists for chat-service (`devices:<user_id>`, internal endpoint) and the sign-out push (phase 9 step 1); internal user check `GET /internal/users/{user_id}` (phase 9 step 3); traces and metrics |
| `chat-service` | WebSocket messaging, same stack as auth-service | gateway live (phase 9 step 2): `/ws` with token check, registry and holder channel, sign-outs, renewal/expiry, limits, Redis outage mode, local revoked list; chat module: `create_conversation` live (phase 9 step 4), `send` live (phase 9 step 5: history write, ✓ = `result`; fan-out and `deliver` still to come); traces and metrics |
| `mobile-app` | The phone app (Expo / React Native + TypeScript). The real app's foundation; first feature: login | login and session (phase 8 steps 2–3): SMS code sign-in and registration against auth-service, signed in across restarts with token refresh, the devices list (remove other devices), sign-out; a W3C traceparent on every auth-service call (phase 8 step 4); CI. Expo SDK 58, Expo Router, MobX + TanStack Query |

`main` is protected everywhere: changes arrive only through pull requests, admins included.

## 2. Runtime topology

```
                         internet
                            │ 443 (80 redirects)
          jzviagin-chat-app.158-178-250-154.sslip.io  (Let's Encrypt via cert-manager)
                            │
┌───────────────────────────▼───────────────────────────┐
│ lb node     k3s control plane, HAProxy ingress (leastconn), Argo CD, cert-manager,
│             Sealed Secrets controller, Redis (namespace default)
└──────┬───────────────────────────────────────┬────────┘
       │ /auth/*  → Service auth:8000           │ /*  (incl. WebSocket /ws) → Service chat:8000
┌──────▼──────────────┐  ┌──────────────────────▼─┐
│ worker ×2           │  │  auth pods (2), chat pods (2) — stateless, spread over both workers
└──────┬──────────────┘  └──────────┬─────────────┘
       │ Postgres                    │ Cassandra, Redis
┌──────▼─────────────────────────────▼──────────────────┐
│ ops node   Postgres 17 (ns database), Cassandra 5.0.9 (ns chat-db),
│            Loki, Tempo, Prometheus, Grafana, Alloy (ns observability)
└───────────────────────────────────────────────────────┘
        Oracle Object Storage (S3 API): chat-logs, chat-traces, chat-backups
```

Rate limiting at the edge: HAProxy allows 200 requests per 10 s per client IP on every route (`k8s/ingress.yaml`),
then answers `429`. Deliberately generous (carrier-grade NAT); stricter, business-specific limits live in the services.

Access logs: HAProxy writes one line per request to its stdout (`syslog-server` in the HelmChart's
`controller.config`, in both places, see below), capturing the request's `traceparent` header
(`haproxy.org/request-capture` in `k8s/ingress.yaml`). Alloy ships them to Loki (`{namespace="haproxy-controller"}`),
so a trace id also finds requests HAProxy answered itself (`429`, `503`).

Client IPs: the HAProxy ingress Service uses `externalTrafficPolicy: Local`, so HAProxy sees the real client IP
and passes it to the apps in `X-Forwarded-For` (apps run uvicorn with `--proxy-headers`). Note: HAProxy is installed
by k3s from `/var/lib/rancher/k3s/server/manifests/haproxy-ingress.yaml` on the lb VM (written by cloud-init from
`terraform/cloud-init/haproxy-ingress.yaml`); changes must be made in both places (Terraform ignores user-data changes).

Oracle Cloud, Pay As You Go account (since 2026-12-03): a paid tenancy gets the first 3,000 OCPU-hours and
18,000 GB-hours of Ampere A1 free per month (OCI price list), so 4 ARM VMs (1 OCPU / 6 GB / 50 GB each) = the
whole free allowance. Node labels: `role=lb`, `role=worker`, `role=ops`. Rule: **stateless app pods on workers,
stateful things on `ops` (databases) or `lb` (Redis)**. A free (unpaid) tenancy gets only 2 OCPU / 12 GB: then
2 VMs (see `PLAN.md` change log, 2026-12-03).

## 3. Services

### auth-service (`/auth/*`)
- Owns: users, devices, SMS codes, refresh tokens, signing keys. Database `auth` on Postgres (user `auth`).
- Planned API: `POST /auth/otp/request`, `POST /auth/otp/verify`, `POST /auth/token/refresh`,
  `POST /auth/logout`, `GET/DELETE /auth/devices`, `GET /auth/.well-known/jwks.json`.
  Live today: `GET /healthz`, `GET /auth/healthz`, `POST /auth/otp/request`,
  `POST /auth/otp/verify` (platform `ios`/`android` only), `POST /auth/register`, `POST /auth/token/refresh`,
  `POST /auth/logout`, `GET /auth/devices`, `DELETE /auth/devices/{id}`, `GET /auth/.well-known/jwks.json`,
  and, cluster-internal only (not routed by the ingress), `GET /internal/users/{user_id}/devices` and
  `GET /internal/users/{user_id}` (§5.4).
- Gets `DATABASE_URL` from Secret `auth-db`, `OTP_PEPPER` from Secret `auth-otp` (HMAC key for SMS codes),
  `GLOBALSMS_API_KEY` from Secret `auth-sms`, `JWT_PRIVATE_KEY` from Secret `auth-jwt`, `SMS_PROVIDER=globalsms` and
  `REDIS_URL=redis://redis:6379/1` (rate limits),
  `SHARED_REDIS_URL=redis://redis:6379/2` (revoked devices, device lists, sign-out push),
  `INTERNAL_API_TOKENS` from Secret `internal-api` (passwords accepted on `/internal/*`). `REDIS_URL`,
  `SHARED_REDIS_URL` and `INTERNAL_API_TOKENS` are required: auth-service refuses to start without them.
  `OTEL_EXPORTER_OTLP_ENDPOINT=http://alloy.observability.svc:4317` (traces). Migrations: Alembic, run by the `migrate` init container in
  `k8s/auth.yaml` (same image as the app) before the app starts, on every pod start (`DATABASE.md`).
- External dependency: **Global SMS** (Israeli SMS provider, prepaid) sends the login codes, via
  `https://sapi.itnewsletter.co.il` (the `sapi` host has no IP allow-list: the API key alone authorizes sending).
  Host, sender name and daily cap are defaults in the auth-service code (`GLOBALSMS_*` env vars override them).

### chat-service (`/`, WebSocket `/ws`)
- Owns: inboxes, chat lists, conversation members, message history. Keyspace `chat` on Cassandra
  (user `chat_app`). Uses Redis db 2 for the connection registry and the holder channels (§5.3).
- Today: the gateway (`/ws`, §5.2) and, in the chat module, `create_conversation` and `send` (§5.6; `send` writes
  the history and answers ✓; fan-out and `deliver` still to come). Requirements and schema: `chat-service/docs/GATEWAY.md` (frames, close codes, envelope, Redis
  messages) and `chat-service/docs/CHAT.md` (chat module). The messaging design is in `PLAN.md` section 4.
- Health: `/livez` (startup and liveness probes) answers 200 once the app has started and never depends on Redis or
  Cassandra afterwards, so an outage doesn't restart the pods. `/healthz` (readiness probe, 3 misses = 15 s) is 503
  whenever chat is unavailable, so the Service sends new connections only to pods that can serve them.
- Env (`k8s/chat.yaml`): `POD_NAME` (= the gateway id), `SHARED_REDIS_URL=redis://redis:6379/2` (required),
  `CASSANDRA_USERNAME` / `CASSANDRA_PASSWORD` (Secret `chat-db`), `INTERNAL_API_TOKEN` (required: Secret
  `internal-api`, key `CHAT_SENDS`; sent to auth's internal API, §5.4), `OTEL_EXPORTER_OTLP_ENDPOINT`. Defaults
  in the code: `CASSANDRA_HOSTS` / `CASSANDRA_PORT` / `CASSANDRA_KEYSPACE` (§4), `AUTH_INTERNAL_URL`
  (`http://auth:8000`) and `JWKS_URL` (the in-cluster auth Service). Metrics on port 9100
  (`METRICS_PORT`), never on 8000 (the ingress routes `/` to 8000, so everything there is public).
- Startup: waits up to 60 s for Redis (NetworkPolicy delay), then reads every `revoked:device:*` key (the local
  revoked list, §5.1) before it accepts sockets: up to ~2 min, so the startup probe allows 150 s.
  Cassandra is connected in the background and retried until it works: it never blocks startup.

## 4. Data ownership — each service owns its stores; no service reads another's

| Store | Address in the cluster | Owner | Contents |
|---|---|---|---|
| Postgres 17 | `postgres.database.svc.cluster.local:5432`, db `auth` | auth-service | live: `users`, `devices` (+ `role` `primary`/`linked`, one active primary per user by a partial unique index: migration 0004), `otp_challenges` (+ registration-token columns: 0003), `sms_daily_usage` (0002), `refresh_tokens` (migration 0005), `device_cache_dirty` (users whose device-list cache must be rewritten, §5.4; migration 0006); later `device_links` |
| Cassandra 5.0.9 | `cassandra.chat-db.svc.cluster.local:9042`, keyspace `chat` | chat-service | `inbox_by_device`, `message_history`, `conversations`, `user_conversations`, `conversation_members` |
| Redis 7.4 | `redis://redis:6379` (namespace default): db `0` chat, `1` auth, `2` shared between services | auth-service (db 1), shared (db 2: auth-service and chat-service); db 0 unused since the gateway | only rebuildable state: auth's per-phone / per-IP rate-limit counters (keys `auth:rl:…`); db 2: revoked devices (`revoked:device:<id>`), device lists (`devices:<user_id>`, §5.4), registry and holder channels (§5.3) |
| Object storage | `https://axmmbljjebqv.compat.objectstorage.il-jerusalem-1.oraclecloud.com` | infra | `chat-logs` (Loki), `chat-traces` (Tempo), `chat-backups` (`postgres/`, `cassandra/`); later media |

Network rules: Redis accepts only pods `app=chat` and `app=auth`. Postgres accepts only pods `app=auth`
(namespace default) and pods in `database`;
Cassandra accepts only `app=chat` and pods in `chat-db`. Details: `DATABASE.md`, `CASSANDRA.md`.

## 5. Contracts between services

These are the interfaces other repos depend on. Changing one = a breaking change: update this section,
keep the old behaviour working until every consumer is updated.

### 5.1 Identity and tokens (auth-service → everyone)
- **IDs:** users and devices have **UUIDv7** ids (strings in JSON).
- **Devices (WhatsApp model):** one **primary** device per user (a phone, logged in by SMS; a new SMS login
  revokes the old primary) and, later, up to 4 **linked** devices added by QR from the primary. Every device has
  its own `did`; a revoked device's tokens stop working as described under Revocation. Details: `PLAN.md` section 6.
- **Access token:** JWT signed **EdDSA (Ed25519)**, valid **15 minutes**, sent as `Authorization: Bearer <token>`.
  Header has `kid` = the RFC 7638 thumbprint of the Ed25519 public key.
  Claims: `iss="auth-service"`, `sub=<user_id>`, `did=<device_id>`, `iat`, `exp`, `jti`.
- **Public keys (live):** `GET /auth/.well-known/jwks.json` (in the cluster: `http://auth:8000/auth/.well-known/jwks.json`),
  served with `Cache-Control: public, max-age=300`. Consumers fetch and cache it; on an unknown `kid`, refetch once.
  It holds the current key, plus the previous one during a rotation.
- **Key rotation:** put the new private key in `JWT_PRIVATE_KEY` and the old public key in `JWT_PREVIOUS_PUBLIC_KEY`
  (both in Secret `auth-jwt`), deploy; remove `JWT_PREVIOUS_PUBLIC_KEY` 20 minutes after the deploy
  (15 min token lifetime + 5 min JWKS cache).
- **Refresh token:** opaque, only for `POST /auth/token/refresh`; never sent to other services.
  Lifetime 60 days from the last refresh; rotated on every use; the device is the chain (a reused replaced
  token signs the device out).
- **Revocation:** a device is signed out (`devices.revoked_at`) by logout, by the primary removing a linked
  device, by a new SMS login replacing the primary, and by refresh-token reuse. Its refresh tokens stop at once;
  auth-service refuses its access token at once (it checks Postgres). For chat-service, auth-service writes into
  Redis db 2, after the Postgres commit:
  - `revoked:device:<device_id>` = "1", expiring 17 min after the revocation (15 min token lifetime + 30 s
    leeway + margin). Exists = refuse that device's tokens.
  - Every auth pod rewrites, each minute, the keys of every device revoked in the last 17 min (so a Redis that
    lost its data gets them back within ~1 min). After a dropped Redis connection (e.g. a Redis restart),
    the first failed call is retried once.

  auth-service only writes these keys; chat-service only reads them. **Each gateway pod keeps a local revoked
  list** (in memory, 17 min per device after it first saw it): filled from its revoked checks, from every
  `close_device` push, and from a `SCAN` of `revoked:device:*` at startup and every 5 min. Checks look at the
  local list first, then Redis. Redis down or after it lost its data: devices in the list stay refused, others
  are accepted (risk accepted by the owner, 2026-11-02); a device signed out on another pod since the last scan
  (≤5 min) is caught once auth's per-minute rewrite is back. Replacing the `SCAN` (it grows with all of db 2)
  by pushing revocations to every pod is planned before scale (`PLAN.md` §8).
- **Sign-out of a connected device (decided 2026-11-20; auth side live since phase 9 step 1, gateway side
  phase 9 step 2):** after writing `revoked:device:<id>` (also when that write failed), auth-service GETs
  `conn:<device_id>` (§5.3) and, if present, PUBLISHes `{"type":"close_device","device_id":"<uuid>"}` on
  `gateway:<gateway_id>`; no `conn:` key → nothing is published. The resync loop never re-pushes (the gateway's
  per-minute revoked check covers a lost push). The gateway sends `{"type":"signed_out"}` and closes the socket.
  No broadcast. The gateway,
  on connect: verify the token's signature → write `conn:<device_id>` → check `revoked:device:<id>` (if revoked:
  `signed_out`, close, remove the entry). Both sides write first and read the other's second, so a device
  reconnecting at the moment of revocation is caught by one of them. Known window: from the Postgres commit to
  the close (milliseconds; up to ~1 min if auth's Redis write is delayed; up to 15 min if Redis is down and the
  device isn't in the gateway's local revoked list).

### 5.2 WebSocket session (app ↔ gateway; live in chat-service since phase 9 step 2)
The socket is held by the **gateway**, a separate module of chat-service for now (its own service later;
`PLAN.md` §4.1). The protocol below doesn't change when it is split out. The full frame list, error codes and
close codes are in `chat-service/docs/GATEWAY.md` (protocol 1): server frames `auth_ok {exp}`, `pong`,
`auth_required`, `signed_out`, `upgrade_required {min_protocol}`, `resync` (live pushes may have been missed:
sync from the cursor), `error` (fields below); close codes 4001 auth timeout, 4002 invalid token,
4003 token expired, 4004 signed out, 4005 upgrade required, 4006 replaced (the device connected again,
here or on another pod), 4007 rate limited, 1009 frame too large, 1012 shutdown, 1013 try again.
- **Gateway and chat module:** the gateway is treated as its own service: it talks to chat only through a
  backend interface ("handle this frame", "are you available").
- **Chat unavailable** (e.g. Cassandra down) for 10 s in a row → every socket is closed with 1013 and new ones are
  refused until chat is back. Clients reconnect later with a jittered backoff.
- **Error frames:** `{type, error, message[, ref][, trace_id]}`. `trace_id` (32 lowercase hex) is on errors about a
  parsed frame (token errors, `unknown_type`, backend unavailable), not on refusals before parsing,
  `auth_timeout` or closes from background loops. `message`: §5.5.
- Connect to `wss://<host>/ws`, then send `{"type":"auth","token":"<access token>"}` within 5 s, or the
  server closes the socket. Tokens never go in the URL (URLs end up in logs).
- A signed-out device gets `{"type":"signed_out"}` and the socket is closed (live, or when it reconnects).
- The device's messages are handled one at a time: the next one is forwarded after the previous one's ✓.
- **Requests and replies** (chat actions, §5.6): `{type, ref, …}` → `result` or `error` with the same `ref`.
- **Protocol version:** the `auth` frame carries `"protocol": <n>`. Both sides ignore unknown fields and frame
  types (adding is never breaking). A breaking change gets a new number; the gateway serves old and new for a
  while, then answers old apps `{"type":"upgrade_required"}` and closes.
- **Token renewal (decided 2026-12-10):** before the access token expires, the app sends a fresh `auth` frame on
  the same socket; the gateway verifies it (same device, not revoked) and keeps its `exp`. Every frame from the
  app and every delivery to it first checks `now < exp`: if expired, nothing is forwarded or pushed (messages
  wait in the inbox), the gateway sends `{"type":"auth_required"}` and closes the socket after ~30 s without a
  valid token. The app keeps unsent messages in its outbox and resends after the new token.
- **Revoked checks:** the local revoked list, then `revoked:device:<did>`, on connect, on every new token, on
  every message from the device, and every minute for all connected devices (the keys live 17 min, so a lost
  "close" push is caught within ~1 min). A device added to the local list while connected is signed out at once.
  Redis down: accepted unless in the local list (§5.1).
- **Redis outage mode (decided 2026-12-16/18):** all Redis access goes through one generic `RedisManager`
  (3 failed calls in a row, a broken pub/sub connection or a lost probe → open). While it is open the gateway
  keeps sockets and accepts new ones, but forwards frames only for tokens issued less than 120 s ago; older ones
  get `auth_required` (the app renews through auth, which checks Postgres). It ends as soon as Redis is back
  and every `conn:` key is rewritten; then every socket gets one `resync`.
- **Limits:** 20 frames/s per socket (burst 40; 10 refusals in a row → 4007); frames up to 16 KiB before
  `auth`, 520 KiB after (512 KiB of `payload` + 8 KiB for the other fields; live since phase 9 step 5, §5.6); at most 1000 sockets per pod still waiting for their `auth`.
- **Keepalive:** the server sends a WebSocket ping every 20 s and closes the socket when no pong comes back
  within 20 s (uvicorn's built-in keepalive: ASGI apps can't send ping frames), then removes `conn:`. The app sends `{"type":"ping"}`
  every ~30 s (React Native can't send ping frames) and reconnects when no `{"type":"pong"}` comes back.

### 5.3 Reaching a device: registry and holder channels (Redis db 2; live since phase 9 step 2)
The names below are a contract: auth-service (live) and chat-service must match them exactly.
- `conn:<device_id>` → the id of the gateway (holder) with that device's socket: an opaque string chosen by
  chat-service: its pod name (`POD_NAME`). Written by the gateway after the token's signature is verified
  (`EX 90`), refreshed every 10 s by the gateway's heartbeat, removed when the socket closes (compare-and-delete).
  The newest connection wins: a gateway whose key now names another gateway closes its socket (4006).
- Each gateway instance subscribes to channel `gateway:<gateway_id>`. Messages there are compact JSON with a
  `type`:
  - from auth-service (§5.1): `{"type":"close_device","device_id":"<uuid>"}`;
  - from chat-service: other `type`s (e.g. `deliver`, "deliver this frame to device X" after storing a message);
  - `{"type":"probe","id":"<random>"}`: published by the gateway on its own channel to check that its pub/sub
    connection is alive (internal: no other service sends it).
  The gateway writes a delivered frame to the socket as is; ordering and gaps are handled by the device
  (`PLAN.md` §4.2).
- Pub/sub keeps nothing: a message with no subscriber is dropped (the inbox and the revoked checks cover it).
- In db 2 because two services use them. Channel names carry a prefix (pub/sub ignores the db number).

### 5.4 Device lists for fan-out (Redis db 2; decided 2026-12-10; auth side live since phase 9 step 1)
auth-service owns "which devices does user U have" and publishes it; chat-service only reads it and keeps no
copy (it never reads auth's database).
- `devices:<user_id>` = a JSON array string of the user's active device ids, e.g. `["0193…","0193…"]` (`[]` when
  none), written by auth with `EX 86400`. chat reads it with `GETEX … EX 86400` (the TTL is renewed on every
  read). Redis runs with `maxmemory` + `allkeys-lru`.
- **Miss:** chat calls auth's internal endpoint for that user; auth reads the one user from Postgres, writes the
  key and returns the list.
- **Every device change** (login, linked device, logout, primary removes a device, new primary, refresh-token
  reuse): auth rewrites the user's key after the Postgres commit, before the reply (200 ms timeout).
- One per-user Postgres advisory lock is taken first by every transaction touching a user's devices or refresh
  tokens, and by every cache write (which reads the list fresh under the lock), so an old list never overwrites a
  newer one.
- A failed or timed-out Redis write is never reverted: the change's transaction also inserts
  `device_cache_dirty(user_id)`, deleted after a successful write; auth's per-minute loop rewrites the keys of
  the users left there. A circuit breaker (3 failures in a row → skip Redis for 5 s) keeps a hung Redis from
  tying up auth's database connections.
- **Internal endpoint** (cluster-internal, not routed by the ingress):
  `GET http://auth:8000/internal/users/{user_id}/devices`, header `X-Internal-Token: <password>`:
  - `200 {"device_ids":[...]}` (oldest first, `[]` for a user with no devices): also writes the key;
  - `404 {"error":"unknown_user","message":…}` for an unknown user (live since `sha-43ace3f173b9`, phase 9 step 3):
    no key written, and a stale `devices:<user_id>` for that id is deleted. Every write path (after a device
    change, the per-minute loop, the endpoint) goes through one write step that checks under the user's lock
    that the user exists, and deletes the key instead of writing it if not;
  - still `200` / `404` from Postgres when Redis is down;
  - `401 {"error":"unauthorized"}`: missing or wrong password (checked first); `422 invalid_request`: bad id;
  - `429 {"error":"rate_limited","retry_after_seconds":1}` + `Retry-After: 1`: one per-pod counter shared by all
    `/internal/*` endpoints, 50 calls/s per auth pod in total (`INTERNAL_DEVICE_LOAD_MAX_PER_SECOND`).
- **User check** (live since `sha-42895e99a46b`, phase 9 step 3): `GET http://auth:8000/internal/users/{user_id}`,
  same header, guard, 401 / 422 / 429 as above; Postgres only (no Redis, no key written or deleted):
  - `200 {"user_id":"…","status":"active"|"blocked"}` (a blocked user is not hidden; chat decides);
  - `404 {"error":"unknown_user","message":…}`.
  An object, not a boolean: "profile by id" later adds `display_name`, `phone` and status `deleted`.
- **Redis unreachable:** chat asks auth's endpoint directly; any failure (error, timeout, `429`) → the send fails
  and the app retries from its outbox.
- **Rotating the internal password** (Secret `internal-api`, §7):
  1. `AUTH_ACCEPTS` = `["old","new"]`, deploy, restart auth;
  2. `CHAT_SENDS` = `new`, deploy, restart chat;
  3. `AUTH_ACCEPTS` = `["new"]`, deploy, restart auth (the old one is refused from now on).

### 5.5 HTTP API conventions (all services)
- JSON in and out. Errors: `{"error": "<machine_code>", "message": "<human text>"}`; clients branch on `error`,
  never on `message`. Some errors add machine-readable fields next to them (e.g. `limit`, `retry_after_seconds`,
  `attempts_left`, `resend_after_seconds`), each documented with its endpoint. They hold only counts, seconds and
  fixed names, never a phone number, code or token. A success answer may carry such a field too (e.g. auth's
  `otp/request` 202 has `limit` when the next code waits for a full hour/day window rather than the cooldown).
  A `429` or `503` that knows the wait also sends `Retry-After`.
- Socket `error` frames follow the same rule: they always have a `message`, a fixed text per cause, for debugging
  only and never shown to users; apps branch only on `error`. With `ENVIRONMENT=dev` the exact cause follows after
  `": "` (status codes and error type names only, never tokens, passwords or contents).
- Health: `GET /healthz` (Kubernetes probes; chat-service uses it for readiness only and `/livez` for startup and
  liveness, §3) and `GET /<prefix>/healthz` (through the ingress).
- Phone numbers are always E.164 (`+972501234567`).

### 5.6 Conversations and messages (decided 2026-12-22; `create_conversation` live since phase 9 step 4, `send` since step 5; fan-out and `deliver` planned: steps 6–7)
1:1 only for now; groups later reuse the same tables and send path. Identity is always `user_id`, never a phone
number (chat tables, frames, messages), so number changes and deleted accounts stay auth's concern.
- **Every chat action goes over the socket.** The gateway is the only token / revocation check and routes each
  frame type to the service that owns it; services get the verified `user_id` / `device_id` in the envelope.
  - Request: `{"type":"<operation>","ref":"<chosen by the app>", …}`.
  - Reply: `{"type":"result","ref":…, …}` or `{"type":"error","ref":…,"error":"<code>","message":…}`.
  - A request with a `ref` and an unknown `type` → `error unknown_type` (other unknown frames stay ignored).
  - Later HTTP (media): a local JWT check plus `EXISTS revoked:device:<id>` per request.
- **1:1 conversation id (permanent, never change):** UUIDv8 made from SHA-256 of the namespace
  `0045266c-9a87-42c3-b43e-7fab865881c3` (its 16 raw bytes, not the text) followed by `"<lower user_id>:<higher user_id>"` (the two ids sorted as UUIDs; the same id
  for a chat with yourself). The same two people always get the same `conv_id`: no pair table, no lookup, two
  parallel creates write the same id. Test vectors:
  - `0193f0a2-7b3c-7d4e-8f50-6a7b8c9d0e1f` + `0193f0a2-1111-7222-9333-444455556666` (either order) →
    `07c0b21b-5aeb-824d-b754-6b846faa45d7`;
  - `0193f0a2-7b3c-7d4e-8f50-6a7b8c9d0e1f` with itself → `f2d973f0-dad7-8fb7-aef6-0c3929d7aa68`.

  Groups (later): random ids. The id is not a secret: every action checks
  `conversation_members`.
- **`create_conversation {"user_id":…}` → `result {"conv_id":…}`** (live, step 4; detail
  `chat-service/docs/CHAT.md`):
  - `user_id` must be a canonical lowercase 8-4-4-4-12 UUID, else `invalid_request` with `"field":"user_id"`.
  - Members already there → `result` at once: no call to auth, no write. So a repeat never fills in a missing
    `conversations` row.
  - Otherwise chat checks the other user with auth's `GET /internal/users/{user_id}` (§5.4). `404`, `blocked` and
    any other non-active status (e.g. a future `deleted`) → `unknown_user`: the caller learns nothing more. A chat
    with yourself skips the check.
  - Writes the `conversations` row with `IF NOT EXISTS` (`first_bucket` = the current month: where its history
    starts); then `conversation_members` and `user_conversations` for both users, `joined_at` = now. Only a
    repeat after a partial failure rewrites those rows (`joined_at` refreshes: accepted by the owner).
  - `unavailable`: the message says `user check failed` (auth) or `storage unavailable` (Cassandra). Every chat
    error carries the request's `trace_id`.
- **Message:** `msg_id` (must be a UUIDv7, made by the app), `created_at` (the app's clock, decided 2026-12-28:
  epoch milliseconds, UTC, an integer; outside ±24 h of the server's time → `bad_created_at`, exactly 24 h is
  accepted), `payload_ver` (int) and `payload` (opaque: the server never reads it; content type, text and media
  references are inside; E2E ciphertext later). `payload` is a standard padded base64 string (decided 2026-12-28);
  an empty one is accepted. Server-made messages later get their own `payload_ver`. Limits: the app allows 65,536
  characters of text; the server refuses a `payload` over 524,288 base64 characters (512 KiB of text, ≈ 384 KiB
  decoded), checked before decoding; the gateway's frame limit after `auth` is 520 KiB (§5.2). Media goes over
  HTTPS to object storage; the message holds a reference. Why: `docs/decisions/` 0002 (base64), 0003
  (`created_at`), 0004 (size limit).
- **`send {"conv_id","msg_id","created_at","payload_ver","payload"}` → `result {"msg_id","order_id"}`** = ✓
  (live, step 5; detail `chat-service/docs/CHAT.md` §4). ✓ once the history row is written (from step 6: once
  every inbox is written too).
  Errors: `invalid_request` with `field`, `not_member` (also for an unknown `conv_id`), `too_large`,
  `bad_created_at`, `unavailable` (the app keeps the message in its outbox). Every error carries the request's
  `trace_id`. A blocked or deleted recipient is not an error: the message is stored and gets its ✓.
  No server-side dedup (§5.1 of `PLAN.md`). Known effect: if the gateway's 10 s handler timeout fires after the
  row was stored, the app resends and a second row with a new `order_id` is stored; apps drop it by `msg_id`.
  The history row also stores `sender_device_id` (why: `docs/decisions/0005-sender-device-id-in-history.md`).
- **Order = server time (decided 2026-12-25).** `order_id` is a UUIDv7 chat-service makes once per `send`, when it
  receives the message. Conversations are sorted by it everywhere (as lowercase text it sorts by time too, e.g. in
  SQLite); the history month bucket is its month (UTC). `created_at` is only shown, never used for sorting. There
  is no message number per conversation. Known limit: pods' clocks differ by milliseconds, so two messages sent at
  almost the same moment may be stored in the other order.
- **Fan-out** (step 6): to every device of every member, the sending device included (the app drops its own copy
  by `msg_id`); ✓ only after every inbox is written.
- **`deliver`** (step 7) carries `inbox_id`, `inbox_seq`, `conv_id`, `order_id` (the position in the
  conversation: read receipts later use it), `msg_id`, `sender_user_id`, `sender_device_id`, `created_at`, `payload_ver`, `payload`.
  Sync ("everything after my cursor") and cumulative acks: frames defined in step 7.
- No chat-list request for now (the device keeps its list); `user_conversations` is written anyway, for
  restoring a new device later.

## 6. Conventions every service follows

- **Stack:** Python 3.14, uv, async FastAPI, Pydantic v2; ruff + mypy strict + pytest in CI.
  Async rule: no blocking calls inside `async def` (use async libraries, or `asyncio.to_thread`).
- **Logs:** one JSON object per line on stdout: `ts`, `level`, `logger`, `msg`, `service`, `pod`, and `trace_id`
  (+ `span_id`) on lines written inside a request (live for auth-service).
  Alloy ships them to Loki (`{app="auth"} | json`). **Never log** OTP codes, tokens, passwords, full phone numbers.
- **Traces:** OpenTelemetry to `alloy.observability.svc:4317` (gRPC) / `:4318` (HTTP). auth-service sends
  traces (live): one per request, with spans for each Postgres query, Redis command and outgoing HTTP call;
  log lines inside a request carry `trace_id` and `span_id`. The mobile app sends a W3C `traceparent` (flag `01`)
  on every call to auth-service, which continues the trace (live); the app's own span isn't recorded yet.
  chat-service (live): one span per WebSocket frame and per holder-channel message, continuing the
  `traceparent` the frame or message carries; the envelope to the chat module carries it on. HAProxy records no spans
  (HAProxy 3.2, no OpenTelemetry built in); it logs each request's `traceparent` value (§2).
- **Metrics:** each service serves Prometheus metrics at `GET /metrics` and its pod template carries the
  `prometheus.io/scrape|port|path` annotations; Prometheus scrapes every 60 s. auth-service on its app port
  (root path, not routed by the ingress); chat-service on its own port 9100, because the ingress routes `/` to
  chat's port 8000. Labels hold only fixed values (route template, status, outcome), never phone numbers, codes,
  tokens or ids. Live for both.
- **Startup:** retry the first database connection: k3s's NetworkPolicy firewall blocks a brand-new pod for a
  few seconds. Settings come from env vars; `ENVIRONMENT` defaults to `prod`.
- **Secrets:** only from Kubernetes Secrets, committed as SealedSecrets (`SECRETS.md`); never in code or images.
- **IDs:** UUIDv7. **Times:** UTC, `timestamptz` in Postgres.

## 7. Secrets in the cluster (all sealed in `chat-infra/k8s/`)

| Secret | Namespace | Keys | Used by |
|---|---|---|---|
| `auth-db` | default | `DATABASE_URL` | auth-service |
| `auth-otp` | default | `OTP_PEPPER` (32 random bytes, hex) | auth-service: codes are stored as HMAC-SHA256(pepper, phone:code) |
| `auth-sms` | default | `SMS_API_KEY` (Global SMS API key) | auth-service: sending SMS codes (env `GLOBALSMS_API_KEY`) |
| `auth-jwt` | default | `JWT_PRIVATE_KEY` (Ed25519, PEM PKCS#8) (+ `JWT_PREVIOUS_PUBLIC_KEY` during rotation) | auth-service: signs access tokens |
| `internal-api` | default | `AUTH_ACCEPTS` (JSON list of accepted passwords, normally one), `CHAT_SENDS` (the one chat-service sends) | auth-service accepts, chat-service sends: the internal endpoint (§5.4) |
| `chat-db` | default | `CASSANDRA_USERNAME`, `CASSANDRA_PASSWORD` | chat-service |
| `postgres-credentials` | database | `POSTGRES_PASSWORD`, `AUTH_DB_PASSWORD` | Postgres, backup job |
| `cassandra-credentials` | chat-db | `ADMIN_PASSWORD`, `CHAT_APP_PASSWORD` | Cassandra setup/backup |
| `db-backups-s3` | database, chat-db | rclone S3 key for `chat-backups` | backup jobs |
| `object-storage-credentials` | observability | S3 key for logs/traces buckets | Loki, Tempo |

## 8. How a change reaches production

```
service repo: branch → PR (CI: lint, format, types, tests, image build) → merge to main
   → CI pushes ghcr.io/jzviagin-chat-app/<service>:sha-<12> and opens "Deploy <service> sha-…" PR in chat-infra
chat-infra: merge that PR → Argo CD syncs k8s/ (~3 min) → rolling update
```
Infra changes (`k8s/`, `terraform/`) also go through chat-infra PRs; `terraform apply` is run by the owner
from their Mac. Hand-run jobs (setup, schema, restore drills) live in `manual/` and are started with
`kubectl create/apply -f https://raw.githubusercontent.com/jzviagin-chat-app/chat-infra/main/manual/<file>`.

## 9. Where to find more

| Topic | Document |
|---|---|
| Phases, decisions, change log, messaging design, chat data model | `docs/PLAN.md` |
| Decision records: one per discussion (question, options, decision, why) | `docs/decisions/` |
| Postgres: connect, backups, restore | `docs/DATABASE.md` |
| Cassandra: users, tables, backups, restore | `docs/CASSANDRA.md` |
| Logs, traces, metrics, Grafana | `docs/OBSERVABILITY.md` |
| Sealing secrets | `docs/SECRETS.md` |
| auth-service internals | `auth-service/README.md` |
| The gateway: frames, close codes, Redis messages, outage mode | `chat-service/docs/GATEWAY.md` |
| The chat module: conversations, Cassandra connection, errors | `chat-service/docs/CHAT.md` |
