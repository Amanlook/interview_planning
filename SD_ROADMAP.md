# System Design Roadmap
**Focused Track: End-to-End System Design (LLD + HLD + Reliability + Security + Data)**

---

## Table of Contents
1. [How To Use This Roadmap](#1-how-to-use-this-roadmap)
2. [Interview Framework](#2-interview-framework)
3. [Foundations of Distributed Systems](#3-foundations-of-distributed-systems)
4. [Core Building Blocks](#4-core-building-blocks)
5. [Data and Storage Design](#5-data-and-storage-design)
6. [Messaging, Streaming, and Async Systems](#6-messaging-streaming-and-async-systems)
7. [Reliability, Resilience, and Operations](#7-reliability-resilience-and-operations)
8. [Security and Compliance](#8-security-and-compliance)
9. [Architecture Patterns](#9-architecture-patterns)
10. [Domain-Wise System Design Topics](#10-domain-wise-system-design-topics)
11. [Low-Level Design (LLD) and Design Patterns](#11-low-level-design-lld-and-design-patterns)
12. [System Design Case Study Set](#12-system-design-case-study-set)
13. [16-Week System Design Plan](#13-16-week-system-design-plan)
14. [Revision Checklist](#14-revision-checklist)

---

## 1. How To Use This Roadmap

- Target: backend/system design interview loops (SDE-1, SDE-2, senior).
- Daily effort: 1.5 to 3 hours.
- Learning cycle:
  - Learn one concept deeply.
  - Draw one architecture from memory.
  - Defend tradeoffs in writing.
  - Revisit with scale and failure scenarios.

---

## 2. Interview Framework

### 2.1 Requirement Gathering

- Functional requirements.
- Non-functional requirements:
  - Latency.
  - Availability.
  - Durability.
  - Throughput.
  - Consistency.
  - Cost.
- Scope boundaries and assumptions.

### 2.2 Capacity Estimation

- DAU/MAU estimation.
- Read/write ratio.
- QPS and peak traffic multipliers.
- Storage growth per day and per year.
- Bandwidth and egress estimates.

### 2.3 Architecture and Deep Dives

- Start with simple baseline.
- Identify bottlenecks.
- Add scaling components incrementally.
- Discuss failure handling explicitly.
- Close with tradeoffs and alternatives.

---

## 3. Foundations of Distributed Systems

### 3.1 Core Principles

- Latency vs throughput.
- Vertical vs horizontal scaling.
- Shared-nothing architecture.
- State management in distributed services.

### 3.2 Consistency and Availability

- CAP theorem.
- PACELC tradeoff model.
- Strong consistency, eventual consistency, causal consistency.
- Read-after-write consistency.
- Quorum reads and writes.

### 3.3 Time and Ordering

- Clock skew and distributed time issues.
- Logical clocks (Lamport, vector clock awareness).
- Event ordering and idempotency keys.

### 3.4 Replication and Partitioning

- Leader-follower replication.
- Multi-leader and leaderless replication.
- Sharding strategies:
  - Hash-based.
  - Range-based.
  - Directory-based.
- Rebalancing and hotspot mitigation.

### 3.5 Consensus and Coordination

- Consensus purpose and failure model.
- Raft and Paxos awareness.
- Zookeeper/etcd use cases.
- Distributed locks and lease semantics.

### 3.6 Transactions in Distributed Systems

- ACID vs BASE.
- Sagas (orchestration vs choreography).
- Two-phase commit awareness.
- Outbox pattern for consistency across DB and queue.

---

## 4. Core Building Blocks

### 4.1 Networking and Edge

- DNS resolution path.
- Anycast and geo-routing.
- TLS termination.
- L4 vs L7 load balancer.
- Reverse proxy and API gateway.
- HTTP/1.1 vs HTTP/2 vs HTTP/3 basics.
- gRPC vs REST tradeoffs.

### 4.2 Service Communication

- Sync request/response.
- Async event-driven workflows.
- Retries, backoff, timeout budgets.
- Circuit breakers and bulkheads.
- Service discovery and health checks.

### 4.3 Caching Layer

- Cache-aside, read-through, write-through, write-behind.
- TTL and invalidation strategies.
- Cache stampede protection.
- Hot key mitigation.
- Local cache + distributed cache hierarchy.

### 4.4 API Design

- REST, GraphQL, gRPC APIs.
- Versioning and backward compatibility.
- Idempotency and safe retries.
- Pagination, filtering, sorting.
- Rate limiting and abuse prevention.

### 4.5 Search and Retrieval

- Full-text search basics.
- Inverted index concepts.
- Relevance scoring awareness.
- Query autocomplete and typo tolerance.

### 4.6 CDN and Media Delivery

- CDN cache hierarchy.
- Signed URLs and private content delivery.
- Image/video transformations.
- Adaptive bitrate streaming awareness.

---

## 5. Data and Storage Design

### 5.1 Relational Databases

- Schema design and normalization tradeoffs.
- Index strategy:
  - B-tree.
  - Composite index.
  - Covering index.
- Read replicas and failover.
- Transaction isolation levels.

### 5.2 NoSQL Families

- Key-value stores.
- Document stores.
- Wide-column stores.
- Graph databases.
- Time-series databases.

### 5.3 Data Lifecycle

- Hot/warm/cold storage tiers.
- Archival and retention policies.
- Data backfill and reprocessing.
- GDPR-style deletion workflows.

### 5.4 Object Storage and Blob Design

- Blob metadata model.
- Multipart upload.
- Lifecycle rules and retention.
- Integrity checks and checksums.

### 5.5 Specialized Data Stores

- OLTP vs OLAP.
- Data warehouse and lakehouse awareness.
- Vector databases for retrieval systems.
- Feature stores for ML systems.

---

## 6. Messaging, Streaming, and Async Systems

### 6.1 Queues and Brokers

- Point-to-point queue patterns.
- At-most-once, at-least-once, exactly-once semantics.
- Dead letter queues.
- Delayed and scheduled messages.

### 6.2 Event Streaming

- Partitioning and consumer groups.
- Ordering guarantees per partition.
- Replay and retention management.
- Schema evolution for events.

### 6.3 Stream Processing

- Stateful vs stateless processing.
- Windowing concepts.
- Watermarks and late data awareness.
- Exactly-once processing tradeoffs.

### 6.4 Workflow Orchestration

- Orchestrator vs choreography.
- Durable workflow execution.
- Retry policies and compensation.

---

## 7. Reliability, Resilience, and Operations

### 7.1 Reliability Engineering

- SLA, SLO, SLI.
- Error budget policy.
- Incident severity model.

### 7.2 Observability

- Metrics, logs, traces.
- Distributed tracing.
- High-cardinality metric caution.
- Alert design and noise reduction.

### 7.3 Failure Handling

- Graceful degradation.
- Retries with jitter.
- Idempotency enforcement.
- Thundering herd prevention.
- Fallback and queue buffering.

### 7.4 Deployment and Release

- Blue-green deployment.
- Canary rollout.
- Feature flags and kill switch.
- Schema migration safety patterns.

### 7.5 Disaster Recovery

- Backup strategy.
- Restore testing.
- RPO and RTO definitions.
- Multi-region active-active and active-passive.

### 7.6 Cost and Capacity Engineering

- Capacity planning and autoscaling.
- Right-sizing and reserved capacity.
- Storage and egress cost controls.

---

## 8. Security and Compliance

### 8.1 Identity and Access

- Authentication and authorization.
- OAuth2/OIDC awareness.
- RBAC and ABAC models.
- Service-to-service auth (mTLS/JWT awareness).

### 8.2 Data Security

- Encryption in transit and at rest.
- Key management and rotation.
- Secrets management.
- Tokenization and data masking.

### 8.3 Application Security

- Input validation and output encoding.
- Injection and SSRF awareness.
- Rate limiting against abuse.
- Audit trails and tamper-evident logs.

### 8.4 Compliance Topics

- Data residency.
- PII handling.
- SOC2/ISO awareness.
- Retention and deletion policies.

---

## 9. Architecture Patterns

- Monolith and modular monolith.
- Microservices and service boundaries.
- Event-driven architecture.
- CQRS and event sourcing awareness.
- Strangler pattern for migration.
- Backend-for-frontend pattern.
- Sidecar and service mesh awareness.
- Hexagonal/clean architecture for maintainability.

---

## 10. Domain-Wise System Design Topics

- URL shortener.
- Social feed and timeline.
- Chat and real-time messaging.
- Notification platform (push/email/SMS).
- Video streaming platform.
- Ride-hailing or delivery dispatch.
- Search autocomplete and ranking.
- E-commerce checkout and inventory.
- Payment system and ledger basics.
- Ad-serving and bidding awareness.
- Distributed file storage.
- Metrics and log ingestion platform.
- Rate limiter service.
- API gateway and auth gateway.
- Feature flag platform.
- Recommender system serving.
- Calendar/scheduling system.
- Collaborative editor awareness (CRDT/OT awareness).

---

## 11. Low-Level Design (LLD) and Design Patterns

### 11.1 Core LLD Principles

- SOLID principles.
- Separation of concerns.
- Composition over inheritance.
- Interface-first design.

### 11.2 Common Design Patterns

- Creational: Factory, Builder, Singleton.
- Structural: Adapter, Decorator, Facade.
- Behavioral: Strategy, Observer, State, Command.

### 11.3 LLD Case Study Set

- Parking lot.
- Elevator controller.
- Library management.
- Food delivery order lifecycle.
- Meeting scheduler.
- Cache system with eviction policies.
- Rate limiter internals.

### 11.4 LLD to HLD Bridge

- Convert class boundaries into service boundaries.
- Convert in-memory state into persistent state model.
- Convert synchronous method calls into async workflows.

---

## 12. System Design Case Study Set

For each design, practice this checklist:

- Clarify requirements and constraints.
- Estimate traffic and storage.
- Draw API and data model.
- Design read path and write path.
- Add caching and async pipelines.
- Add reliability and security controls.
- Discuss bottlenecks and tradeoffs.

Suggested full-design practice set:

- URL shortener.
- Pastebin/document store.
- Tiny social feed.
- Real-time chat app.
- Notification service.
- File upload and media processing pipeline.
- Search service.
- Payment and ledger service.
- Ticket booking with high contention.
- Metrics ingestion and dashboard backend.

---

## 13. 16-Week System Design Plan

### Weeks 1-2

- Interview framework, estimations, networking basics.
- 4 mini design drills.

### Weeks 3-4

- Load balancing, caching, API design, gateways.
- 4 medium design drills.

### Weeks 5-6

- SQL/NoSQL, indexing, sharding, replication.
- 4 data-model-heavy designs.

### Weeks 7-8

- Queues, streaming, async workflows, idempotency.
- 4 event-driven designs.

### Weeks 9-10

- Reliability, observability, SLOs, incident readiness.
- 4 resilience-focused redesign exercises.

### Weeks 11-12

- Security, compliance, privacy, multi-region DR.
- 4 security/dependency-heavy designs.

### Weeks 13-14

- Domain deep dives: feed, chat, payments, search.
- 6 full mock designs.

### Weeks 15-16

- Timed interview mocks and weak-area reinforcement.
- 8 to 10 full interview simulations.

---

## 14. Revision Checklist

- Can you explain CAP and PACELC with an example?
- Can you choose a data store and justify it with access pattern?
- Can you design for retries without double processing?
- Can you list 3 likely failure modes for your design?
- Can you define SLO and propose 3 actionable SLIs?
- Can you secure APIs with authn/authz and rate limiting?
- Can you discuss rollout and rollback plans safely?
- Can you explain tradeoffs clearly instead of only naming tools?

---

This roadmap is designed to cover the full modern system design topic surface expected in interview and production discussions.
