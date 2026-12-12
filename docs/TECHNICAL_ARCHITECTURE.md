# AUTOVERSE — Technical Architecture

**Status:** Proposed architecture for validation  
**Engine direction:** Unreal Engine 5, provisional  
**Purpose:** Define boundaries and risks without prematurely locking every technology.

## 1. Architecture principles

1. The game client is not trusted with valuable state.
2. Server authority governs gameplay outcomes and persistent ownership.
3. The game simulation and long-lived account/economy services have distinct responsibilities.
4. Design for multiplayer from the first vehicle prototype.
5. Keep services modular, but do not start with unnecessary microservice complexity.
6. Persist important state with explicit schemas, migrations, and audit history.
7. Offline progression should be computed safely and deterministically where possible.
8. Use experiments to choose physics, networking, and backend technology.

## 2. Engine recommendation

**Unreal Engine 5 is the provisional recommendation.**

Reasons:
- high-end real-time 3D rendering and world-building tools;
- C++ foundations plus Blueprint iteration;
- Chaos physics and vehicle systems;
- built-in client/server networking and replication concepts;
- dedicated-server support;
- suitable tooling for a visually ambitious PC-first prototype.

Official references:
- [Chaos Vehicles](https://dev.epicgames.com/documentation/en-us/unreal-engine/chaos-vehicles)
- [Chaos Modular Vehicles](https://dev.epicgames.com/documentation/en-us/unreal-engine/chaos-modular-vehicles-overview)
- [Networking Overview](https://dev.epicgames.com/documentation/en-us/unreal-engine/networking-overview-for-unreal-engine)
- [Dedicated Servers](https://dev.epicgames.com/documentation/en-us/unreal-engine/setting-up-dedicated-servers-in-unreal-engine)
- [Unreal Engine licensing](https://www.unrealengine.com/license)

The exact engine minor version must be selected after checking platform support, plugin compatibility, stability, and the available development hardware. Do not upgrade engine versions casually after the prototype begins.

### 2.1 Vehicle physics decision

Evaluate both:
- **Chaos Vehicles:** conventional vehicle setup with a vehicle component and configurable wheels/suspension.
- **Chaos Modular Vehicles:** modular component-oriented simulation with runtime assembly/destruction concepts and network-physics/resimulation support described in current documentation.

Neither option should be assumed to provide the complete target simulation. Build a repeatable comparison test:
- acceleration and braking;
- cornering and weight transfer;
- suspension response;
- tire grip and temperature hooks;
- drivetrain and gear behavior;
- collision and component damage;
- network replication and prediction;
- performance with multiple vehicles.

A custom or hybrid layer may be required. Do not build a custom physics engine before proving that the built-in systems are insufficient.

## 3. High-level system boundaries

### 3.1 Unreal game client
Responsibilities:
- rendering, audio, input, UI, local prediction;
- local presentation of vehicle state;
- player interaction and world streaming;
- sending validated requests to authoritative servers.

Must not be authoritative for:
- wallet balances;
- inventory ownership;
- item transfers;
- race results;
- event payouts;
- business permissions;
- insurance settlement.

### 3.2 Real-time game server
Responsibilities:
- authoritative session state;
- vehicle movement and collision validation;
- race/session lifecycle;
- player presence and relevant world interactions;
- replication and anti-cheat validation.

The exact topology (dedicated server per session, zone/instance model, or hybrid) is OPEN. Large-scale concurrency and a seamless persistent city should not be assumed from the engine's basic multiplayer features.

### 3.3 Identity and account service
Responsibilities:
- player identity;
- authentication integration;
- account profile;
- access control and session tokens;
- account security and recovery.

Never store plaintext passwords or secrets in the game repository.

### 3.4 Persistence service
Responsibilities:
- durable player profile;
- vehicle ownership and configuration;
- business state;
- contracts and job schedules;
- selected world state;
- schema migrations and recovery.

### 3.5 Economy and ledger service
Responsibilities:
- wallets and account balances;
- immutable transaction journal;
- item ownership and transfer;
- escrow and event settlement;
- fees, refunds, and business transactions;
- idempotency and fraud detection.

All commands that move value must be validated and executed server-side. Prefer append-only ledger events and derived balances over untraceable balance mutation.

### 3.6 Event and matchmaking services
Responsibilities:
- event creation and configuration;
- registration and eligibility;
- session allocation;
- race lifecycle and result verification;
- payout requests to the economy service.

### 3.7 Business and job service
Responsibilities:
- business ownership and staff;
- service catalog and pricing;
- job quotes, acceptance, scheduling, capacity, and completion;
- business accounts and reputation inputs.

### 3.8 AI agent gateway
Responsibilities:
- provide scoped business context to an agent;
- expose only approved tools;
- enforce owner-defined permissions outside the model;
- log suggestions and actions;
- require server authorization for any economic action.

An LLM must never directly write to the database or decide that a transaction is valid. The deterministic service validates every action.

### 3.9 Media and spectator services
Responsibilities:
- spectator permissions and session joining;
- camera modes and broadcast presentation;
- event metadata and results;
- later, media rights and distribution rules.

## 4. Persistence and data concepts

Candidate core entities:
- Player, Account, Session, ReputationProfile;
- Vehicle, VehiclePart, VehicleCondition, VehicleOwnership;
- Wallet, LedgerAccount, LedgerTransaction, LedgerEntry;
- ItemDefinition, ItemInstance, ItemOwnership, ItemTransfer;
- Business, BusinessStaff, ServiceOffer, WorkOrder;
- Team, TeamMember, TeamAsset;
- Event, Entry, RaceSession, Result, PrizeAllocation;
- Property, Contract, Sponsorship;
- InsurancePolicy, Claim (only after legal/product approval).

Use stable IDs, UTC timestamps, explicit status transitions, and audit metadata. Define data retention and privacy policies before collecting sensitive telemetry or behavioral profiles.

## 5. World time and offline simulation

Do not run every NPC and business simulation continuously while all players are offline.

Prefer a hybrid model:
- real-time simulation for active nearby gameplay;
- persisted timestamps and compact state for inactive entities;
- deterministic catch-up calculations for business jobs, production, maintenance, and selected world events;
- bounded maximum catch-up and explicit rules for missed deadlines, shortages, staff costs, and event state.

World time must be authoritative and consistent across services. Avoid trusting client clocks.

## 6. Networking and authority

- Use server-authoritative outcomes for competitive and economic actions.
- Use client prediction only for responsiveness, with server correction/validation.
- Replicate only relevant state; do not broadcast every entity to every player.
- Design interest management, spatial relevance, update frequency, and bandwidth budgets.
- Define reconnect, packet loss, latency, disconnect, and race abandonment behavior.
- Spectator streams should not expose hidden competitive information unless event rules permit it.

## 7. Security and anti-cheat

Threat-model at minimum:
- speed/teleport and physics manipulation;
- forged race results;
- duplicated or transferred items;
- wallet and ledger tampering;
- replayed transaction requests;
- unauthorized discounts and AI actions;
- account theft and session hijacking;
- collusion, match fixing, and event manipulation;
- chargebacks and fraudulent insurance claims.

Use server-side validation, idempotency keys, rate limits, audit logs, anomaly detection, access scopes, and operational review tools.

## 8. Suggested backend direction (NOT SELECTED)

Do not lock backend language or database until requirements and prototype needs are clearer.

A reasonable early evaluation set:
- PostgreSQL for durable relational records and transactional economy data;
- Redis only where ephemeral caching, presence, queues, or coordination justify it;
- a well-structured modular backend before splitting into microservices;
- a message broker only when asynchronous workloads and reliability requirements justify one.

Backend language candidates include C#, Go, or TypeScript/Node.js. Select based on owner/team skill, hosting constraints, performance needs, ecosystem, and maintainability. These are options, not decisions.

## 9. Observability and operations

Plan for:
- structured logs with correlation IDs;
- metrics for server tick, frame time, replication bandwidth, memory, and player sessions;
- economy transaction audit and reconciliation;
- error reporting and crash dumps;
- backup/restore drills;
- schema migration checks;
- environment separation (local, test, staging, production);
- feature flags and controlled rollout.

## 10. Prototype architecture

The first prototype should remain deliberately small:
- one Unreal project;
- one test map;
- one vehicle;
- one authoritative dedicated server;
- two or more clients;
- minimal identity or test profiles;
- no real-money economy;
- automated or repeatable tests for vehicle behavior and network consistency.

The prototype exists to answer technical questions, not to simulate the entire final game.


## 11. Mobile-first, cross-platform strategy

**CONFIRMED platform target:** Android/iOS, PC, and console. **CONFIRMED development strategy:** mobile-first. Establish foundational performance, memory, bandwidth, thermal, and content budgets against the mobile baseline, then scale visual fidelity and selected simulation density upward for PC and console. Treat all platforms as first-class clients to the same account, persistence, economy, progression, and event ecosystem. Do not fork core gameplay or economy rules by platform without a deliberate product decision. The client presentation, rendering path, input adapter, UI layout, and quality profile may differ.

### 11.1 Shared rules, platform-specific presentation

Keep authoritative vehicle configuration, component condition, event rules, progression, inventory, and economy semantics platform-independent. Expose platform-specific input adapters (touch, controller, keyboard/mouse, wheel) and UI layouts. Client-side assists must not alter authoritative vehicle specifications in a way that creates hidden competitive advantages. Any assist policy affecting competition must be explicit, measurable, and enforced consistently by event rules.

### 11.2 Rendering and performance

- Define device profiles for entry, mid, and high mobile tiers.
- Budget CPU, GPU, memory, bandwidth, storage, thermal load, and battery drain separately.
- Scale resolution, shadows, effects, draw distance, traffic density, texture quality, and nonessential simulation detail.
- Profile sustained play on physical devices; short editor or emulator tests are insufficient.
- Keep mobile UI and interaction flows purpose-built for touch and small screens.
- Do not assume desktop rendering features or desktop asset budgets are viable on mobile.

The proposed performance targets are approximately 30 FPS for entry-tier devices, 30–60 FPS for mid-tier devices, and up to 60 FPS for high-tier devices, subject to validated hardware profiles and thermal stability. These are targets, not shipping guarantees.

### 11.3 Optional cross-play and eligibility

Matchmaking must support platform/input-aware queues and event eligibility policies. Mobile users may choose mobile-only competition or opt into cross-play. The server/matchmaking service must reject cross-play entry unless the account satisfies configured minimum experience and competitive-rank thresholds. A qualification assessment is recommended but remains a proposed safeguard until approved.

Store eligibility values and policy versions server-side. Never trust a client-supplied rank, experience total, or qualification flag. Validate eligibility at queue entry and again when creating the race session to prevent stale or manipulated state.

Keep mobile-only and cross-play rating records separate initially. Matchmaking should consider demonstrated skill, event format, latency, region, party constraints, and input method where relevant. Do not use platform as a crude substitute for skill. Analyze fairness and completion data before adjusting thresholds.

### 11.4 Suggested data concepts

- `PlatformProfile`: platform, device class, supported input methods, client build.
- `CompetitiveRating`: mode/event category, rating value, uncertainty, sample count, season.
- `CrossPlayEligibility`: experience threshold, rating threshold, qualification status, policy version, review/disciplinary state.
- `InputSession`: active input method and permitted event capabilities.

These are conceptual schemas, not finalized database tables. Collect only device/input telemetry needed for performance and fair matchmaking, disclose its use, and apply retention limits.

### 11.5 Required validation

Before mobile or cross-play is considered production-ready, test: sustained frame pacing and thermal behavior; memory and battery use; touch-control precision; reconnect and network latency; server-side eligibility enforcement; queue segregation; rating integrity; cross-platform race fairness; and anti-cheat parity.

## 12. Mobile-first implementation constraints

Do not wait until late production to discover mobile incompatibility. Mobile is the baseline target for optimization, not a late port. Mobile constraints must influence asset budgets, world streaming, UI architecture, networking payloads, and simulation separation from the first prototype. However, the first physics prototype may be developed on PC for iteration speed, provided it uses platform-independent gameplay rules and is profiled on mobile early enough to influence foundational decisions.


### 12.1 Cross-platform scalability model

Use a shared gameplay and authoritative simulation contract with platform-specific presentation and input layers. Define named scalability profiles for mobile, PC, and console. The mobile profile establishes the initial minimum resource budgets; PC and console may increase resolution, effects, view distance, traffic presentation, asset quality, and selected non-authoritative visual detail. Do not fork core vehicle rules, ownership, economy, progression, or competitive outcomes by platform.

Do not assume that mobile-first means every PC/console feature must be reduced to the lowest common denominator. Use quality tiers, optional content detail, level-of-detail systems, scalable world streaming, and measured server-side simulation budgets. Any change that affects competitive physics or gameplay outcomes must be consistent and explicitly governed by event rules.

### 12.2 Prototype acceptance across platforms

The first technical validation should include a representative mobile target as the performance baseline and at least one PC target. Console hardware profiles must be added once the intended console generation(s), certification requirements, and development access are known. Passing on a single phone is not proof of broad mobile support; maintain a representative device matrix and repeatable profiling scenes.


### 12.3 Confirmed Android minimum hardware baseline

The initial Android optimization baseline is **6 GB physical RAM** and a **Qualcomm Snapdragon 778G-class SoC**, with **Adreno 642L-class GPU** as the reference. MediaTek Dimensity 1080/7050-class devices are provisional equivalents and must pass the same physical-device performance tests before being listed as supported. Do not treat virtual RAM or memory expansion as satisfying the 6 GB physical-memory requirement.

This baseline defines the initial minimum target for profiling and content/resource budgeting; it does not guarantee a fixed frame rate, graphics preset, or thermal behavior. Use the standard iPhone 13 (A15 Bionic) as the confirmed initial minimum iOS profiling target. This device choice is not a fixed-FPS or broad-compatibility guarantee. Validate sustained performance, thermal behavior, memory use, battery impact, and representative scenes on physical devices. The minimum iOS version and complete supported-device/OS matrix remain OPEN; do not infer direct chipset or RAM equivalence between iOS and Android.
