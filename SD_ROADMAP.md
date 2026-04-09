# System Design Roadmap
**Focused Track: Low-Level + High-Level Design**

---

## Table of Contents
1. [System Design Core Roadmap](#1-system-design-core-roadmap)
2. [SD-Only 12-Week Plan](#2-sd-only-12-week-plan)
3. [Hands-on System Projects](#3-hands-on-system-projects)
4. [System Design Resources](#4-system-design-resources)
5. [System Design Revision Checklist](#5-system-design-revision-checklist)

---

## 1. System Design Core Roadmap

### A. Low-Level Design (LLD)

---

#### Core Principles

**SOLID**

| Principle | Meaning | Violation | Fix |
|---|---|---|---|
| **Single Responsibility** | One class = one reason to change | `UserService` does auth + email + DB write | Split into `AuthService`, `NotificationService`, `UserRepository` |
| **Open/Closed** | Open for extension, closed for modification | `if type == "visa": ... elif type == "paypal":` chains | Define `PaymentStrategy` interface; add new class per method |
| **Liskov Substitution** | Subtypes must be substitutable for base type | `Square.set_width()` also sets height — breaks `Rectangle` callers | Don't extend `Rectangle`; use separate `Shape` interface |
| **Interface Segregation** | Don't force classes to implement unused methods | `IWorker` has `eat()` + `work()` — robots must implement `eat()` | Split into `IWorkable` and `IFeedable` |
| **Dependency Inversion** | Depend on abstractions, not concretions | `OrderService` creates `MySQLDB()` internally | Inject `Database` interface; `OrderService` depends on abstraction |

**Key Design Patterns**

| Category | Pattern | Use Case |
|---|---|---|
| Creational | Singleton | DB connection pool, config |
| Creational | Factory | Create objects without specifying class |
| Creational | Builder | Complex object construction (Query builder) |
| Structural | Adapter | Wrap incompatible interface |
| Structural | Decorator | Add behavior without subclassing |
| Structural | Facade | Simplify complex subsystem |
| Behavioral | Strategy | Swap algorithms at runtime |
| Behavioral | Observer | Event-driven systems, pub/sub |
| Behavioral | Command | Undo/redo, task queues |
| Behavioral | State | State machines (order lifecycle) |

---

#### LLD Case Studies

**Parking Lot System**

---

**Parking Lot System**

*Requirements:* Multiple floors, multiple slot types (motorcycle/car/truck), issue/release tickets, calculate fee based on duration.

```
Class Diagram:
  ParkingLot
    ├── floors: List[Floor]
    └── find_slot(vehicle) → Slot

  Floor
    ├── slots: List[Slot]
    └── get_available_slot(slot_type) → Slot

  Slot
    ├── slot_type: SlotType (SMALL | MEDIUM | LARGE)
    ├── is_occupied: bool
    └── vehicle: Vehicle

  Vehicle (abstract)
    ├── Motorcycle → SMALL slot
    ├── Car        → MEDIUM slot
    └── Truck      → LARGE slot

  Ticket
    ├── slot, vehicle, entry_time, exit_time
    └── calculate_fee() → uses PricingStrategy

  PricingStrategy (interface)
    ├── HourlyPricing
    └── FlatRatePricing
```

*Key Decisions:*
- Strategy pattern for pricing (swap without touching `Ticket` class)
- Observer pattern: `SpotAvailabilityNotifier` notifies dashboard on slot change
- Thread-safety: lock per slot for concurrent check-in (use `threading.Lock`)

---

**Elevator System**

*Requirements:* N elevators, M floors, handle external (up/down button) and internal (floor button) requests, optimize travel time.

```
Class Diagram:
  ElevatorSystem
    ├── elevators: List[Elevator]
    └── assign_request(request) → Elevator  # uses Scheduler

  Elevator
    ├── state: ElevatorState (IDLE | MOVING_UP | MOVING_DOWN | DOOR_OPEN)
    ├── current_floor: int
    ├── direction: Direction
    ├── pending_floors: SortedSet
    └── step() → moves one floor, opens door if needed

  Request
    ├── ExternalRequest(floor, direction)
    └── InternalRequest(floor)

  Scheduler (interface)
    ├── FCFSScheduler
    ├── SSTFScheduler (nearest elevator)
    └── SCANScheduler (elevator SCAN/LOOK algorithm)
```

*Key Decisions:*
- SCAN algorithm: elevator sweeps in one direction, picks up everyone going that way, then reverses
- State machine handles door logic and safety (no movement with open door)
- Multiple elevators: dispatch to nearest idle or same-direction elevator

---

**Library Management System**

*Requirements:* Search books, checkout/return, manage members, calculate fines for late returns.

```
Class Diagram:
  Library
    ├── catalog: BookCatalog
    ├── members: Dict[id, Member]
    └── loan_service: LoanService

  Book                        BookItem (physical copy)
    ├── isbn                    ├── book: Book
    ├── title                   ├── copy_id
    └── author                  ├── is_available: bool
                                └── location: str

  Member
    ├── active_loans: List[Loan]
    └── can_checkout() → bool  # max 5 books

  Loan
    ├── member, book_item, due_date
    └── calculate_fine() → uses FineStrategy

  SearchService (Strategy)
    ├── search_by_title(query)
    ├── search_by_author(query)
    └── search_by_isbn(isbn)
```

*Key Decisions:*
- `Book` vs `BookItem`: Book = metadata, BookItem = physical copy (multiple copies per book)
- Fine strategy: daily rate, configurable per membership tier
- Search: build inverted index on title/author for fast lookup in production

---

**Food Delivery System (Swiggy/DoorDash)**

*Requirements:* Browse restaurants, place orders, track delivery, process payment.

```
Class Diagram:
  Customer
    └── place_order(cart, address, payment) → Order

  Restaurant
    ├── menu: List[MenuItem]
    └── confirm_order(order)

  Order
    ├── state: OrderState
    │   PLACED → CONFIRMED → PREPARING → PICKED_UP → DELIVERED
    ├── items: List[OrderItem]
    ├── delivery_agent: DeliveryAgent
    └── payment: Payment

  DeliveryAgent
    ├── location: GeoPoint
    └── status: AgentStatus (AVAILABLE | ON_DELIVERY)

  PaymentStrategy (interface)
    ├── CreditCardPayment
    ├── WalletPayment
    └── CashOnDelivery
```

*Key Decisions:*
- State machine for Order with valid transitions enforced (no DELIVERED → PREPARING)
- Observer pattern: on each state change, notify customer via `NotificationService`
- Strategy for payment and for agent routing (nearest agent, rating-based)

### B. High-Level Design (HLD)

#### Core Building Blocks

**Load Balancing**
- Round Robin: equal distribution, no server state awareness
- Least Connections: route to least busy server
- IP Hash: consistent routing for same client (session affinity)
- Layer 4 (TCP) vs Layer 7 (HTTP) load balancing
- Health checks: active (ping) vs passive (circuit breaker)

**Caching**
- Where to cache: CDN → Reverse Proxy → App → DB
- Patterns:
  - Cache-aside (lazy loading): app checks cache first, loads from DB on miss
  - Write-through: write to cache + DB simultaneously
  - Write-behind: write to cache, async flush to DB
  - Read-through: cache sits in front of DB transparently
- Eviction: LRU (most common), LFU, TTL-based
- Redis: in-memory, strings/hashes/lists/sorted sets, pub/sub, Lua scripting
- Cache invalidation strategies: TTL, event-driven, versioning

**Databases**

| Dimension | SQL | NoSQL |
|---|---|---|
| Schema | Fixed | Flexible |
| ACID | Full | Varies (eventual) |
| Scaling | Vertical + read replicas | Horizontal sharding |
| Joins | Efficient | Typically avoided |
| Use when | Relational data, strong consistency | Flexible schema, high write throughput |

- Sharding strategies: range-based, hash-based, directory-based
- Read replicas for read-heavy workloads
- DB indexing: B-tree (range queries), Hash (equality), Composite index
- Connection pooling: PgBouncer for Postgres

**CAP Theorem**
- Consistency: all nodes see same data at same time
- Availability: every request gets a response
- Partition Tolerance: system works despite network partitions
- **In distributed systems, P is always required**
  - CP: Zookeeper, HBase (sacrifice availability)
  - AP: DynamoDB, Cassandra (sacrifice consistency — eventual consistency)
  - CA: Only possible in single-node systems

**Messaging Queues**

| | Kafka | RabbitMQ | SQS |
|---|---|---|---|
| Model | Log-based pub/sub | Message broker | Managed queue |
| Retention | Configurable (default 7 days) | Until consumed | Up to 14 days |
| Ordering | Per-partition | Per-queue | FIFO queues |
| Throughput | Very high | Moderate | High |
| Replay | Yes (offsets) | No | No |
| Use for | Event streaming, audit logs | Task queues, RPC | Serverless, AWS native |

**API Design**
- REST: resource-based, stateless, HTTP verbs
- Design principles: idempotent PUT/DELETE, proper status codes, versioning (`/v1/`)
- Pagination: cursor-based > offset-based for large datasets
- Rate limiting: token bucket, leaky bucket, sliding window counter
- Authentication: JWT (stateless) vs sessions (stateful), OAuth2, API keys

**Content Delivery Network (CDN)**
- Edge servers geographically close to users
- Static assets (images, CSS, JS) → always CDN
- Cache-control headers determine CDN TTL
- Push (upload to CDN proactively) vs Pull (CDN fetches on first miss)

**Consistent Hashing**
- Problem: when adding/removing servers in a hash ring, standard `hash(key) % N` remaps almost all keys
- Solution: place both servers and keys on a ring (0–2³²); each key maps to the next clockwise server
- Adding a server: only keys between the new server and its predecessor shift — O(K/N) remapping
- Virtual nodes: each server gets V positions on the ring (typically 150–200) for more even distribution
- Used by: DynamoDB, Cassandra, Memcached, CDN edge routing

**Rate Limiting Algorithms**

| Algorithm | How it Works | Pros | Cons |
|---|---|---|---|
| Token Bucket | Tokens added at fixed rate; each request consumes one token | Allows bursts up to bucket size | Complex to distribute |
| Leaky Bucket | Requests enter bucket, processed at fixed rate; overflow dropped | Smooth output rate | Drops bursts even if capacity exists |
| Fixed Window Counter | Count requests per fixed window (e.g., per minute) | Simple | Boundary spike: 2x rate at window edge |
| Sliding Window Log | Store timestamps of each request; count within rolling window | Accurate | High memory for high-volume users |
| Sliding Window Counter | Weighted interpolation of fixed windows | Accurate + memory-efficient | Slightly approximate |

---

#### Step-by-Step System Design Approach

Use this framework in every interview and design session:

```
1. CLARIFY REQUIREMENTS (5 min)
   - Functional: what does the system do?
   - Non-functional: scale, latency, availability, durability?
   - Out of scope: what are we NOT building?

2. ESTIMATE SCALE (3 min)
   - DAU, read:write ratio
   - Storage per day/year
   - Network bandwidth
   - QPS (queries per second)

3. HIGH-LEVEL ARCHITECTURE (5 min)
   - Draw core components: client → LB → app servers → DB
   - Identify read-heavy vs write-heavy paths

4. DEEP DIVE KEY COMPONENTS (15 min)
   - Data model (schema, types)
   - API design (endpoints, payloads)
   - Critical paths (write flow, read flow)
   - Bottlenecks and how you'd address them

5. HANDLE SCALE (5 min)
   - Caching strategy
   - DB sharding/replication
   - Async processing (queues)
   - CDN for static content

6. FAILURE MODES (2 min)
   - Single points of failure
   - What happens when DB goes down? Cache goes down?
   - Circuit breakers, retries, idempotency
```

---

#### HLD Case Studies

---

**URL Shortener (like bit.ly)**

*Requirements:* Shorten long URL, redirect on access, optional expiry, optional analytics.
*Scale:* 100M URLs total, 10:1 read:write ratio, 10K QPS reads, 1K QPS writes.

**APIs**
```
POST /api/v1/shorten
  Body: { "long_url": "...", "custom_alias": "..." (opt), "expires_at": "..." (opt) }
  Response: { "short_url": "https://sho.rt/abc123" }

GET /{short_code}
  Response: 302 redirect to original URL

GET /api/v1/stats/{short_code}
  Response: { "clicks": 10234, "created_at": "...", "last_accessed": "..." }
```

**Data Model**
```sql
CREATE TABLE urls (
  id           BIGSERIAL PRIMARY KEY,
  short_code   VARCHAR(10) UNIQUE NOT NULL,  -- indexed
  original_url TEXT NOT NULL,
  user_id      BIGINT REFERENCES users(id),
  created_at   TIMESTAMPTZ DEFAULT NOW(),
  expires_at   TIMESTAMPTZ,
  click_count  BIGINT DEFAULT 0
);
```

**Architecture**
```
Write: Client → LB → API Server → generate short_code
                                 → INSERT into PostgreSQL
                                 → SET in Redis (short_code → url, TTL 24h)

Read:  Client → CDN (301 cached) → LB → API Server
              → GET from Redis → 302 redirect
              → on cache miss: GET from DB → SET in Redis → redirect
              → async: publish click event to Kafka → analytics consumer
```

**Scaling Strategies**
- Redis as primary cache — ~99% reads served from cache
- ID generation: use base62 encoding of Snowflake ID (avoids hash collision, no DB lookup needed)
- Horizontal scaling of API servers behind load balancer (stateless)
- DB: single Postgres with read replicas for analytics queries
- CDN for 301 redirects (browser caches, zero server hits on repeat access)

**Bottlenecks & Tradeoffs**
- Hash collision: MD5 prefix approach needs collision retry; Snowflake + base62 is collision-free
- 301 (permanent) = faster, browser caches, no click tracking. 302 (temporary) = trackable, more server hits
- Analytics counter: increment in Redis + async flush to DB vs direct DB increment (latter creates hot row)
- Custom aliases: reserve a namespace prefix; store separately or add `is_custom` flag

---

**Instagram Feed**

*Requirements:* Upload photos/videos, follow users, view personalized feed (chronological or ranked).
*Scale:* 500M DAU, 1M media uploads/day, feed reads >> writes (100:1 read:write ratio).

**APIs**
```
POST /api/v1/posts
  Body: { "media_url": "...", "caption": "...", "location": "..." }
  Response: { "post_id": "..." }

POST /api/v1/follow
  Body: { "followee_id": "..." }

GET /api/v1/feed?cursor=<timestamp>&limit=20
  Response: { "posts": [...], "next_cursor": "..." }
```

**Data Model**
```sql
-- Core tables (PostgreSQL for metadata)
users:   id, username, follower_count, following_count
posts:   id, user_id, s3_url, caption, created_at
follows: follower_id, followee_id, created_at

-- Redis (feed cache)
feed:{user_id} → Sorted Set: score=unix_timestamp, member=post_id
                 → Keep top 200 posts per user
```

**Architecture**
```
Upload: Client → Upload Service → S3 (raw media)
                               → CDN origin
               → Post Service → Postgres (metadata)
               → Fanout Service ← Kafka (post_created event)

Fanout: For each follower → ZADD feed:{follower_id} timestamp post_id
        (push model for regular users, skip for celebrity followers)

Feed read: Client → Feed Service → Redis ZREVRANGE feed:{user_id}
                  → Enrich: fetch post details from Post Service
                  → Merge celebrity posts inline (pull for them only)
```

**Fan-out Strategy**
| Approach | Mechanism | Best For |
|---|---|---|
| Push (fan-out on write) | Write to all followers on post | Regular users (<10K followers) |
| Pull (fan-out on read) | Merge followees' posts at read time | Celebrities (>1M followers) |
| Hybrid | Push for regular, pull for celebrities, merge at read | Production recommendation |

**Scaling Strategies**
- S3 + CloudFront CDN for all media — never serve media from app server
- Feed stored as Redis Sorted Set (score=timestamp, member=post_id)
- Kafka fan-out workers: partitioned by `user_id` for ordering; consumer groups per region
- Read replicas for Postgres; posts table partitioned by `created_at`
- Inactive users: skip fan-out; generate feed lazily on first login after 30 days

**Bottlenecks & Tradeoffs**
- Celebrity fan-out: 10M followers = 10M writes per post → use pull strategy for accounts > 1M followers
- Feed staleness: push model feeds can be slightly stale (Kafka lag) — acceptable for social feeds
- Feed storage: 500M users × 200 post_ids × 8 bytes = ~800GB in Redis — use cluster + eviction for inactive users

---

**Chat System (like WhatsApp)**

*Requirements:* 1:1 messaging, group chat (max 256 members), delivery receipts, online presence, media sharing.
*Scale:* 50M DAU, 100M messages/day, <500ms message delivery p99.

**APIs**
```
WebSocket: wss://chat.example.com/ws  (persistent connection per user)
  → Client sends: { "type": "message", "to": user_id, "content": "...", "msg_id": uuid }
  → Server pushes: { "type": "message", "from": user_id, "content": "...", "timestamp": ... }

REST (history + media):
GET  /api/v1/chats/{chat_id}/messages?before=<msg_id>&limit=50
POST /api/v1/chats/{chat_id}/media   → returns S3 pre-signed URL
```

**Data Model**
```sql
-- Cassandra (messages — write-heavy, time-ordered reads)
CREATE TABLE messages (
  chat_id    UUID,
  message_id TIMEUUID,      -- encodes timestamp
  sender_id  UUID,
  content    TEXT,
  media_url  TEXT,
  status     TEXT,          -- sent/delivered/read
  PRIMARY KEY (chat_id, message_id)
) WITH CLUSTERING ORDER BY (message_id DESC);

-- PostgreSQL (chats, memberships, users)
chats:       id, type (1:1 | group), name, created_at
memberships: chat_id, user_id, joined_at, last_read_msg_id
users:       id, username, phone_hash, public_key
```

**Architecture**
```
Client A → WebSocket Server 1
                │
                ├→ Message Service → Kafka (msg.created)
                │                  → Message Consumer → Cassandra
                │
                └→ lookup: WHERE is User B?
                   Redis: user:{B}:ws_server = server2
                   → push to WebSocket Server 2 → Client B
                   → if B offline: push to Notification Service → FCM/APNs

Presence:
  connect  → SET user:{id}:server = ws1 EX 60  (Redis)
  heartbeat every 30s → EXPIRE refresh
  disconnect → DEL key → status = offline
```

**Scaling Strategies**
- WebSocket servers are stateless w.r.t. messages; state is only which server a user is on (stored in Redis)
- Kafka fan-out for group messages: one produce, N consumers (one per group member)
- Cassandra: partition by `chat_id` gives even distribution; TIMEUUID for message ordering
- Horizontal scale WS servers behind a TCP load balancer (not HTTP — needs persistent connections)
- End-to-end encryption: store only ciphertext in Cassandra; keys exchanged via Signal Protocol

**Bottlenecks & Tradeoffs**
- Group chat fan-out for large groups (256 members): 1 message = 256 Kafka pushes → cap group size or use server-side fan-out with member list
- Connection state: if WS server crashes, clients reconnect and receive missed messages via message history API
- Message ordering: TIMEUUID is mostly ordered but clock skew can cause issues → use sequence numbers per chat for strict ordering

---

**Notification System**

*Requirements:* Send push/email/SMS notifications reliably, respect user preferences, support priority tiers, retry on failure.
*Scale:* 10M notifications/day (transactional + marketing), <1s delivery for push, <5s for email.

**APIs**
```
POST /api/v1/notifications/send
  Body: {
    "user_ids": [...],
    "type": "order_confirmed | marketing | alert",
    "template_id": "...",
    "data": { "order_id": "..." },
    "priority": "high | low"
  }

GET /api/v1/notifications/history?user_id=&limit=20
PATCH /api/v1/users/{id}/preferences  → opt-out per channel
```

**Data Model**
```sql
notifications:
  id, user_id, type, channel (push|email|sms),
  template_id, payload_json, status (pending|sent|failed|skipped),
  created_at, sent_at, retry_count

user_preferences:
  user_id, channel, enabled (bool),
  quiet_hours_start, quiet_hours_end, timezone

templates:
  id, channel, subject_template, body_template  -- Jinja2 style

device_tokens:
  user_id, platform (ios|android|web), token, updated_at
```

**Architecture**
```
Trigger Sources (Order Service, Auth Service, CRM)
    │
    └→ Notification API → validate + enrich
                        → check user preferences (Redis cache)
                        → filter opted-out users
                        → publish to Kafka:
                            topic: notifications.push.high
                            topic: notifications.push.low
                            topic: notifications.email
                            topic: notifications.sms

Consumers (per topic, per channel):
  push-consumer  → FCM (Android) / APNs (iOS) / Web Push
  email-consumer → SendGrid / AWS SES
  sms-consumer   → Twilio / AWS SNS

Each consumer:
  1. Deduplicate: Redis SETNX notification:{id}:sent EX 86400
  2. Send via provider SDK
  3. On success: UPDATE status=sent
  4. On failure: retry with exponential backoff (attempt 1: 1s, 2: 4s, 3: 16s)
  5. After 3 failures: publish to DLQ (dead letter queue)
```

**Scaling Strategies**
- Separate Kafka topics by priority → high priority consumer group processes first
- User preferences cached in Redis; invalidate on update (cache-aside, TTL 10 min)
- Batch email sending: group by template, render in batches of 1000 for SendGrid batch API
- Rate limiting per user: Redis counter `notif:{user_id}:{date}` — max 10 marketing/day
- Device token refresh: always update token on app open; remove stale tokens on FCM `InvalidRegistration` error

**Bottlenecks & Tradeoffs**
- Fanout to 10M users for a marketing blast: use Kafka consumer group + worker pool, expect 10–30 min for full delivery
- DLQ monitoring: set up alerting when DLQ message count exceeds threshold
- Cold path reliability: email delivery is eventually consistent (SendGrid may take minutes) — set user expectation

---


---

## 2. SD-Only 12-Week Plan
### Option B: System Design-Only Plan (12 Weeks)

| Week | Focus | Outcome |
|---|---|---|
| 1 | LLD foundations: OOP + SOLID | Explain each SOLID principle with violation/fix |
| 2 | LLD patterns: Strategy/Observer/Factory/State | Apply patterns in mini design exercises |
| 3 | LLD case study: Parking Lot | End-to-end class design + tradeoffs |
| 4 | LLD case study: Elevator + Library | State machine + domain modeling clarity |
| 5 | HLD fundamentals: scaling, latency, availability | Confident NFR-driven architecture choices |
| 6 | Caching + CDN + rate limiting | Pick correct cache and limiter strategies |
| 7 | SQL/NoSQL + indexing + sharding + CAP | Correct data-store decisions under constraints |
| 8 | Messaging + async processing + idempotency | Reliable event-driven design reasoning |
| 9 | Case study: URL Shortener | API + schema + scale + bottlenecks |
| 10 | Case study: Instagram Feed | Fan-out push/pull/hybrid tradeoffs |
| 11 | Case study: Chat System | WebSocket + presence + message storage |
| 12 | Case study: Notification System + mocks | Full 40-min design rounds |

**SD-Only Daily Split (2–4 hrs/day)**
- 45–60 min: concept deep dive (one building block)
- 60–90 min: one case-study drill (whiteboard/writeup)
- 30–45 min: API + data model writing practice
- 15–30 min: tradeoff recap (what to choose, when, why)

---


---

## 3. Hands-on System Projects
## 5. Hands-on Projects

### Project 1: Scalable REST API Service

**What to build:** URL shortener with analytics

**Tech stack:** Python, FastAPI, PostgreSQL, Redis, Docker, Nginx

**Features to implement:**
- Shorten URL (POST /shorten)
- Redirect (GET /{short_code})
- Analytics: click count, last accessed (GET /stats/{code})
- Rate limiting on shortener endpoint
- JWT auth for authenticated users (custom domain aliases)

**Architecture to implement:**
```
Nginx (rate limit) → FastAPI → Redis (cache) → PostgreSQL
                            ↘ Background task → analytics update
```

**What you'll learn:**
- Connection pooling (asyncpg + SQLAlchemy 2.0)
- Redis caching with TTL
- Background tasks (FastAPI BackgroundTasks or Celery)
- Docker Compose for local dev
- Nginx as reverse proxy + rate limiter

**Scaling Considerations:**
- Cache hit rate target: >95% for redirects; add Redis Cluster when memory exceeds 75%
- Read replicas: add one Postgres read replica once write QPS > 500
- Analytics: move to async Kafka pipeline once click tracking becomes a bottleneck
- ID generation: move from DB auto-increment to Snowflake ID service if multi-region needed

**Repo structure:**
```
url-shortener/
├── app/
│   ├── api/          # FastAPI routes
│   ├── core/         # Config, security
│   ├── db/           # SQLAlchemy models, migrations (Alembic)
│   ├── cache/        # Redis client
│   └── services/     # Business logic
├── tests/
├── docker-compose.yml
├── nginx.conf
└── Dockerfile
```

---

### Project 2: Event-Driven Notification System

**What to build:** Multi-channel notification service (email + push)

**Tech stack:** Python, FastAPI, Kafka (via Docker), Celery, Redis, PostgreSQL, SendGrid

**Features to implement:**
- REST API to trigger notifications
- Kafka producer to publish events
- Kafka consumers per channel (email, SMS stub)
- Retry with exponential backoff
- Dead letter queue for failed notifications
- User preferences (opt-out per channel)
- Notification history + status tracking

**Architecture:**
```
API → Kafka (notification events)
    → email-consumer → SendGrid
    → push-consumer → FCM (stubbed)
    → Both persist status to PostgreSQL
```

**What you'll learn:**
- Kafka setup and consumer groups
- Idempotent processing with Redis SET NX
- Celery beat for scheduled notifications
- Circuit breaker pattern (using `tenacity` or `pybreaker`)

**Scaling Considerations:**
- Separate Kafka topics by priority (high/low) to ensure transactional notifications aren't delayed by marketing blasts
- Add DLQ consumer with alerting (Slack webhook or PagerDuty) for failed notification monitoring
- User preference cache: Redis hash per user, invalidated on update (cache-aside pattern)
- For 1M+ recipients: pre-generate personalized payloads in batches, publish in segments

---

### Project 3: Real-time Chat Backend

**What to build:** WebSocket-based 1:1 + group chat

**Tech stack:** Python, FastAPI + WebSockets, Redis Pub/Sub, PostgreSQL, Docker

**Features to implement:**
- WebSocket connection per user
- 1:1 messaging
- Group chat rooms
- Message persistence
- Online presence (Redis TTL + heartbeat)
- Message history (REST endpoint)
- Read receipts

**Architecture:**
```
Client → WebSocket Server (FastAPI)
       ↔ Redis Pub/Sub (fan-out to other servers)
       → PostgreSQL (message persistence)
       → Redis (presence, session)
```

**What you'll learn:**
- WebSocket lifecycle management
- Redis Pub/Sub for horizontal scaling
- Handling reconnections and message replay
- Multi-server coordination without sticky sessions

**Scaling Considerations:**
- Multiple WS server instances: Redis Pub/Sub as message bus between servers
- Message replay on reconnect: client sends last known message_id, server streams missed messages
- Postgres → Cassandra migration path when message volume exceeds millions/day
- Presence service can be extracted to a separate microservice with its own Redis cluster

---

### Common Infrastructure for All Projects

```yaml
# docker-compose.yml template
services:
  postgres:
    image: postgres:15
    environment:
      POSTGRES_DB: appdb
      POSTGRES_USER: app
      POSTGRES_PASSWORD: secret

  redis:
    image: redis:7-alpine

  kafka:
    image: confluentinc/cp-kafka:7.5.0
    environment:
      KAFKA_BROKER_ID: 1
      KAFKA_ZOOKEEPER_CONNECT: zookeeper:2181

  zookeeper:
    image: confluentinc/cp-zookeeper:7.5.0
```

---


---

## 4. System Design Resources
### Books

| Book | What You'll Learn |
|---|---|
| *Cracking the Coding Interview* — Gayle McDowell | DSA interview patterns, behavioral prep |
| *Designing Data-Intensive Applications* — Martin Kleppmann | The best HLD reference, period. Read this. |
| *Clean Code* — Robert Martin | Code quality, naming, refactoring |
| *System Design Interview* Vol 1 & 2 — Alex Xu | Structured HLD case studies |
| *Introduction to Algorithms* (CLRS) | Deep algorithmic theory (optional, reference only) |

---

### YouTube / Video Resources

| Channel | What to Watch |
|---|---|
| NeetCode | Problem explanations (use alongside LeetCode) |
| ByteByteGo | System design shorts and case studies |
| Tech Dummies Narendra L | Detailed HLD walkthroughs |
| Gaurav Sen | System design (DB internals, Kafka, etc.) |
| Abdul Bari | Algorithm theory and visualizations |
| Hussein Nasser | Networking + backend systems (Postgres, Kafka) |

---

### Courses

| Course | Platform | What It Covers |
|---|---|---|
| Grokking the Coding Interview | DesignGurus.io | Pattern-based DSA grouping |
| Grokking System Design | DesignGurus.io | Structured HLD case studies |
| System Design (Exponent) | Exponent.com | Mock interviews + content |
| FastAPI + Python backend | Udemy | Practical backend development |

---


---

## 5. System Design Revision Checklist
### System Design Checklist

**LLD**
- [ ] Can explain all 5 SOLID principles with a violation + fix example
- [ ] Know when to use: Strategy, Observer, Factory, Singleton, Decorator, State
- [ ] Can design Parking Lot, Elevator, Library, Food Delivery from scratch in 30 min

**HLD**
- [ ] Know load balancing strategies and when to use each
- [ ] Know all 4 caching patterns (cache-aside, write-through, write-behind, read-through)
- [ ] Can explain CAP theorem with real database examples
- [ ] Know Kafka vs RabbitMQ vs SQS tradeoffs
- [ ] Know consistent hashing and why it matters for distributed systems
- [ ] Know all 5 rate limiting algorithms
- [ ] Can walk through 6-step HLD framework in < 40 min for any case study
- [ ] URL Shortener: write flow, read flow, ID generation, analytics, scaling
- [ ] Instagram Feed: hybrid fan-out, Redis sorted set, media serving
- [ ] Chat System: WebSocket, presence, message storage (Cassandra), delivery receipts
- [ ] Notification System: multi-channel, idempotency, rate limiting, retry/DLQ

