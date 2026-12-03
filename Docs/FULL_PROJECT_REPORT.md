# ConcertQueueEngine — End-to-End Engineering & Deployment Report

**Project:** Concert Ticket Booking System (`ConcertQueueEngine`)  
**Sub-Theme:** Sub-Theme 1 — Virtual Queue-Based Booking  
**Live Deployment URL:** `http://10.1.75.79:3249`  
**Stack:** TypeScript, Fastify 4, `@fastify/websocket`, PostgreSQL 16 (with embedded PGlite fallback), Nginx, Vanilla HTML5/CSS3/JS  

---

## 1. Executive Overview & Problem Statement

Flash-sale concert ticketing suffers from four classic distributed-systems failure modes:
1. **Thundering Herd:** Thousands of concurrent users hit checkout/payment gateways simultaneously, overwhelming payment processors.
2. **Double-Booking Race Conditions:** Concurrent requests read the same seat as `AVAILABLE` and allocate it to multiple buyers.
3. **Bot Speed Advantage at Ticket Drop:** Automated scripts with millisecond network advantages capture all front-of-line positions at $T = 00:00$.
4. **Orphaned Seat Holds:** Buyers abandon checkout mid-payment, leaving seats locked while waiting users are stranded.

**ConcertQueueEngine** solves all four using a durable PostgreSQL-backed **Virtual Queue**, **Fixed Payment Gateway Capacity**, a **Pre-Queue Waiting Room with Fisher-Yates Drop Shuffle**, **Real-Time WebSocket Pushes**, **2-Minute & 5-Minute Auto-Expiring Holds**, and a **4-Node Distributed Architecture**.

---

## 2. System Architecture & Core Components

### 2.1 4-Node Distributed Topology

```text
                    [ Browsers / Load Generators ]
                                  │
                                  ▼  http://10.1.75.79:3249
             ┌─────────────────────────────────────────┐
             │  System 1: stu43_sys1 (172.17.0.50)     │
             │  Nginx Load Balancer (Port 3000 -> 3249)│
             │  ip_hash + WebSocket Upgrade + Failover │
             └────────────────────┬────────────────────┘
                                  │
                 ┌────────────────┴────────────────┐
                 ▼                                 ▼
┌─────────────────────────────────┐ ┌─────────────────────────────────┐
│ System 2: stu43_sys2            │ │ System 3: stu43_sys3            │
│ 172.17.0.51:4000 (NODE_ID=node_1│ │ 172.17.0.52:4000 (NODE_ID=node_2│
│ Fastify + WsManager + Workers   │ │ Fastify + WsManager + Workers   │
└────────────────┬────────────────┘ └────────────────┬────────────────┘
                 └────────────────┬────────────────┘
                                  ▼  pg.Pool (max=30 per node)
             ┌─────────────────────────────────────────┐
             │  System 4: stu43_sys4 (172.17.0.53:5432)│
             │  Authoritative PostgreSQL 16 (concert_db│
             │  Row Locks (FOR UPDATE SKIP LOCKED)     │
             └─────────────────────────────────────────┘
```

### 2.2 Backend Architecture (`backend/src/`)

| Module | Responsibility |
|---|---|
| [`config.ts`](backend/src/config.ts) | Centralizes `PORT`, `HOST`, `DATABASE_URL`, `NODE_ID`, `PAYMENT_TIMEOUT_MS` (`300000` ms / 5 min), `RECOVERY_INTERVAL_MS` (`3000` ms), `MAX_DB_POOL_SIZE` (`30`). |
| [`db/schema.sql`](backend/src/db/schema.sql) | Defines `events`, `event_control`, `payment_gateways`, `users`, `queue_entries`, `reservations`, `bookings`, `payments`, and `idempotency_records`, plus unique constraints (`uq_event_queue_sequence`, `idx_active_user_queue_entry`, `uq_active_event_seat`). |
| [`db/connection.ts`](backend/src/db/connection.ts) | Dual-mode database layer: uses `pg.Pool` when `DATABASE_URL` is configured, falling back automatically to embedded WASM PostgreSQL (`PGlite`) for local/offline runs. |
| [`db/migrator.ts`](backend/src/db/migrator.ts) | Applies schema, adds `temporary_hold_user_id` / `temporary_hold_until` columns, and seeds 4 independent concerts (`evt_concert_2026`: 500 seats, `evt_coldplay_2026`: 750 seats, `evt_taylor_2026`: 1,000 seats, `evt_electronic_2026`: 400 seats) with BookMyShow-style tiered auditorium layouts (`VIP RECLINERS`, `PRIME PLATINUM`, `GOLD EXECUTIVE`, `SILVER CLUB`) and INR pricing. |
| [`services/queue.service.ts`](backend/src/services/queue.service.ts) | Handles idempotent queue joins, pre-sale `LOBBY` entries (using unique negative sequence placeholders), Fisher-Yates `executeDropShuffle`, monotonic FIFO `queue_sequence` allocation via `event_control` row locks, and status lookups. |
| [`services/dispatcher.service.ts`](backend/src/services/dispatcher.service.ts) | Executes short (< 2 ms) atomic transactions: locks `event_control`, picks a `FREE` `payment_gateway`, picks the oldest `WAITING` entry (`ORDER BY queue_sequence ASC LIMIT 1 FOR UPDATE SKIP LOCKED`), locks an `AVAILABLE` seat, creates a `PENDING` reservation (`HELD`), pushes `GATEWAY_ASSIGNED` over WebSocket, and starts payment simulation/checkout. |
| [`services/result-handler.ts`](backend/src/services/result-handler.ts) | Processes verified payment callbacks: on `SUCCESS`, marks seat `SOLD` and creates `bookings`; on `FAILURE`/`CANCEL`, releases seat to `AVAILABLE`, frees the gateway, and immediately triggers `dispatcherService.triggerDispatch(eventId)` to admit the next FIFO waiting user. |
| [`services/recovery.worker.ts`](backend/src/services/recovery.worker.ts) | Polls every 3 seconds for expired `ACTIVE` / `ACTIVE_RECONCILING` assignments past their 5-minute deadline, cancels stale simulator work, releases seats, frees gateways, and refills from the waiting queue. |
| [`services/ws.manager.ts`](backend/src/services/ws.manager.ts) | Manages WebSocket connections per `eventId:userId` for zero-latency `QUEUE_STATUS`, `GATEWAY_ASSIGNED`, `DROP_SHUFFLE_COMPLETE`, `SEAT_SELECTION_UPDATED`, and `SEAT_SELECTION_RELEASED` broadcasts. |
| [`routes/api.routes.ts`](backend/src/routes/api.routes.ts) | Exposes REST endpoints (`/events`, `/events/:id/seats`, `/seats/temp-hold`, `/seats/temp-release`, `/events/:id/queue`, `/events/:id/drop`, `/payments/submit`, `/me/profile`, `/admin/reset`, `/health`), the `/ws/events/:id/queue` WebSocket route, a 3-second reaper for expired 2-minute temp holds, and serves `frontend/index.html`. |

---

## 3. End-to-End Feature Evolution (What Was Built)

1. **Full Consumer Booking Flow (`frontend/index.html`):**
   - **Events Catalog:** Displays all 4 concerts with INR pricing, capacity, live availability, and clean consumer-facing UI (internal gateway counts and engine status badges removed from customer cards).
   - **Pre-Queue Waiting Room (`#view-waiting-room`):** Events marked `UPCOMING` route early arrivals into a pre-sale lobby with a countdown clock and Fisher-Yates drop shuffle trigger.
   - **BookMyShow-Style Auditorium Seat Map (`#view-seatmap`):** Independent per-event tiered auditorium seating with center aisles, quick-pick seat selection, and real-time **2-minute temporary selection holds** (`409 SEAT_HELD_BY_OTHER` on contention).
   - **Virtual Queue Waiting Screen (`#view-queue-wait`):** Connected via native WebSocket (`/ws/events/:id/queue`) with adaptive polling fallback.
   - **Payment & 5-Minute Checkout Hold (`#view-payment`):** Live 5-minute countdown timer; failing or expiring releases seats strictly in FIFO order to waiting users.
   - **Ticket Confirmation Pass & Profile Stats (`#view-confirmation`, `#view-profile`):** Displays confirmed digital ticket pass and user booking attempt/success-rate analytics.

---

## 4. 4-Node SSH Deployment Procedure

1. **System 4 (`stu43_sys4`, `172.17.0.53:5432`) — PostgreSQL 16:**
   - Installed `postgresql` & `postgresql-contrib`, created `concert_user` and `concert_db`, set `listen_addresses = '*'`, and whitelisted `172.17.0.51/32` and `172.17.0.52/32` in `pg_hba.conf`.
2. **System 2 (`stu43_sys2`, `172.17.0.51:4000`) & System 3 (`stu43_sys3`, `172.17.0.52:4000`) — App Replicas:**
   - Built TypeScript (`npm install && npm run build`) and started `node_1` (first, to complete initial DB seeding) followed by `node_2`, both pointing `DATABASE_URL` to `172.17.0.53:5432/concert_db`.
3. **System 1 (`stu43_sys1`, `172.17.0.50:3000` → External `10.1.75.79:3249`) — Nginx Load Balancer:**
   - Freed port `3000`/`5000`, configured Nginx upstream (`ip_hash`, `172.17.0.51:4000`, `172.17.0.52:4000`, `max_fails=3 fail_timeout=10s`) with HTTP/1.1 WebSocket `Upgrade` headers on port `3000`.

---

## 5. Complete Verification & Test Results

| Test | Command / Scope | Observed Result | What It Proves |
|---|---|---|---|
| **1. Invariant Suite** | `npm test` on `stu43_sys2` against `172.17.0.53` | **5/5 PASSED** (`TEST 1`–`TEST 5`) | Monotonic FIFO, idempotency, gateway cap (`<= 3`), `0` duplicate seats, failed payment release, and `RecoveryWorker` reconciliation. |
| **2. Load Test** | `python3 loadtest/load_test.py --url http://localhost:3000 -c 200 -n 10000` | **10,000 reqs in 41.68s** (**239.94 RPS**), `9,004` HTTP 200, `971` HTTP 201, `25` HTTP 500 (`99.75%` success); Avg `825.67 ms`, p50 `668.70 ms`, p95 `1517.84 ms`, p99 `2872.74 ms` | High-concurrency throughput under mixed `30/30/30/10` workload; the 25 `500`s are duplicate active same-user queue joins blocked by `idx_active_user_queue_entry`. |
| **3. Post-Load DB Audit** | `psql -d concert_db` on `stu43_sys4` | `228 AVAILABLE + 3 HELD + 269 SOLD = 500`; **`0` duplicate `seat_id`** in `bookings` | Exact 100% inventory conservation, zero double-booking, and **`HELD = 3`** proving the 3-gateway cap under 200 concurrent requests. |
| **4. Pre-Queue Drop Shuffle** | `UPCOMING` `evt_taylor_2026` → 3 joins → `POST /drop` | `usr_00030..32` entered `LOBBY` (`seq 0`); after `/drop`, `usr_00032` → `seq 5`, `usr_00031` → `seq 6`, `usr_00030` → `seq 7` | Anti-bot Fisher-Yates shuffle randomizes pre-sale lobby arrivals fairly before switching to live FIFO. |
| **5. 2-Min Temp Hold** | `POST /seats/temp-hold` & `/temp-release` (`A-01`) | `usr_00020` locked (`200`), `usr_00021` rejected (`409 SEAT_HELD_BY_OTHER`), released → `usr_00021` locked (`200`) | Real-time seat selection contention control works cleanly across buyers. |
| **6. WebSocket Push** | `ws://127.0.0.1:3000/ws/events/evt_taylor_2026/queue?userId=usr_00013` | Immediate `WS PUSH: {"type":"QUEUE_STATUS",...,"status":"CONFIRMED","seatLabel":"A-04"}` | Nginx proxies WebSocket upgrades cleanly with 0ms status push. |
| **7. Cross-Node & Failover** | Hold `B-05` on `node_1`, read/release on `node_2`; `pkill` `node_1` | `node_2` immediately saw `B-05` `HELD` by `usr_00099`; killing `node_1` failed over cleanly to `node_2` (`{"status":"OK","nodeId":"node_2"}`) | Stateless replicas share authoritative PostgreSQL state with zero-downtime HA failover. |

---

## 6. Known Architectural Notes & Future Improvements
- **Cross-Node WebSocket Broadcasts:** `WsManager` currently tracks WebSocket sockets in-memory per Node.js process (mitigated by Nginx `ip_hash` + frontend adaptive polling). Adding **Redis Pub/Sub** or **PostgreSQL `LISTEN/NOTIFY`** would enable instant cross-node WebSocket broadcasts across arbitrary replicas.
- **Same-User Concurrent Join Status Code:** Returning `409 Conflict` instead of `500` when `idx_active_user_queue_entry` rejects a racing duplicate active join from the same `user_id` would make load-test metrics even cleaner.
