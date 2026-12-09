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
