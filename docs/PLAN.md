# Chat App: Project Plan

A WhatsApp-like chat system, built as a learning project and designed so it can scale.
This file is the single source of truth for **what we're building, why, and in what order**.
Update it whenever the plan changes, and push it in the same commit as the change.

---

## 1. Goals and constraints

| Goal | Notes |
|---|---|
| Real-time 1:1 chat first, groups later | Online and typing indicators, delivery ticks |
| Mobile client first | React Native + TypeScript (Expo); web client later |
| Python backend | FastAPI services |
| Ready for later features | Voice memos, video, pictures, end-to-end encryption (E2E), multi-device |
| Scale-ready design | Stateless services, sharded data, horizontal scaling |
| **Costs nothing** | Oracle Cloud Always Free only. Every paid service must have hard caps (see SMS) |

### Working agreements
- **`main` is protected in every repo: nobody pushes to it directly, admins included.** Every change goes
  through a branch + pull request, which the owner merges. Deploys happen by merging a PR in chat-infra.
- One step at a time. Explain a phase before building it.
- Every command uses root-anchored paths: `cd "$(git rev-parse --show-toplevel)"` first.
- Every instruction says which machine it runs on (Mac / lb VM / ops VM).
- Never commit `*.tfstate`, `*.tfvars`, `.terraform/` or `sealed-secrets-key-backup*`.
  Run `git status` before every commit.
- **Development workflow (decided 2026-12-02):** the Claude Code plugin `chat-workflow` in this repo
  (`plugins/chat-workflow/`, marketplace `chat-app` in `.claude-plugin/marketplace.json`), enabled in every
  repo's `.claude/settings.json`. The session the owner talks to is the orchestrator (`/chat-workflow:task`):
  plan with the owner, execute only on the owner's word; then a coding, a review and an e2e agent that live for
  the whole task and talk only through it. Short path (docs, a button, a small layout fix, a compatible small
  API change): coder → reviewer. Full path: requirements → unit tests → feature → all unit tests → review →
  e2e. Failed step → back to the coder, re-checking only the new diff plus anything unchecked; all unit tests
  green every round; max 3 rounds; gaps go to the owner. Findings: only realistic blockers start a round.
  General rule: code human readable and easy to understand (`plugins/chat-workflow/rules.md`). Project and
  language rules come later, in each repo's `CLAUDE.md` or extra plugins.

### How the system design is shared between repos
- **Source of truth:** `chat-infra/docs/` — `ARCHITECTURE.md` (the system as built: services, data
  ownership, contracts between services, conventions) and this `PLAN.md` (phases, decisions, change log).
  `docs/decisions/` keeps one record per design discussion (question, options, decision, why; format in its
  `README.md`); this plan links to them.
- Every service repo has a `CLAUDE.md` plus a Claude Code **SessionStart hook**
  (`.claude/hooks/load-design.sh`) that clones/pulls chat-infra into a gitignored `.context/chat-infra/`
  and loads both documents into the session. Works on any machine and in cloud sessions.
- A change that affects another service, a contract, a database, the infra or a decision here is also
  written into these documents (with a change-log row) as part of the same task, and merged through a
  chat-infra PR. `/sync-design` (a Claude Code command in every repo) checks this at the end of a task.

---

## 2. Repositories (GitHub org `jzviagin-chat-app`, all public)

| Repo | Contents |
|---|---|
| `chat-infra` | Terraform (`terraform/`), Kubernetes manifests watched by Argo CD (`k8s/`, top level only, no subfolders), docs (`docs/`), Sealed Secrets public cert (`sealed-secrets/`) |
| `chat-service` | WebSocket chat service (FastAPI) |
| `auth-service` | Signup/login, OTP, JWT (FastAPI) |
| `mobile-app` | The phone app: Expo / React Native + TypeScript (phase 8) |
| *(later)* `media-service` | Uploads for pictures, voice, video |

### Deploy pipeline (same for every service)
```
push to main (service repo)
  └─ GitHub Actions (ubuntu-24.04-arm runner)
       ├─ build image → ghcr.io/jzviagin-chat-app/<service>:sha-<12 chars>
       └─ open/update PR in chat-infra (branch deploy/<service>) bumping the image tag in k8s/<service>.yaml
owner merges the PR → Argo CD syncs k8s/ → pods roll
```
- Org secret `INFRA_REPO_TOKEN` (fine-grained token with PR rights on chat-infra).
- ghcr packages are public, so the cluster pulls without credentials.

---

## 3. Infrastructure

### 3.1 Cloud: Oracle Cloud, Pay As You Go inside the free allowance (Ampere A1: 4 OCPU / 24 GB RAM; 200 GB block storage, ARM)
Terraform (`terraform/`, OCI provider) creates everything. A **free-tier guard**
(`terraform_data` preconditions in `main.tf`) makes `terraform plan` fail if the sizes ever go over
the Always Free limits. A **budget alert** emails `budget_alert_email` if anything costs money.

| Node | Size | k3s role | Runs |
|---|---|---|---|
| `lb` (10.0.0.10, public IP) | 1 OCPU / 6 GB / 50 GB | control plane, label `role=lb` | HAProxy ingress, Argo CD, cert-manager, Sealed Secrets, Redis |
| `worker` ×2 (instance pool) | 1 OCPU / 6 GB / 50 GB each | agent, label `role=worker` | chat-service, auth-service pods |
| `ops` | 1 OCPU / 6 GB / 50 GB | agent, label `role=ops` | Postgres, Cassandra, observability stack |

Total: 4 OCPU / 24 GB / 200 GB, exactly the free allowance of a **paid** tenancy (3,000 OCPU-hours / 18,000
GB-hours a month; 4 VMs use 2,976 / 17,856 in a 31-day month). **No room for more VMs.**
**Lesson (2026-12-03):** a free (unpaid) tenancy gets only 2 OCPU / 12 GB (Always Free docs, the account's
*Limits, Quotas and Usage* page); a trial allows more for 30 days only. Check the allowance before sizing
anything. On a free tenancy: `worker_count = 0`, guard 2 / 12, apps on `lb` (the change of 2026-12-03).

Network: VCN 10.0.0.0/16, one public subnet, internet gateway. NSGs: `cluster` (all traffic inside the
VCN, plus SSH from `ssh_source_cidr`) and `web` (80/443 to `lb` only).

### 3.2 Platform components
| Component | What it does |
|---|---|
| k3s | Kubernetes (Traefik disabled) |
| HAProxy ingress | Entry point on `lb`, `leastconn` balancing (good for long-lived WebSockets) |
| cert-manager + Let's Encrypt | HTTPS for `jzviagin-chat-app.158-178-250-154.sslip.io`; HTTP redirects to 443 |
| Argo CD | GitOps: deploys everything in `chat-infra/k8s/` |
| Sealed Secrets | Secrets are encrypted offline with `sealed-secrets/pub-cert.pem` (`kubeseal`) and committed safely. The controller key backup lives outside git |
| Redis | On `lb`. Connection registry + pub/sub between chat instances (db 0); auth's rate-limit counters (db 1). **Holds only rebuildable state** |

Ingress routes: `/auth` → `auth:8000`, `/` → `chat:8000`.

### 3.3 Object storage (Oracle Object Storage, S3-compatible API)
One least-privilege IAM user per purpose; each can touch only its own buckets.

| Bucket | Used by | IAM user | Lifecycle safety net |
|---|---|---|---|
| `chat-logs` | Loki | `observability` | 14 days |
| `chat-traces` | Tempo | `observability` | 7 days |
| `chat-backups` | Postgres (and later Cassandra) backups | `db-backups` | 14 days |

S3 keys are stored in the cluster as SealedSecrets. Watch monthly **request counts** in the Oracle console
(bucket → Metrics) during the first weeks. The current estimate is ~50k/month.

### 3.4 Observability (namespace `observability`, all on `ops`), see `docs/OBSERVABILITY.md`
```
pods stdout ─► Alloy ─► Loki ─► chat-logs     (7 days)
OTLP traces ─► Alloy :4317/:4318 ─► Tempo ─► chat-traces (3 days)
Prometheus scrapes nodes/pods every 60 s (local disk, 7 days)
Grafana reads all three (reachable only through an SSH tunnel)
```
- Logs: one JSON object per line, with `level`, `msg` and `trace_id`. Never log OTP codes, tokens or full phone numbers.
- Traces: W3C `traceparent` header propagated across HTTP, WebSocket and Redis messages.
- Grafana tunnel (Mac): `ssh -N -o ServerAliveInterval=30 -L 3000:<grafana ClusterIP>:80 ubuntu@158.178.250.154`.

### 3.5 Memory budget on `ops` (6 GB) ⚠️
The `ops` node runs Loki, Tempo, Prometheus, Grafana (1 GiB limit), Alloy, Postgres and Cassandra.
- Cassandra target: ~1.5 GB heap (~2.5 GB container) (1 GB / 1.75 GB while on 2 VMs, Dec 3–6, 2026).
- Postgres target: ~512 MB.

Measured on 2026-10-09 with everything running (including Cassandra): `ops` at ~60% (3.5 GB of 5.8 GB).

Before each new database is added, check with `kubectl top node ops`. If it's too tight:
- lower the Cassandra heap to 1 GB, or
- reduce Prometheus retention.

---

## 4. Messaging design (chat-service)

### System overview (phase 9, planned)
```mermaid
flowchart LR
  phone["Phone app<br/>SQLite store · outbox · cursor"]

  subgraph cluster["k3s cluster (Oracle, Jerusalem)"]
    lb["HAProxy ingress<br/>(lb VM)"]
    subgraph chatsvc["chat-service pods"]
      gw["gateway module<br/>sockets · token check · registry"]
      chat["chat module<br/>numbering · inbox writes · sync"]
    end
    auth["auth-service pods"]
    redis[("Redis db 2<br/>conn:&lt;device&gt; → holder<br/>holder channels · revoked:device:*")]
    cass[("Cassandra<br/>inbox_by_device · message_history")]
    pg[("Postgres<br/>users · devices · tokens")]
  end

  phone -- "wss /ws" --> lb
  phone -- "https /auth/*" --> lb
  lb --> gw
  lb --> auth
  gw -- "1 · one message at a time (request / reply ✓)" --> chat
  chat -- "2 · atomic number + inbox row" --> cass
  chat -- "3 · look up holder, publish 'deliver to X'" --> redis
  redis -- "4 · holder channel" --> gw
  gw -- "5 · frame to the device's socket" --> phone
  gw -- "write registry, then check revoked" --> redis
  auth --> pg
  auth -- "revoked key, then 'close X' to the holder" --> redis
```
- 1–5 = the send flow (§4.3). ✓ comes back at step 1, once step 2 is done.
- The gateway and chat modules never import each other: later they become separate services (§4.1).
- Sign-out: auth-service → the device's holder channel → the gateway sends `signed_out` and closes the socket
  (`ARCHITECTURE.md` §5.1).

### 4.1 Transport
- The client keeps **one WebSocket** to the server: relay through the server, no peer-to-peer.
- **Gateway (decided 2026-11-20):** the socket layer, a pure router per device: WebSocket `/ws`, token check on
  connect, the registry, writing frames to a socket and closing it. No inbox reads, no reordering, no chat
  logic. For now a separate module inside chat-service; later its own service and repo. To keep the split
  easy: `gateway/` and `chat/` never import each other, and the messages between them (the device protocol,
  "handle this frame", "deliver to / close device X") are a written schema, not shared Python code.
- **Push notifications are only a "doorbell".** They wake the app, which then connects and pulls. They never carry the message.
- Typing and online indicators are ephemeral WebSocket events and are never stored.

### 4.2 Per-device inbox (the core idea)
Every **device** has an inbox: an append-only list of messages it hasn't confirmed, ordered by a
**gap-free `inbox_seq`**.
- The client stores messages in local SQLite, keeps a **cursor** (last seq it persisted), then sends a
  **cumulative ack** ("I have everything up to N"). Persist first, ack second.
- **Duplicates (decided 2026-12-10): no dedup on the server.** A resend (lost ✓, timeout) is stored again: history
  and every inbox. Each app drops a `msg_id` (client-generated UUID) it already has **in that conversation**, live
  and when reading history, and still advances its cursor over the dropped row. The app also stamps `created_at`
  once at creation (epoch milliseconds, UTC; sent with every resend; the server accepts it within ±24 h of its own
  time, else refuses the send with `bad_created_at`, `ARCHITECTURE.md` §5.6); the display order is the server's
  `order_id`.
- Reconnect = "give me everything after my cursor".
- **The cursor never skips a missing number.** Messages can reach a device out of order (several chat
  instances deliver to it); on a gap the device asks for "everything after my cursor". The display order
  is the `order_id` (server time, §5.1), not the arrival order. (Holes can't exist: §5.1.)

### 4.3 Send flow (revised 2026-11-20)
```
sender ──ws──► gateway (holds the sender's socket)
   gateway → chat (request/response, ONE message at a time per device; any chat instance)
   chat: number + write the message into each recipient device's inbox (Cassandra, §5.1)
   chat → gateway: reply ✓ (stored) → gateway → sender; only now the device's next message is forwarded
   chat: for each recipient device, look up conn:<device_id> → holder (a gateway)
   chat: PUBLISH on the holder's channel "deliver this frame to device X"; not connected → nothing now
   holder gateway: write the frame to X's socket
recipient device: persist → cumulative ack (✓✓: how it reaches the sender is open, §7)
```
- **✓ means stored, not delivered.** Retry on another chat instance with the same `msg_id`. chat-service
  down: the gateway answers "unavailable", and after 10 s in a row closes the sockets with 1013
  (`ARCHITECTURE.md` §5.2); the app keeps unsent messages in its
  outbox and resends later. No message bus (Kafka) needed for this.
- **Not connected:** the inbox keeps the message (30 days); on connect the device asks "everything after my
  cursor" and chat-service answers from the inbox. No egress chat instance any more.
- **Registry:** `conn:<device_id>` → holder id (the gateway holding the socket), with a TTL refreshed by a
  heartbeat; each holder subscribes to its own channel. Registry and holder channels are shared between
  services (Redis db 2) because auth-service uses them too (sign-out, `ARCHITECTURE.md` §5.1); channel names
  carry a clear prefix, since Redis pub/sub ignores the db number.
- **If Redis is lost**, nothing breaks permanently. Clients reconnect, the registry rebuilds itself, and inboxes are in the DB.
- **Multi-device:** users → devices. A message fans out to every recipient device **and** the sender's
  other devices. The device list comes from auth-service's cache `devices:<user_id>` (`ARCHITECTURE.md` §5.4);
  chat-service keeps no copy. ✓ is sent only after every inbox is written.
- **No devices left:** nothing is lost: the history keeps the conversation, a new device syncs from it. No
  inbox handover.

### 4.4 Later: commit log
Redpanda (Kafka API) as a pipeline partitioned by `conv_id`, for fan-out workers and push-notification
workers. A plain queue doesn't fit per-device mailboxes. The log feeds the inbox writers; it doesn't replace them.

---

## 5. Data storage decisions

| Data | Store | Why |
|---|---|---|
| Users, devices, phone numbers, OTP attempts, refresh tokens | **Postgres** (auth DB) | Relational, transactional, small, needs unique constraints |
| Device inboxes, chat lists, conversation members, **message history** | **Cassandra** (chat DB) | High write throughput, eventual consistency is fine, reads by key, deletes are rare, scales out by adding nodes |
| Connection registry, pub/sub | **Redis** | Ephemeral and rebuildable |
| Media files *(later)* | Object storage | Large blobs; the DB stores only references |

**Why Cassandra and not ScyllaDB:** ScyllaDB became source-available (free only up to 50 vCPU / 10 TB;
the last open-source release is 6.2.x). Cassandra is Apache 2.0. Both speak CQL, so switching later is
cheap if ever needed.

**Why not Postgres for chat:** the inbox workload (append, read once, expire) creates constant deletes
and vacuum pressure, and scaling writes means manual sharding. Cassandra handles append + TTL natively
(with TimeWindowCompactionStrategy, whole expired files are dropped, so tombstones don't pile up).

Each service owns its own database. No service reads another service's DB.

### 5.1 Chat data model
The source of truth is `manual/cassandra-schema.yaml` (described in `docs/CASSANDRA.md`); the sketch below shows
its tables as they are today, with the columns added later by `ALTER TABLE` folded in.
Device lists come from auth-service (`ARCHITECTURE.md` §5.4); `device_inbox_seq` and `devices_by_user` were
dropped on 2026-12-10.
```sql
-- Per-device inbox: append + cursor + bulk expiry
CREATE TABLE inbox_by_device (
  device_id        uuid,
  inbox_seq        bigint,
  msg_id           uuid,
  conv_id          uuid,
  sender_user_id   uuid,
  sender_device_id uuid,
  payload          blob,          -- ciphertext once E2E exists
  created_at       timestamp,
  last_seq         bigint STATIC, -- the inbox number (below)
  inbox_id         uuid STATIC,   -- a new id when the inbox restarts after expiry (below)
  payload_ver      int,
  order_id         uuid,          -- same value as in message_history
  PRIMARY KEY ((device_id), inbox_seq)
) WITH default_time_to_live = 2592000           -- 30 days for offline devices
  AND gc_grace_seconds = 10800                  -- single node, no repairs
  AND compaction = {'class': 'TimeWindowCompactionStrategy',
                    'compaction_window_unit': 'DAYS', 'compaction_window_size': 1};

-- Chat list ("my conversations"), per user
CREATE TABLE user_conversations (
  user_id uuid, conv_id uuid, kind text, title text, joined_at timestamp,
  PRIMARY KEY ((user_id), conv_id)
);

-- Members of a conversation (used for fan-out)
CREATE TABLE conversation_members (
  conv_id uuid, user_id uuid, role text, joined_at timestamp,
  PRIMARY KEY ((conv_id), user_id)
);

-- One row per conversation: where its history starts
CREATE TABLE conversations (
  conv_id uuid PRIMARY KEY,
  first_bucket int                 -- first history month: reading back stops here
);

-- Server-side history, bucketed by month so no partition grows forever
CREATE TABLE message_history (
  conv_id          uuid,
  month_bucket     int,        -- e.g. 202612, the month of order_id (UTC)
  order_id         uuid,       -- UUIDv7, server time
  msg_id           uuid,       -- made by the app
  sender_user_id   uuid,
  sender_device_id uuid,
  payload_ver      int,
  payload          blob,
  created_at       timestamp,  -- the app's clock, for display only
  PRIMARY KEY ((conv_id, month_bucket), order_id)
) WITH CLUSTERING ORDER BY (order_id DESC);
```
Rules:
- **A write retried with the same key overwrites the same row.** A resent message is not such a retry: it gets
  a new `order_id`, so `message_history` and every inbox store it again, and apps drop it by `msg_id` (no
  server-side dedup, §4.2).
- The ack cursor lives on the device. Inbox rows simply expire; nothing deletes them one by one.
- **Inbox numbers come from lightweight transactions (LWT)** (decided in phase 6): "set from N to N+1 only if it
  is still N, else retry". Benchmark on this cluster (counter row): 287 numbers/s with 20 writers on 20 devices
  (median 66 ms); 43/s with 20 writers on one device; 0 duplicates, 0 gaps.
- **Inbox numbers are taken in the same atomic write as the inbox row (decided 2026-11-20).** Bug found in
  the phase 6 design: with a separate counter, a number existed before its message was written, so a reader
  could pass it (the instance's `sent_up_to`, the device's "skip a hole after a few seconds") and the message
  was lost for good. Now: one conditional batch on the device's partition of `inbox_by_device` (a new
  `last_seq` **static** column): "set `last_seq` from N to N+1 IF it is still N" + insert row N+1 with the
  message; on conflict retry with the next number. A number never exists without its message: no holes, so
  devices never skip.
  - **Restart after expiry: a new inbox, no backup counter (decided 2026-12-09).** The planned backup
    (`device_inbox_seq`, written after each insert) could disagree with the inbox: ahead → a number that never
    gets a message, devices wait forever; behind → a number used twice, the device thinks it already has it and
    the message is lost. Instead a second static column `inbox_id` (uuid). Every batch sets both `last_seq` and
    `inbox_id` with the message TTL and checks both (`IF last_seq = N AND inbox_id = I`). Both expire 30 days after
    the last message, the same second as the newest message (same batch), so the old inbox is empty when they
    are gone. The next writer then starts a new inbox: `IF last_seq = null` → `last_seq = 1`, a new random
    `inbox_id`, message 1; racing writers: one wins, the others' ids never exist, they continue in the winner's
    inbox (a lost race returns the current `last_seq` and `inbox_id`).
    - Rules: every write to an inbox partition is a conditional batch (no plain writes: they would break the
      Paxos ordering). The device sends its `inbox_id` with every fetch; a different id → reset its cursor to 0;
      "no inbox" → keep waiting. A device offline > 30 days lost the expired messages anyway (the TTL); the new
      id tells it to resync from history.
    - Nothing is kept forever, so TimeWindowCompaction deletes expired files completely (checked: below).
  - **To test before phase 9** (a manual job, like the phase 6 benchmark): atomicity under contention, speed
    with the message inside the transaction, expiry and TimeWindowCompaction with the static column.
    - Atomicity + speed: `manual/cassandra-inbox-atomic-test.yaml` (HOT: 50 writers on 1 device; MANY: 50 writers
      on 50 devices; 10 min each). Checks numbers 1..N with no duplicates or holes, every message at the number
      its writer was told, `last_seq` = top, and a reader that never sees a number without its message. Dry run
      on a local Cassandra 5.0.9 (60 s each, 2026-12-08): ATOMIC OK; HOT 238 msg/s (median 93 ms, p99 1.4 s),
      MANY 1,146 msg/s (median 39 ms); two deliberately broken versions (number and message written separately;
      a lost race still writing its row) were both caught. **On our cluster (2026-12-08): ATOMIC OK.** HOT 51,036
      messages, 85 msg/s, median 303 ms, p99 4.3 s, 3.2 lost races per message, 290 timeouts (all in the first
      2.5 min, all resolved by a SERIAL read, none had been applied); MANY 423,342 messages, 705 msg/s, median
      57 ms, p99 369 ms; 0 duplicates, holes, misplaced messages or numbers without their message.
    - Restart and expiry: `manual/cassandra-inbox-expiry-test.yaml` (short TTLs): STRESS (50 writers, 1 device,
      one inbox), RESTART (inbox expired, 50 writers at once → exactly one new inbox), CHURN (bursts with
      silences around the TTL: the inbox expires and restarts many times, writes land at the moment of expiry,
      a simulated device reads through all of it). Dry run on a local Cassandra 5.0.9 (2026-12-09): RESTART OK;
      CHURN 13 inboxes, 3,675 messages, the device received all of them, once, in order. Two deliberately broken
      versions were caught (a loser keeping its own new inbox: 5 inbox ids; a device not resetting its cursor:
      1,389 of 1,896 messages missed). **On our cluster (2026-12-09): RESTART OK.** STRESS 16,352 messages,
      135 msg/s, median 218 ms, one inbox, 2 timeouts resolved; RESTART exactly one new inbox started by one
      writer, numbers 1..50; CHURN 22 inboxes (21 restarts), 4,940 messages, the device received every one once
      and in order, no inbox started before the previous one expired. Lost races took the current values from
      Cassandra's reply (57,796 of 57,802), so a retry needs no extra read.
    - TimeWindowCompaction (local, 1-minute windows, TTL 30 s): expired files were deleted completely (3 → 0
      files, 0 bytes), also with no other traffic. TWCS looks for expired files every 10 min by default
      (`expired_sstable_check_frequency_seconds`), fine with a 30-day TTL.
  - Known costs: one LWT per recipient device (a slow ✓ for big groups), contention on one busy device,
    timeouts with an unknown result (a retry must find out whether the row exists: `msg_id` dedup, §7).
- **A conversation has no numbers: it is ordered by server time (decided 2026-12-25).** `order_id` = a UUIDv7 made
  by chat-service when it receives the message. Why: a counter costs one more LWT per message and limits a busy
  group (43/s with 20 writers on one counter); all it adds is a strict order between messages milliseconds apart.
  A plain timestamp isn't enough: two messages in the same millisecond would overwrite each other. Unread
  counts are the app's job. The per-device inbox numbers stay: they tell a device that it missed something.
- Optional later: archive old history months to object storage.
- Under E2E the server stores only ciphertext. Restoring history on a new device needs a key-backup
  design (later).

---

## 6. Auth design (auth-service)

Full detail: `auth-service/README.md`. Decided on 2026-10-12/13:
- **Stack:** Python 3.14, **uv** (`pyproject.toml` + `uv.lock`), **async FastAPI** on uvicorn, Pydantic v2,
  SQLAlchemy 2.0 async + asyncpg, Alembic, pytest, ruff, mypy (strict). Same stack for chat-service.
  Async rules: only async libraries inside `async def`; blocking work via `asyncio.to_thread`; scale with pods.
- **Layers:** `api/` (HTTP only) → `services/` (business rules) → `db/` (models + repos). Dependencies point down.
- **Sessions:** short JWT access token (15 min, **EdDSA/Ed25519**, claims `iss`, `sub`=user, `did`=device,
  `iat`, `exp`, `jti`, `kid`) + opaque refresh token (60 days, SHA-256 hash stored, rotated on every use;
  the device is the chain (every login is a new device), so reuse ⇒ the device is signed out. A lost reply
  never logs anyone out: retrying with the current token issues another waiting token (details: auth-service
  README §7)). Sent in headers (mobile: secure storage); web later: refresh token in an
  HttpOnly SameSite=Strict cookie scoped to the refresh path. Not server sessions (shared store), not one
  long JWT (unrevocable).
- **Tables (migration 0001):** `users` (id UUIDv7, phone_e164 unique, display_name, avatar_key, status,
  created_at), `devices` (id, user_id → users ON DELETE CASCADE, platform, name, created_at, last_seen_at,
  revoked_at; `role` added in step 4), `otp_challenges` (keyed by phone, not user: a code is sent before the user exists; code
  HMAC only). Hard delete of users. Profile picture = object-storage **key**; clients get short-lived signed
  URLs. Old OTP rows deleted after 24 h by a cleanup job. Added since: `sms_daily_usage` (0002; global SMS cap
  in Postgres, not Redis), `refresh_tokens` (0005: `id, device_id, token_hash, created_at, expires_at,
  used_at, discarded_at`; discarded tokens deleted after 7 days, expired ones at expiry). Later tables:
  `device_links` (QR linking).
- **Migrations in the cluster:** an init container runs `alembic upgrade head` before the app starts
  (advisory lock so concurrent pods don't collide; connection retry for the NetworkPolicy delay).
  Migrations must stay compatible with the previous app version (rolling deploys).

- **Signup / login with SMS OTP:**
  - phone → OTP → verify → account + device registration.
  - Codes are hashed, short-lived (≈5 min), max ~5 attempts.
- **Devices: the WhatsApp model** (decided 2026-10-28):
  - **One primary device per user: a phone, logged in by SMS.** `otp/verify` accepts only `platform` `ios` /
    `android`. A new SMS login **replaces** the primary: in one transaction the old primary device is revoked
    (with its refresh tokens) and the new one created. A re-login on the same phone is the same case.
    Why: whoever obtains an SMS code (SIM swap, phishing) can log in; replacing the primary signs the real
    owner out at once, so the takeover is noticed instead of an extra device silently reading along.
  - **Up to 4 linked devices** (phone, tablet or browser: the type doesn't matter), added **only by QR** from
    the primary (phase 7 step 10). No SMS login for them.
  - Prepared in step 4: `devices.role` (`primary` / `linked`), with a partial unique index allowing one
    active (`revoked_at IS NULL`) `primary` per user, so two simultaneous SMS logins can't both win.
    Revoked devices are deleted after ~30 days by the cleanup job.
  - `last_seen_at`: set at login and on every token refresh (about every 15 min while the app is used).
    Not chat's "last seen" presence, which chat-service will own.
  - Managing devices (decided 2026-11-01): only the primary lists devices (`GET /auth/devices`, active ones
    only) and removes linked ones (`DELETE /auth/devices/{id}`); a linked device can only log itself out; the
    primary leaves only by logout or a new SMS login. Logout always answers 204 (also when already signed out).
  - Revoked devices are published in Redis db 2 for chat-service (`ARCHITECTURE.md` §5.1). Redis db 2 is a new
    db for keys shared between services (decided 2026-11-01); moving to Redis Cluster later means merging all
    dbs into db 0 with key prefixes.
  - Open until step 10: whether a new primary login, or a primary logout, also signs out the linked devices
    (WhatsApp reportedly ends linked sessions when the number is registered on a new phone; a primary logout
    is undocumented).
- **SMS provider: Global SMS** (Israeli, prepaid packages in shekels, no stored card; chosen 2026-10-25 over
  Twilio at ~$0.26/SMS). API host `sapi.itnewsletter.co.il` (no IP allow-list: the API key alone authorizes
  sending), key in Secret `auth-sms`, sender name pre-approved in the account. Israeli numbers only (`+972`).
  Selected by `SMS_PROVIDER=globalsms`; `fake` in development and CI. Spending protection:
  - Prepaid credit only: we can never spend more than what was bought.
  - A global daily SMS cap in our code (`GLOBALSMS_DAILY_CAP`, default 100), plus per-phone and per-IP rate limits. Decided 2026-10-21:
    per-phone / per-IP counters in **Redis** (one atomic Lua script: check every limit, then `INCR` + expiry; a flood is rejected without touching
    Postgres; losing them on a Redis restart is acceptable). A request refused by any limit changes no counter
    (check first, count only what is sent: one Lua script, so two pods can't both take the last slot), and one
    refused by our global daily SMS cap has its counts taken back (nothing was sent); a send the SMS provider
    fails stays counted, whatever the provider's error (the SMS may have gone out). The global daily cap in **Postgres**
    (`sms_daily_usage`, one atomic `UPDATE … SET sent = sent + 1 WHERE … sent < cap RETURNING`): it guards
    money, so it must survive restarts and be exact when two pods race. If Redis is unreachable, auth
    refuses to send codes (fail closed); everything else keeps working.
  - **Development: a fake SMS sender** that logs a masked notice, with the code readable only in dev. Costs ₪0.
- **Tokens:**
  - Short-lived access JWT (≈15 min), signed with an asymmetric key. Public keys are published at `/auth/.well-known/jwks.json`, so chat-service verifies locally.
  - Refresh tokens are opaque and stored hashed. They **rotate on every use**, and reuse signs the device out.
- **Device keypair:** each device generates a keypair and registers its public key. This is the base for E2E and multi-device later.
- **Observability:** JSON logs with `trace_id`, OpenTelemetry traces to Alloy, Prometheus metrics. Phone numbers are always masked in logs.
- **Later:** device attestation (Play Integrity / App Attest) against SMS pumping.

---

## 7. Phases

| # | Phase | Status |
|---|---|---|
| 0 | Local HAProxy + WebSocket playground (docker-compose) | ✅ done |
| 0b | Oracle VCN, VMs, Terraform, k3s cluster (lb + 2 workers), service repos, CI → ghcr → deploy PR → Argo CD | ✅ done |
| 0c | Redis on the cluster (registry + pub/sub infra only) | ✅ done |
| 1 | HTTPS: cert-manager, Let's Encrypt, sslip.io host, HTTP→HTTPS redirect | ✅ done |
| 2 | Sealed Secrets (offline `kubeseal` with `pub-cert.pem`) | ✅ done |
| 3 | `ops` node | ✅ done |
| 4 | Observability: buckets + IAM user (Terraform), Loki, Tempo, Prometheus, Grafana, Alloy | ✅ done (verify objects appear in `chat-logs`; watch request counts) |
| 5 | Postgres for auth + nightly backups | ✅ done (restore drill passed) |
| 6 | Cassandra for chat | ✅ done (restore drill passed) |
| **7** | **Production auth-service** | 🔨 in progress: steps 1–7 and 9 ✅; step 8 ✅ (= phase 8, mobile app), step 10 (QR linking) later |
| **8** | **Mobile app foundation** (first feature: login) | ✅ steps 1–4 (design, skeleton, CI, login, session, end-to-end trace) |
| 9 | Real chat-service messaging | 🔨 steps 1–5 ✅; next: step 6 (fan-out) |
| 10+ | Later items (section 8) | ⏳ |

### Phase 5: Postgres for auth + backups ✅
How to use it: `docs/DATABASE.md`.
1. Terraform `backups.tf`:
   - bucket `chat-backups` (14-day lifecycle),
   - IAM group, user and policy `db-backups` (this bucket only),
   - S3 key outputs `backups_access_key_id` / `backups_secret_access_key`.

   New variables: `backups_user_email` and `backups_max_days`.
2. Namespace `database`, with a Postgres 17 StatefulSet pinned to `ops` (local-path volume 5Gi, 768 MB memory limit).
3. SealedSecrets:
   - `postgres-credentials` (superuser),
   - `auth-db` (DB `auth`, user `auth`, connection URL for auth-service),
   - `db-backups-s3` (bucket key).
4. NetworkPolicy: only auth-service pods and the backup job can reach Postgres on port 5432.
5. Nightly CronJob (03:30 Asia/Jerusalem): `pg_dumpall` | gzip → `rclone` → `chat-backups/postgres/`.
   Restore drill `manual/postgres-restore-test.yaml` (run by hand; `manual/` is not watched by Argo CD).
   It passed on 2026-10-08.
   - Lesson: k3s's network-policy firewall blocks a brand-new pod for a few seconds. Anything that connects at
     startup must retry (the backup job waits up to 60 s; auth-service must too).
6. Docs: `docs/DATABASE.md` (connect, backup, restore).

### Phase 6: Cassandra for chat ✅
How to use it: `docs/CASSANDRA.md`.
1. Cassandra 5.0.9 on `ops` (namespace `chat-db`), 1.5 GB heap, datacenter `dc1`, replication 1 for now.
2. Password login on. Users:
   - `admin` (superuser);
   - `chat_app` (read/write on `chat` only).

   The built-in `cassandra` user is disabled. A NetworkPolicy lets in only chat pods and `chat-db` pods.
3. 7 tables (`manual/cassandra-schema.yaml`). Numbering decided: LWT (section 5.1, with benchmark).
4. Backups: a sidecar in the Cassandra pod. At 00:45 UTC it runs `nodetool snapshot` → tar.gz → `chat-backups/cassandra/`.
   - Lesson: rclone copied into another image needs the CA certificate list too (`SSL_CERT_FILE`).
5. Restore drill (`manual/cassandra-restore-test.yaml`): restores into a temporary Cassandra on a worker and checks a test row.

### Phase 7: Production auth-service
Build steps (each tested and deployed before the next; detail in `auth-service/README.md`):
1. ✅ Skeleton: uv, Python 3.14, async FastAPI layout, JSON logs, DB pool, Alembic, tests, CI, Docker (deployed 2026-10-13).
2. ✅ First tables (`users`, `devices`, `otp_challenges`) + migration 0001 + DB tests in CI
   (auth-service PR #2) + `migrate` init container and `DATABASE_URL` in `k8s/auth.yaml` (chat-infra). Deployed 2026-10-19: tables created in the cluster by the `migrate` init container.
3. ✅ `POST /auth/otp/request` with a fake SMS sender (₪0) + rate limits + daily SMS cap + OTP cleanup job.
4. ✅ (deployed 2026-10-29) `POST /auth/otp/verify` → user + primary device (WhatsApp model, section 6), Telegram-like registration
   (a new phone gets a registration token and must send a display name before the user exists).
5. ✅ (built before step 4) Signing keys (SealedSecret) + access tokens + `jwks.json`.
6. ✅ Refresh tokens: 6a issue at login, rotate, lost-reply retries, reuse detection
   (`POST /auth/token/refresh`); 6b logout, devices list/remove, revoked devices in Redis db 2.
7. ✅ Observability: 7a tracing (OpenTelemetry -> Alloy -> Tempo, `trace_id` in logs);
   7b metrics (`/metrics` scraped by Prometheus).
8. The mobile app against it (phase 8).
9. ✅ Real SMS provider behind a flag (`SMS_PROVIDER`), with all cost guards: Global SMS, live since 2026-10-26.
10. Linking devices by QR (after step 6, needs the primary's access token): up to 4 linked devices, design in
    section 8 "Later" → moved here.

### Phase 8: Mobile app foundation (repo `mobile-app`)
**The real app, not a demo** (decided 2026-11-06): only the login flow for now, but structure, tooling and
tests are the foundation for everything later (chats over WebSocket, local message store, media, push, E2E).
Build steps (each agreed with the owner and merged before the next; detail in `mobile-app/README.md`):
1. ✅ Design, agreed with the owner before code: Expo SDK, navigation, state and server-data handling, API
   client and types, secure token storage, styling, Hebrew + RTL, tests, lint, CI, how to run it on the
   owner's phone at no cost. Then the skeleton (no features) + CI.
   Decided 2026-11-06 (detail: `mobile-app/README.md`): Expo SDK 58 development build (never Expo Go: own
   native code allowed), built locally for free; dev phone = Android (Galaxy S22 Ultra), iOS via the
   simulator (iPhone 6s can't run SDK 58). Expo Router (`Stack.Protected` switches logged-out/logged-in).
   MobX stores in front, TanStack Query core behind (our `MobxQuery` adapter); per-id models for detail
   screens. React 19 `useActionState` for form submits. `openapi-typescript` + `openapi-fetch` from
   auth-service's dev-only OpenAPI schema (snapshot committed). Tokens in expo-secure-store. StyleSheet +
   light/dark tokens; language follows the phone (he/en, fallback en), RTL. Jest + RNTL, ESLint + Prettier,
   TS strict; GitHub Actions job `check` on PRs and on main (x86 runner: Hermes has no Linux Arm binary).
   App name "Walkie Talkie", id `com.jzviagin.chatapp`.
2. ✅ Login: phone → SMS code (`otp/request`, `otp/verify`) → register a new user (display name) →
   tokens in secure storage; sign-out (moved here from step 3). Decided with the owner (2026-11-09…18,
   detail: `mobile-app/README.md` §6–7):
   - One /auth route with a state machine (phone → code → name); "Change number" clears the login and works
     at any time unless the device is locked; the name step has no way back; Android back does nothing on
     the code and name steps.
   - The code step stays in every case: wrong code (tries left), too many tries (field disabled until a new
     code), an expired code ("request a new one"; also the server's `code_expired`). An expired
     registration token starts over at the phone step.
   - Waits from auth-service's answers (`limit`, `retry_after_seconds`, `resend_after_seconds`,
     `Retry-After`) are kept as **send blocks** in secure storage, apart from the login: one device lock
     (`ip_*`, the daily SMS cap) and one wait per number. They outlive sign-in, sign-out and back; a waiting
     number shows its countdown and sends nothing; other numbers are free unless the device is locked. A
     refused request never moves the login on.
   - The code / name step survives closing the app (secure storage, saved automatically after every change);
     deadlines are absolute times on the phone's clock. The user's own number may be shown to them; tokens
     and other people's numbers never.
3. ✅ Session (decided with the owner 2026-11-23…12-03, detail: `mobile-app/README.md` §5, §7):
   - The access token is refreshed only when a request needs it (less than 60 s left, or a `401
     invalid_token`), one refresh at a time; nothing on start, foreground or a timer. The new pair is saved
     before it is used. No answer / `5xx` keeps the session; `401 invalid_refresh_token` or `403
     account_blocked` signs out with a notice (the reason stays in auth-service's log only).
   - Server data through TanStack Query behind MobX stores (`MobxQuery`): refetched when a screen shows it
     again, when the app returns to the foreground and when the network returns; paused offline; retries
     only no-answer and `5xx` (at most twice). Signing out clears the cache.
   - The devices screen (primary only; for now a "Devices" button on the home screen, later Settings →
     Linked devices): name, type, "This phone", last used; remove any device but this phone, after a
     confirmation (`DELETE /auth/devices/{id}`).
4. ✅ End-to-end check: every auth-service call carries the app's `traceparent`; one id finds HAProxy's
   access-log line, auth's trace in Tempo (Postgres / Redis / SMS spans) and auth's log lines (verified on
   production 2026-12-07). The app's own span: "Mobile app observability" (§8).

### Phase 9: Real chat-service
Design decided 2026-12-10 (§4, §5.1, `ARCHITECTURE.md` §5). Build steps, each handed off to the repo's
session and merged before the next:
1. ✅ **auth-service** (deployed and verified 2026-12-15): the device-list cache (`devices:<user_id>`, per-user lock, `device_cache_dirty`, loop
   step, guarded internal endpoint) and the sign-out push to the device's gateway channel.
2. ✅ **chat-service, gateway** (deployed and verified 2026-12-20, image `sha-9071a59547ba`; chat-service
   PRs #3 skeleton + #4 gateway): `/ws`, the `auth` frame (JWKS,
   protocol version), registry `conn:`, holder channel, revoked checks with a local revoked list, token renewal
   and expiry, keepalive, `signed_out`, limits, Redis outage mode (`RedisManager`), metrics on port 9100,
   traces per frame. Contract: `ARCHITECTURE.md` §5.2–5.3, detail `chat-service/docs/GATEWAY.md`.
   - ✅ **Follow-up (auth-service, deployed 2026-12-21, `sha-b885d88fa633`):** `revoked:synced` no longer
     written (the per-minute rewrite of the revoked keys stays); the first Redis call after a restart is retried.
Decided 2026-12-22 (`ARCHITECTURE.md` §5.6): 1:1 only for now, small steps, each tested end to end over the
socket plus Cassandra before the app uses it:
3. ✅ **Prerequisites** (done 2026-12-22): auth-service's devices endpoint answers `404 unknown_user` for an
   unknown user and writes no key (auth-service #19, `sha-43ace3f173b9`); new user check
   `GET /internal/users/{user_id}` → `active` / `blocked` / `404` (auth-service #20, `sha-42895e99a46b`); schema
   (applied and checked 2026-12-22): `payload_ver` on `inbox_by_device` and `messages_by_conversation`, `first_bucket` on
   `conversation_seq` (`manual/cassandra-schema.yaml`).
4. ✅ **chat-service, create** (deployed 2026-12-24, `sha-a6a3ff1170d7`, chat-service #5): `create_conversation
   {user_id}` → `result {conv_id}`; the computed 1:1 id; unknown, blocked and any other non-active user →
   `unknown_user`; a repeat writes nothing. Verified on production
   with two real users.
   - ✅ **Before step 5** (chat-service #6, `sha-f6d1cf48ae9e`, verified on production 2026-12-27):
     `create_conversation` writes `conversations` (`conv_id`, `first_bucket`) instead of `conversation_seq`,
     which is dropped (schema applied and checked 2026-12-27).
5. ✅ **chat-service, send** (deployed and verified on production 2026-12-29, `sha-4e06b2b330d8`, chat-service #7):
   membership check, history write, ✓ = `result {msg_id, order_id}` once the history is
   written; the gateway's frame limit raised to 520 KiB. Verified over the socket with a real token: `result`, a
   resend → a second row with a new `order_id`, `not_member`, `too_large`, `bad_created_at`, `invalid_request` with
   `field`, `trace_id` on every error; refused requests wrote nothing. Why base64, epoch ms, the size limit and
   `sender_device_id`: `docs/decisions/` 0002–0005. Decided 2026-12-25: only one function in chat-service
   reads `conversation_members` ("who is in this conversation?"), so the membership debt (Open issues) stays cheap
   to change; `send` doesn't check whether the other user is blocked or deleted: stored and ✓ as usual.
6. **chat-service, fan-out:** every device of every member (sender's included) gets an inbox row (one conditional
   batch each, §5.1); from now on ✓ only after all inboxes.
   A recipient auth doesn't know (`unknown_user`, a deleted account) = no devices, never a failed send.
7. **chat-service, deliver + sync:** publish to the holders, `deliver` frames, "everything after my cursor",
   cumulative acks.
8. **mobile-app:** existing conversations (created by the tests), send and receive (SQLite store, cursor, acks,
   duplicate rule, outbox). On close 1013 or an HTTP 503 on connect: reconnect later with a jittered backoff.
9. **auth-service lookup + app create:** phone numbers → `user_id` (a list in, from day one; rate-limited:
   batch size, unique numbers per user per day), then "new chat" in the app.
Retry the first Cassandra connection (new pods are blocked for a few seconds).

### Open issues
- **Protocol details:** requests/replies, `create_conversation`, `send` and the `deliver` fields are decided
  (`ARCHITECTURE.md` §5.6). Still to define in step 7: the sync and ack frames.
- **Chat's retry / circuit-breaker rules (steps 4–7):** decided 2026-12-22: the same approach as the gateway's
  `RedisManager` (one generic manager per store, callers only report and decide); Cassandra down → `unavailable`.
- **Conversation membership: accepted debt (owner, 2026-12-25).** `conversation_members` lists the users of every
  conversation, 1:1 included; the owner would rather have a 1:1 defined by the conversation itself (the pair on its
  row, e.g. two user columns in `conversations`) and member lists only for groups. Kept, because it can
  be changed later (`conv_id`s, stored messages and the apps' frames don't change; the pairs are copied from
  `conversation_members`) and it doesn't block groups (they need a member list anyway).
- **Step 6: a device-list fallback in memory?** chat could keep the last `devices:<user_id>` lists it read and
  use them when Redis is down (today the plan is auth's endpoint). Risk: a stale list misses a new device,
  which then gets that message only from history.

---

## 8. Later (not scheduled yet)
- **Left out of the first chat steps on purpose (2026-12-22), none needs a redesign:**
  - Groups (random `conv_id`s, same tables and send path; membership management is new).
  - A server chat-list request and restoring a new device from history (`user_conversations` is already written).
  - Contact sync: the whole address book, new contacts, numbers typed in search, weekly re-checks of numbers
    that weren't registered; results kept on the device.
  - Profile by `user_id` (current name, phone and status): a socket request answered only for users who share a
    conversation with the asker (chat checks, auth answers through an internal endpoint). The app asks when a chat is
    opened and when it returns to the foreground, and keeps the last answer. A deleted user (also auth's
    `unknown_user`, since users are hard-deleted) → "This user is no longer active"; a blocked account is not
    revealed.
  - **Change number (decided 2026-12-25; not built in auth yet):** the app asks, auth verifies the new number by SMS
    and saves it on the **same** `user_id`, so the chats and their history simply continue. Auth then tells
    chat-service (the event is saved with the change and retried until confirmed), and chat-service adds a
    server-made "number changed" message to each of the user's conversations, fanned out like any other message: it
    is in the history, also for new devices, and no app can fake it. In the background and throttled; progress is
    saved, and a retry reuses the same `msg_id` (apps drop duplicates). Cost: one message per conversation. To
    decide then: whether the user chooses who is told (WhatsApp does).
  - Signing up with a new number instead = a new user and a new chat. A recycled number is a new account: never
    merge it with the old one.
  - Recycled numbers in auth: after N days of inactivity a new SMS login creates a new account; later an
    optional PIN.
  - Read receipts: a `read {conv_id, upto_order_id}` request, `last_read` per (conversation, user), pushed to the
    other members (the `order_id` in `deliver` makes it possible). Open: clock skew between pods can mark an
    unseen message as read (`docs/decisions/0001-read-receipts-clock-skew.md`).
  - Media over HTTPS (local JWT check + revoked lookup), referenced from the message payload.
- **Device lists kept inside chat-service** (owner's wish, 2026-12-22, not scheduled): auth pushes every change of
  a user's device list (login, logout, device removed, new primary, refresh-token reuse) to chat-service; chat keeps
  its own cache and on a miss asks `GET /internal/users/{id}/devices`. Replaces `devices:<user_id>` and auth's write
  step and `device_cache_dirty` for it (`ARCHITECTURE.md` §5.4). To design then: the push transport (pub/sub,
  Redis Stream or HTTP), catching up after missed pushes, the per-pod cache; the planned "revocations pushed to
  every pod" stream may carry it.
- **Left out of phase 9 on purpose (2026-12-10), none needs a redesign:**
  - ✓✓ delivery (from the devices' cumulative acks; the inbox rows already hold `msg_id` and
    `sender_device_id`) and read receipts; typing / online.
  - How far back a new device syncs from history; a maximum socket lifetime (e.g. 24 h).
  - A `msg_id` index on the history (Cassandra SAI) when replies / edits need "find message X".
  - Fan-out cost: one conditional write per recipient device (slow ✓ in big groups); commit log later.
  - The gateway becomes its own service and repo.
  - The numbering tests ran on one Cassandra node (replication 1): multi-node Paxos untested.
  - With E2E: senders re-send undelivered messages to a new device key (the server can't), a user-held key
    backup for history, protection against recycled phone numbers.
- **Revocations pushed to every pod (decided 2026-12-18, very important for scale, done later):** today each
  gateway pod fills its local revoked list with a `SCAN` of `revoked:device:*` every 5 min, which walks all of
  db 2 and grows with it; replace it before db 2 grows large (e.g. past ~100k keys). Preferred: a Redis Stream:
  auth `XADD revoked * device_id <id> revoked_at <t>` (trimmed to 17 min); each gateway `XREAD BLOCK` from its
  last id (push and catch-up in one; at start it reads the last 17 min). Alternative: a pub/sub channel plus an
  auth catch-up endpoint `GET /internal/revoked?since=…`. The pod holding a device then closes it itself, so
  `close_device` and auth's `conn:` lookup can go. Rollout: auth first (additive), gateway e2e against auth's
  branch locally, deploy auth then the gateway. `k8s/chat.yaml` already has the `internal-api`
  password (`CHAT_SENDS`, since step 4) if the endpoint is used.
- **Gateway ↔ chat after the split (decided 2026-12-23):** every request from a socket goes as an internal call
  through a load balancer that picks a ready chat pod per call, so "only ready pods" lives in one place; the gateway
  handles only "no chat pod answered" (= chat unavailable). To decide then: a Kubernetes Service (balances per
  connection: kept-alive / HTTP/2 connections stay pinned to a pod that is no longer ready) or an internal HAProxy
  balancing per call (preferred).
- **Bound the gateway's Redis connection pool (at scale):** a mass close releases one `conn:` key per socket at once.
- **Redis availability and size (2026-12-16/18):** Redis redundancy (Sentinel: primary + replica + sentinels;
  the lb VM is the bigger single point of failure); size Redis `maxmemory` to the user and device count so
  `allkeys-lru` never evicts revoked keys.
- **Postgres read replica / automatic failover** (CloudNativePG or Patroni) for auth's database.
- **E2E and accidental sign-out (discussed 2026-12-18):** today every sign-in is a new device id (empty inbox;
  the new device syncs from history). Under Signal-style E2E the history is ciphertext for the old device's key,
  so an accidental sign-out would lose it. Options (combine): (1) keep the device keypair on sign-out; a
  re-sign-in proves the key (signed challenge) and auth returns the same device id, so the device gets its own
  inbox back (a SIM-swap attacker on another phone has no key → still a new device; "sign out" then no longer
  wipes the phone: add a separate "sign out and erase"); (2) an encrypted key/history backup (password or
  recovery key; forgotten = history lost, like WhatsApp); (3) transfer from another linked device. With (1) a
  reused id must pass the revoked checks: store the revocation time in `revoked:device:<did>` and refuse only
  tokens with `iat` before it (a contract change for both services).
- **Suggested by the auth-service session (2026-12-14, owner to decide):** Postgres
  `idle_in_transaction_session_timeout` (e.g. 60 s), so a connection abandoned inside a transaction never holds
  locks forever; a NetworkPolicy so only the ingress, chat pods and Prometheus can reach auth pods (a leaked
  internal password is then useless from any other pod).
- **Before any public launch:** a real domain behind Cloudflare (free plan) for DDoS protection, HAProxy rate
  limits, and connection caps.
- Push notifications (FCM / APNs) as the doorbell.
- Redpanda commit log, fan-out and push workers.
- Groups (fan-out through `conversation_members`).
- Multi-device sync.
- **Linking devices by QR code** (now planned as phase 7 step 10; design notes): the new device calls
  `POST /auth/link/start` and shows a QR with a short-lived single-use pairing token (later also its public
  key); the signed-in phone scans it and calls `POST /auth/link/approve`; the server creates the device and
  the new device receives its tokens (long-poll/poll). No SMS cost, approval comes from a trusted device,
  fits E2E key sharing. Needs a `device_links` table and probably `devices.linked_by_device_id`;
  new devices get `role = linked`; max 4 active linked devices per user.
- **Profile pictures:** upload to object storage (private bucket), store the key in `users.avatar_key`,
  serve via short-lived signed URLs (media service or auth-service).
- E2E encryption (Signal-protocol style; server stores ciphertext only).
- Media service: pictures, voice memos, video, stored in object storage with presigned URLs.
- Web client.
- Ops hygiene:
  - Ubuntu updates with node reboots, one node at a time (drain → reboot → uncordon).
  - Monitoring object-storage request counts.
  - Alerting in Grafana.
- Autoscaling of pods. Node autoscaling and migration to AWS are only for if we ever leave the free tier.
- **No multi-region for now** (decided 2026-11-20): users are in Israel, like the cluster. Voice/video calls
  later as signaling over the existing socket plus media servers near the users (TURN, SFU), independent of
  chat.
- **Mobile release builds + over-the-air updates:** a release APK and `expo-updates` with EAS Update (free
  plan: 1,000 monthly active users, free Expo account). iOS device builds and iOS push need the paid Apple
  Developer Program: decide before push notifications.
- **Mobile app observability (debugging production):** crash reports and JavaScript errors with stack traces,
  masked app logs, and traces that continue into the backend (`traceparent` on API calls: app → ingress →
  auth in Grafana). Free only; never tokens, codes or full phone numbers. To decide then: our own stack
  (needs a public, rate-limited Alloy/OTLP endpoint through the ingress: an infra change) or a hosted crash
  reporter with a hard-capped free tier. The `traceparent` part is done (phase 8 step 4); what's left is the app's own spans, errors and logs.

---

## 9. Change log
| Date | Change |
|---|---|
| 2026-10-08 | First version of this plan. Decided: Postgres for auth only; Cassandra for all chat data including server-side history. Phase 5 rescoped to auth DB + backups; new phase 6 for Cassandra. |
| 2026-10-08 | Phase 5 done: Postgres on ops, NetworkPolicy, nightly `pg_dumpall` backup to `chat-backups`, restore drill passed. Added `docs/DATABASE.md` and the `manual/` folder for hand-run jobs. |
| 2026-10-09 | Phase 6 done: Cassandra 5.0.9 on ops, users + NetworkPolicy, 7 chat tables, numbering decided (LWT, benchmarked), nightly snapshot backup sidecar, restore drill passed. Added `docs/CASSANDRA.md`. |
| 2026-10-18 | Auth design recorded (stack, layers, tokens, tables). Phase 7 step 1 done. Added `docs/ARCHITECTURE.md` and per-repo Claude Code context (CLAUDE.md + SessionStart hook loading chat-infra docs). `main` protected in all repos (PRs only, admins included). QR device linking and profile pictures added to Later. |
| 2026-10-19 | `k8s/auth.yaml`: auth pods get `DATABASE_URL` from Secret `auth-db`; new `migrate` init container runs `alembic upgrade head` before the app (same image, both tags bumped by the auth-service pipeline). `DATABASE.md` gains a schema-migrations section. |
| 2026-10-19 | Phase 7 step 2 done: migration 0001 applied in the cluster (`users`, `devices`, `otp_challenges` in database `auth`) by the `migrate` init container (auth-service#2, chat-infra#7). |
| 2026-10-21 | Rate limits decided: per-phone / per-IP in Redis (db 1, auth may now reach Redis; `REDIS_URL` in `k8s/auth.yaml`), global daily SMS cap in Postgres (`sms_daily_usage`); fail closed if Redis is down. |
| 2026-10-21 | Client IP was lost (apps saw 10.42.0.1): HAProxy ingress Service set to `externalTrafficPolicy: Local` (cloud-init file + the live manifest on the lb VM), needed for per-IP rate limits. |
| 2026-10-21 | Edge rate limit: HAProxy ingress allows 200 requests / 10 s per client IP on all routes (429 above). Generous because of carrier-grade NAT; auth-service keeps its own per-phone / per-IP / daily-cap limits. Cloudflare still planned before public launch for real DDoS. |
| 2026-10-21 | New SealedSecret `auth-otp` (`OTP_PEPPER`) wired into the auth app container, for phase 7 step 3 (codes stored only as HMAC). Pod network confirmed as the k3s default `10.42.0.0/16` (auth-service will trust only that range for `X-Forwarded-For`). |
| 2026-10-25 | SMS provider: Global SMS (Israeli, prepaid packages) instead of Twilio (~$0.26/SMS). New SealedSecret `auth-sms` (`SMS_API_KEY`); not used by pods yet. A test call from home got 403, probably an IP allowlist on the key: provider setup (and the cluster's outgoing IP) still to finish. |
| 2026-10-26 | Real SMS is live via Global SMS: `k8s/auth.yaml` sets `SMS_PROVIDER=globalsms` and `GLOBALSMS_API_KEY` (Secret `auth-sms`). auth-service uses the `sapi.itnewsletter.co.il` host, which isn't IP-restricted, so no allow-list for the cluster is needed (the 403 of 2026-10-25 was the IP-restricted `api` host). |
| 2026-10-27 | Phase 7 steps 3 and 5 done (5 built before 4). New SealedSecret `auth-jwt` (`JWT_PRIVATE_KEY`, Ed25519) wired into the auth app container; `jwks.json` is live (`kid` = RFC 7638 thumbprint, cached 5 min). Rotation procedure in `ARCHITECTURE.md` 5.1. Step 4 (verify + register) next. |
| 2026-10-28 | Device model decided: WhatsApp-style. One primary phone per user logs in by SMS (a new SMS login replaces it); up to 4 linked devices only by QR (phase 7 step 10, after refresh tokens). Step 4 prepares `devices.role` + one-active-primary unique index, accepts only `ios`/`android` for SMS login, and the cleanup job deletes revoked devices after ~30 days. Section 6 SMS provider text updated (Global SMS, not Twilio); step 9 ✅. |
| 2026-10-29 | Phase 7 step 4 done: otp/verify + register (Telegram-like registration token), WhatsApp primary-device model live (migrations 0003, 0004). Deploy job's `INFRA_REPO_TOKEN` had expired and was replaced. |
| 2026-10-30 | Phase 7 step 6a: refresh tokens (`refresh_tokens`, migration 0005; `POST /auth/token/refresh`). The device is the chain; lost replies retry safely; a reused replaced token signs the device out. Open issue recorded: token refresh on open WebSockets (phase 9). (auth-service) |
| 2026-11-02 | Phase 7 step 6b: `POST /auth/logout`, `GET/DELETE /auth/devices` (WhatsApp model: only the primary manages devices). Revoked devices published in a new Redis db 2 shared by the services (`revoked:device:<id>`, 17 min; marker `revoked:synced`), rewritten every minute by auth; chat-service reads it and accepts on a Redis outage. `k8s/auth.yaml`: `SHARED_REDIS_URL`. (auth-service, chat-infra) |
| 2026-11-03 | Phase 7 step 7a: auth-service traces every request with OpenTelemetry (FastAPI, SQLAlchemy, redis, httpx instrumentations) to Alloy -> Tempo; log lines carry `trace_id`. `k8s/auth.yaml`: `OTEL_EXPORTER_OTLP_ENDPOINT`. (auth-service, chat-infra) |
| 2026-11-04 | Phase 7 step 7b: auth-service serves Prometheus metrics at `/metrics` (requests by route/status, latency histogram, OTP/SMS/login/refresh/revocation/background-job counters); `k8s/auth.yaml` pod annotations `prometheus.io/scrape|port|path` (the chart's default `kubernetes-pods` job scrapes them). (auth-service, chat-infra) |
| 2026-11-06 | Phase 8 renamed from "Dummy Expo app" to **Mobile app foundation**: the real app, starting with only the login flow. New repo `mobile-app` (CLAUDE.md + SessionStart hook loading these docs, like the services; it hands chat-infra changes to the chat-infra session instead of editing them). (chat-infra, mobile-app) |
| 2026-11-06 | Phase 8 step 1 done: mobile-app design agreed and recorded in its README (Expo SDK 58 development build, Expo Router, MobX + TanStack Query core, useActionState, OpenAPI-generated types, secure-store tokens, he/en + RTL, light/dark) and the skeleton merged with CI job `check` on PRs and main. Release builds + expo-updates and mobile app observability (crash reports, logs, traces into the backend) added to Later. (mobile-app, chat-infra) |
| 2026-11-12 | auth-service: clearer OTP answers for the login screen. A 429 names the limit (`resend_cooldown`, `phone_hour`, `phone_day`, `ip_hour`, `ip_day`) with `retry_after_seconds`; the daily-cap 503 sends `Retry-After`; `otp/verify` adds `too_many_attempts` (5th wrong try onward) and `attempts_left` / `resend_after_seconds` on code errors. Refused requests are no longer counted. ARCHITECTURE §5.5: errors may carry machine-readable fields. (auth-service#14) |
| 2026-11-19 | auth-service: the `otp/request` 202 names the limit behind a long wait (`limit`: `phone_hour` / `phone_day` / `ip_hour` / `ip_day`, as in the 429; absent on a plain cooldown), so clients can tell a number's wait from the network's. ARCHITECTURE §5.5: success answers may carry machine-readable fields too. (auth-service#15) |
| 2026-11-19 | Phase 8 step 2 done: the mobile app signs in by SMS code against auth-service (register for a new number, tokens in secure storage, sign-out). Login rules recorded in phase 8 item 2: the code step stays, waits from auth-service's 429/503/verify answers kept per number and per device and across restarts. (mobile-app#2) |
| 2026-11-20 | Phase 9 messaging design revised (from the mobile-app instant-sign-out handoff): inbox numbers taken in the same atomic write as the inbox row (static `last_seq`, conditional batch), fixing a message-loss bug in the counter-first design; devices never skip a missing number (test before phase 9). A gateway (pure socket router, one message at a time per device, ✓ = stored) as a separate module of chat-service, split out later; deliveries and sign-outs via the device's holder channel (registry + channels in Redis db 2, no broadcast). Open: `msg_id` dedup, ✓✓ delivery, gateway details. No multi-region for now. (chat-infra) |
| 2026-12-02 | Development workflow defined once for all repos: Claude Code plugin `chat-workflow` in chat-infra (orchestrator skill `/chat-workflow:task`; agents coder, reviewer, e2e; general rules printed at session start). Each repo enables it in `.claude/settings.json` and installs it once per clone. (chat-infra) |
| 2026-12-03 | Phase 8 step 3 done: the mobile app refreshes its access token only when a request needs it (one at a time, saved before use; signed out with a notice on `invalid_refresh_token` / `account_blocked`), loads server data through TanStack Query behind MobX stores (refetch on foreground and reconnect, paused offline), and lists and removes devices (primary only). (mobile-app#3, #4, #6, #7) |
| 2026-12-03 | **Cluster lost and rebuilt.** Oracle deleted all 4 VMs on 2026-11-23: the account's Always Free Ampere A1 limit is 2 OCPU / 12 GB (Limits page), the cluster used 4 / 24 (designed to an outdated allowance), which only ran on trial credits; the trial ended 2026-10-25 and Oracle reclaimed everything above Always Free 30 days later (emails + audit log: only Oracle services acted). Kept: git, buckets with backups up to Nov 23, the Sealed Secrets key backup. Rebuilt on 2 VMs (lb: apps + platform; ops: databases + observability), 2 auth + 2 chat pods on lb, Cassandra heap 1 GB, Terraform free-tier guard 2 / 12, `worker_count` 0. New public IP → new sslip.io host. (chat-infra) |
| 2026-12-03 | Recovery path: Oracle deleted the VMs but **kept their boot volumes** (4 × 50 GB, which blocked new VMs: 200 GB free limit). The 2 worker volumes were deleted; `chat-lb` and `chat-ops` restart from their old boot volumes (new Terraform variables `lb_boot_volume_id` / `ops_boot_volume_id`; no cloud-init on an existing disk), so the cluster, its data and the Sealed Secrets key come back as they were on Nov 23. (chat-infra) |
| 2026-12-06 | **Back to 4 VMs.** The 2-VM rebuild could not start ("Out of host capacity" for days) until the account was upgraded to Pay As You Go (2026-12-03); `chat-lb` / `chat-ops` then came back from their old boot volumes with all data. A paid tenancy gets 3,000 OCPU-hours / 18,000 GB-hours of A1 free per month (OCI price list; the Always Free docs say 1,500 / 9,000 for free tenancies), enough for 4 × 1 OCPU / 6 GB; 4 VMs ran 2 days at €0 in a billing test. Undone the 2-VM changes: 2 workers, auth / chat back on the workers (spread), Cassandra heap 1.5 GB, guard 4 / 24. New lb IP 158.178.250.154 → host `jzviagin-chat-app.158-178-250-154.sslip.io`. To go back to 2 VMs: revert this change. Watch: A1 cost must stay €0 after ~Dec 20 (it would start then if the free amount were 1,500 / 9,000). (chat-infra) |
| 2026-12-07 | **k3s version pinned.** The setup scripts installed k3s without a version, so VMs got the newest k3s on the day they were created: the workers created on 2026-12-06 got v1.37.3+k3s1 while lb / ops run v1.36.4+k3s1 (an agent newer than the server is not supported). New Terraform variable `k3s_version` (`v1.36.4+k3s1`) used by `server.yaml` and `agent.yaml`; the 2 workers downgraded in place to v1.36.4+k3s1. To upgrade k3s later: change `k3s_version`, then upgrade the running nodes, lb first. (chat-infra) |
| 2026-12-07 | mobile-app points release builds at the new host `jzviagin-chat-app.158-178-250-154.sslip.io` (`.env.production`). First test of the restored cluster from the app: an SMS sign-in on the owner's phone against prod worked (real SMS, code verified, signed in), so the restored SMS key, OTP pepper and JWT signing key are good. (mobile-app#10) |
| 2026-12-07 | HAProxy access logs: one line per request on stdout (HelmChart `controller.config` `syslog-server`, cloud-init + live manifest) with the request's `traceparent` captured (`haproxy.org/request-capture` in `k8s/ingress.yaml`), shipped to Loki by Alloy. For phase 8 step 4: a trace id from the app finds HAProxy's line too, also for requests HAProxy answered itself (429/503). HAProxy spans (OpenTelemetry filter: HAProxy 3.4+ and a custom build; ours is 3.2 without it) not now. (chat-infra) |
| 2026-12-08 | Phase 8 step 4 done: the mobile app sends a W3C `traceparent` (new id per request, flag `01`, ids from `expo-crypto`) on every auth-service call; development builds log each call's trace id. Verified on production: 7 calls each found by trace id in HAProxy's line, Tempo and auth's logs. The app's own span comes with "Mobile app observability". (mobile-app#11) |
| 2026-12-08 | Stress test of the phase 9 inbox write (`last_seq` N→N+1 + the message in one conditional batch): `manual/cassandra-inbox-atomic-test.yaml`, a manual job like the phase 6 benchmark (scratch table, dropped at the end). Dry run on a local Cassandra 5.0.9: atomic, and it catches two deliberately broken versions. The run on our cluster follows. (chat-infra) |
| 2026-12-09 | Inbox restart design: `device_inbox_seq` (a backup counter written separately, which could be ahead → a permanent hole, or behind → a reused number and a lost message) replaced by a second static column `inbox_id`; both expire with the messages, and after expiry the next writer starts a new inbox (new id, number 1); devices send their inbox id and reset their cursor on a mismatch. New test `manual/cassandra-inbox-expiry-test.yaml` (local dry run: RESTART OK, 2 broken versions caught; TWCS deletes expired files). Atomic test on our cluster: ATOMIC OK (HOT 85 msg/s, MANY 705 msg/s). `device_inbox_seq` unused (drop it in phase 9's schema change). (chat-infra) |
| 2026-12-09 | Inbox expiry test on our cluster: RESTART OK (22 inboxes with 21 restarts, 4,940 messages, the simulated device received every one once and in order). The phase 9 numbering design (number + message in one conditional batch, new inbox after expiry) is proven on the cluster. Next: the open phase 9 questions. (chat-infra) |
| 2026-12-10 | Phase 9 design finished. Device list for fan-out owned by auth-service (`devices:<user_id>` in Redis db 2, per-user lock, dirty table + per-minute retry, guarded fallback endpoint); chat-service's `devices_by_user` and `device_inbox_seq` dropped. Tokens renewed on the socket, expiry checked on every frame and delivery; revoked checks on every message and every minute; keepalive; protocol version; no server-side dedup (apps drop known `msg_id`s per conversation). Build steps listed in §7 phase 9. (chat-infra) |
| 2026-12-14 | Phase 9 step 1 (auth-service): `devices:<user_id>` written after every device change (per-user advisory lock, `device_cache_dirty` + per-minute retry, circuit breaker), internal endpoint `GET /internal/users/{id}/devices` (`X-Internal-Token`, a list of accepted passwords for rotation, 50/s per pod), sign-out push on `gateway:<gateway_id>` (`{"type":"close_device"}`). New SealedSecret `internal-api`; `REDIS_URL`, `SHARED_REDIS_URL`, `INTERNAL_API_TOKENS` now required by auth. New workflow rule: one entry point per kind of change. (auth-service, chat-infra) |
| 2026-12-15 | Phase 9 step 1 done: auth-service `sha-fa7620ee63aa` live. Verified on production: the internal endpoint answers `401` without the password and `200 {"device_ids":[...]}` with it (and writes `devices:<user_id>`, TTL 86400); a sign-in rewrote the user's key with the new device without any endpoint call. Next: step 2, the gateway in chat-service. (chat-infra) |
| 2026-12-18 | Phase 9 step 2 built (chat-service PRs #3, #4): the gateway (`/ws`, JWKS check, `conn:` registry, holder channel, sign-outs, renewal/expiry, limits, metrics on 9100, traces per frame). All Redis access through one generic `RedisManager` (open after 3 failures, a broken pub/sub connection or a lost probe; outage mode = forward only tokens < 120 s old, ends when Redis is back + one `resync`). Each gateway pod keeps a local revoked list (checks, `close_device`, `SCAN` at startup and every 5 min), so revoked devices stay refused while Redis is down or after it lost its data; `revoked:synced` is no longer read (auth stops writing it next). `k8s/chat.yaml`: `SHARED_REDIS_URL`, OTLP endpoint, metrics port 9100 + scrape annotations, startup probe 150 s; old `REDIS_URL`/`INSTANCE*`/`NODE_NAME` removed. Planned: revocations pushed to every pod (stream) before scale; Redis Sentinel and sizing; E2E sign-out notes. (chat-service, chat-infra) |
| 2026-12-20 | Phase 9 step 2 done: the gateway is live (chat-service `sha-9071a59547ba`). Verified on production: no `auth` frame → `auth_timeout`, close 4001; a bad token → `invalid_token`, close 4002; with a real token: `auth_ok`, `pong`, renewal → `auth_ok`, `send` → `unavailable` (the chat module is a stub), a second socket for the same device → `replaced` on the first; `/healthz` 200; metrics on port 9100 from both pods, Prometheus `up` = 1 for both; frame traces in Tempo (`service.name = chat-service`). Not tested yet: renewal with a newer token (the app will), the 4006 close code itself. Billing: A1 still €0 after 1,613 OCPU-h / 9,677 GB-h this month (past the 1,500 / 9,000 of free tenancies), so the 3,000 / 18,000 allowance of Pay As You Go accounts applies; other charges ~€0.18 (mostly Object Storage requests). Next: the auth-service follow-up, then step 3. (chat-infra) |
| 2026-12-21 | Phase 9 step 2 follow-up done: auth-service `sha-b885d88fa633` no longer writes `revoked:synced` (gone from code, Redis and docs; the per-minute rewrite of `revoked:device:*` stays, the gateway's local revoked list relies on it) and retries the first Redis call after a dropped connection. Next: step 3, conversations (chat-service). (auth-service, chat-infra) |
| 2026-12-22 | Chat module design (phase 9 steps 3–9, `ARCHITECTURE.md` §5.6): 1:1 only for now; every chat action over the socket (the gateway stays the only token check; generic request → `result`/`error` by `ref`, `unknown_type`); the 1:1 `conv_id` is computed from the sorted pair (UUIDv8, SHA-256, a fixed namespace); `create_conversation` refuses unknown users (auth `404 unknown_user`) and never resets the numbering; messages are `payload_ver` + an opaque payload (≤ 512 KiB; frames after `auth` → ~600 KiB); history bucket by server time, first bucket stored; fan-out includes the sending device; `deliver` carries the conversation `seq` (read receipts later). Steps: prerequisites, create, send, fan-out, deliver + sync, app, lookup by phone. Schema: `payload_ver`, `first_bucket`. Later list: groups, contact sync, profile by id, changed and recycled numbers, read receipts, media. (chat-infra) |
| 2026-12-22 | Phase 9 step 3 done. auth-service #19 (`sha-43ace3f173b9`): the devices endpoint answers `404 unknown_user` for an unknown user, writes no key and deletes a stale one; every write path checks the user exists under its lock. auth-service #20 (`sha-42895e99a46b`): new `GET /internal/users/{user_id}` → `200 {user_id, status: active|blocked}` / `404 unknown_user`, Postgres only; one per-pod 50/s limit shared by all `/internal/*`. Schema: `payload_ver` and `first_bucket` applied and checked. Later list: device lists kept inside chat-service. Next: step 4, `create_conversation`. (auth-service, chat-infra) |
| 2026-12-24 | Phase 9 step 4 done: `create_conversation` live (chat-service #5, `sha-a6a3ff1170d7`), the first chat feature on Cassandra and the first to call auth's internal API. `k8s/chat.yaml`: Cassandra login (Secret `chat-db`), `INTERNAL_API_TOKEN` (Secret `internal-api`), `/livez` for startup and liveness, `/healthz` for readiness only (3 misses). Chat unavailable for 10 s → sockets closed with 1013. Verified on production: both pods ready, no restarts, 82 MiB each (limit 256); auth accepts chat's password; over the socket with real tokens: a chat between two users (a repeat gives the same id) and one with yourself (rows checked in Cassandra), `unknown_user`, `invalid_request`. New open issue: rethink conversation membership, preferably before step 5. (chat-service, chat-infra) |
| 2026-12-25 | Decisions before phase 9 step 5: conversation membership stays as it is (accepted debt: changeable later, no obstacle for groups; one function in chat-service reads `conversation_members`). `send` doesn't check blocked or deleted recipients; an unknown recipient counts as "no devices". Later: the app asks for a profile when a chat is opened ("This user is no longer active"); a changed number stays on the same user and chat-service adds a server-made "number changed" message to each of their chats. (chat-infra) |
| 2026-12-25 | Messages in a conversation are ordered by server time (`order_id`, a UUIDv7 made by chat-service) instead of a counter: no conditional write per message and no per-group speed limit; messages milliseconds apart may swap. Schema: new `message_history` and `conversations`, `order_id` on `inbox_by_device`; `messages_by_conversation` dropped (never used); `conversation_seq` goes once `create_conversation` writes `conversations`. Contract: `send` answers and `deliver` carries `order_id` instead of `seq`. (chat-infra) |
| 2026-12-27 | `create_conversation` writes `conversations` (`conv_id`, `first_bucket`) instead of `conversation_seq` (chat-service #6, `sha-f6d1cf48ae9e`); verified on production: a new 1:1 chat wrote its `conversations` row (`first_bucket` 202612) and both member rows. `conversation_seq` dropped (`manual/cassandra-schema.yaml`; applied and checked on production the same day). Two test self-chats from 2026-12-24 that had members but no `conversations` row were deleted by hand. Note: a repeated `create_conversation` writes nothing when the members exist, so it never fills in a missing `conversations` row. (chat-service, chat-infra) |
| 2026-12-29 | Phase 9 step 5 done: `send` live (chat-service #7, `sha-4e06b2b330d8`, chat-infra #78): membership check, history write, ✓ = `result {msg_id, order_id}`. Verified on production over the socket with a real token: a send → `result`; a resend of the same `msg_id` → a second row with a new `order_id`; unknown conv → `not_member`; 524,292 base64 characters → `too_large`; +25 h → `bad_created_at`; a uuid4 `msg_id` and bad base64 → `invalid_request` with `field`; every error carries `trace_id`; `message_history` held exactly the 2 rows, refused requests wrote nothing. Contract details (`ARCHITECTURE.md` §5.2, §5.6): `payload` = standard padded base64, at most 524,288 characters (512 KiB of text, ≈ 384 KiB decoded), checked before decoding, empty accepted; `created_at` = epoch ms UTC (integer), ±24 h; gateway frame limit after `auth` 520 KiB (was ~600 KiB); `invalid_request` carries `field`; `msg_id` must be a UUIDv7; a non-member or unknown conv → `not_member`. Known effect: a gateway timeout after the row was stored → a second row on resend (apps drop it by `msg_id`). New `docs/decisions/` (one record per discussion; rule in CLAUDE.md and the workflow rules) with 0001 read receipts and clock skew (open), 0002 base64 payload, 0003 `created_at` as epoch ms, 0004 message size limit, 0005 `sender_device_id` in history. PLAN §5.1 sketch matches the schema. (chat-service, chat-infra) |
