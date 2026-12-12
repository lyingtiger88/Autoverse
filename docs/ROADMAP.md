# AUTOVERSE — Development Roadmap

**Status:** Proposed sequence; no dates or completion claims are implied.  
**Rule:** A phase is complete only when its exit criteria are demonstrated.

## Guiding strategy

**Platform strategy:** Target mobile (Android/iOS), PC, and console. Use mobile-first development: establish the initial gameplay and performance baseline on representative mobile hardware, then scale visual presentation for PC and console. This does not mean mobile-only release or identical quality settings.

Build a narrow, reliable foundation first. AUTOVERSE's full vision is too broad to implement as one initial milestone. Each phase should reduce a major technical or product risk and produce something testable.

## Phase 0 — Project foundation and pre-production

**Goal:** Make the project understandable, measurable, and safe to extend.

Work:
- establish repository conventions and agent instructions;
- keep GDD, architecture, roadmap, status, and decision log current;
- confirm target platforms and the initial Android minimum (6 GB physical RAM, Snapdragon 778G-class SoC/GPU) and iOS minimum (standard iPhone 13, A15 Bionic);
- select an Unreal Engine 5 minor version after compatibility review;
- create a risk register and prototype acceptance criteria;
- define source-control, asset naming, and build conventions.

Exit criteria:
- project owner approves the initial scope;
- engine version and toolchain are recorded;
- first vertical slice has explicit acceptance tests;
- all open high-impact decisions have owners or experiments.

## Phase 1 — Vehicle physics research prototype

**Goal:** Prove that the chosen engine path can deliver the required driving foundation.

Work:
- create a minimal Unreal C++ project;
- create one test vehicle and a simple test track;
- compare Chaos Vehicles and Chaos Modular Vehicles;
- implement basic steering, throttle, braking, gears, suspension, and tire setup;
- create tuning parameters and repeatable test scenarios;
- test collisions and basic damage hooks;
- profile performance.

Exit criteria:
- handling is controllable and repeatable;
- core vehicle behavior can be tuned without fragile hacks;
- physics limitations and required custom work are documented;
- performance baseline is recorded.

## Phase 1 exit extension — Mobile feasibility spike

Run alongside the early vehicle prototype and treat representative mobile hardware as the initial performance baseline. PC and console scalability must be designed into the same prototype.

Work:
- create touch input and mobile UI experiments using the shared vehicle rules;
- profile a representative vehicle scene on the confirmed Android minimum baseline (6 GB physical RAM, Snapdragon 778G-class performance) and the standard iPhone 13 iOS baseline, then expand testing across available entry/mid/high physical Android/iOS devices;
- define PC minimum/recommended profiles and a provisional console scalability target;
- ensure the same gameplay rules and server contract run across platform clients;
- establish provisional entry/mid/high device profiles and sustained thermal/memory budgets;
- test mobile network behavior against the same authoritative session;
- document unsupported rendering features and required content compromises.

Exit criteria:
- a repeatable mobile performance report exists for named baseline test devices;
- a PC scalability profile is demonstrated without forking authoritative gameplay rules;
- console target generation and access constraints are documented, even if console build validation is deferred;
- core vehicle rules compile/run through the mobile client path;
- major architecture risks and minimum hardware assumptions are documented.

## Phase 2 — Multiplayer vehicle vertical slice

**Goal:** Prove that multiple players can share a fair driving session.

Work:
- create a dedicated server target;
- connect at least two clients;
- implement server-authoritative vehicle state and validated inputs;
- test latency, packet loss, reconnect, and collision consistency;
- define a basic session lifecycle;
- add a simple time trial or short race.

Exit criteria:
- two or more clients can complete the same repeatable activity;
- server validates important outcomes;
- no critical duplication or client-authority exploit is known in the tested scope;
- network and performance limits are measured.

## Phase 2 exit extension — Cross-play eligibility prototype

Work:
- define server-side experience and rating inputs;
- implement configurable eligibility thresholds in a test matchmaking service;
- support explicit mobile-only and cross-play queue selection;
- verify ineligible clients cannot bypass the gate by editing local state;
- compare mobile and PC/console race outcomes using controlled skill cohorts.

Exit criteria:
- queue choice is explicit and optional;
- server independently validates minimum experience and rating;
- mobile-only and cross-play ratings are isolated or have a documented calibration model;
- fairness limitations and event-specific input rules are documented.

## Phase 3 — Vehicle condition, customization, and garage loop

**Goal:** Prove the central automotive ownership loop.

Work:
- persistent player and vehicle identity;
- a small catalog of functional and cosmetic parts;
- vehicle condition and repair state;
- a basic garage interface;
- install/remove parts and validate their effects;
- simple repair and service interactions.

Exit criteria:
- vehicle configuration persists across sessions;
- part changes produce intended visible or measurable effects;
- damage and repair state are reproducible;
- server owns vehicle configuration and inventory state.

## Phase 4 — Small social world and progression

**Goal:** Turn the driving prototype into a small playable world.

Work:
- one compact district or test-world area;
- player presence and basic social interactions;
- traffic prototype with limited NPC types;
- entry-level street events and sanctioned event prototype;
- basic reputation dimensions;
- progression from starter vehicle toward a modest upgrade.

Exit criteria:
- a player can enter the world, drive, interact, and complete a progression loop;
- event lifecycle and results are validated server-side;
- NPC traffic is performant at the target test scale.

## Phase 5 — Persistent economy foundation

**Goal:** Introduce safe player-to-player value exchange.

Work:
- virtual wallet and account model;
- append-only ledger and audit trail;
- item ownership and transfer;
- basic market listing and purchase;
- fees, refunds, idempotency, and reconciliation;
- admin audit tools and exploit tests.

Exit criteria:
- all value movement is server-authoritative;
- repeated requests cannot duplicate value;
- transaction history can reconstruct balances;
- recovery and reconciliation tests pass.

No real-money tradable-item wagering or paid-item permanent destruction in this phase.

## Phase 6 — Businesses, jobs, and shared-world time

**Goal:** Make non-racing careers viable.

Work:
- player garage or parts shop;
- service catalog and customer work orders;
- quotes, acceptance, scheduling, staff capacity, completion, payment;
- offline progress through bounded catch-up calculations;
- NPC businesses to provide baseline market supply;
- business reputation.

Exit criteria:
- a customer can submit and complete a job;
- time and costs are calculated consistently while owner is offline;
- business capacity and payment rules are enforced;
- economy exploits and failure cases are tested.

## Phase 7 — Teams, events, spectators, and media

**Goal:** Expand social participation beyond individual driving.

Work:
- team identity, roster, and shared assets;
- event organizer tools, entry fees, and escrow settlement;
- spectator mode and fixed camera positions;
- ticketing for eligible official events;
- basic broadcast presentation and reporter roles;
- sponsorship and promotion prototypes.

Exit criteria:
- an event can be created, run, observed, and settled;
- spectator access follows event rules;
- team and event accounting is auditable.

## Phase 8 — Expanded living world

**Goal:** Add the systems that make the world feel persistent and reactive.

Work:
- dynamic weather and day/night;
- seasonal conditions;
- richer traffic and police behavior;
- multidimensional reputation and charisma;
- multiple districts and property/business expansion;
- larger vehicle catalog and richer mechanical simulation.

Exit criteria:
- world systems remain within performance budgets;
- weather and reputation effects are understandable and balanced;
- persistence and catch-up behavior are reliable.

## Phase 9 — AI business representatives

**Goal:** Add bounded AI assistance to player businesses.

Work:
- owner-configurable policies and permission scopes;
- business knowledge/context retrieval;
- reputation-aware recommendations and discounts;
- deterministic transaction authorization;
- audit logs, human override, and abuse controls;
- evaluation against scripted test cases.

Exit criteria:
- agents cannot exceed permissions even when prompted to do so;
- all economic actions are validated by deterministic services;
- action logs and owner controls are complete.

## Phase 10 — Commercial readiness and live operations

**Goal:** Prepare a stable, compliant, maintainable product.

Work:
- performance and scalability testing;
- security review and anti-cheat hardening;
- moderation, reporting, and player safety systems;
- backup, recovery, observability, and support workflows;
- localization and accessibility;
- platform certification and store requirements;
- legal review of monetization, digital goods, transfers, insurance, and wagering;
- economy balancing and live-operations tools.

Exit criteria:
- release criteria are met on target platforms;
- operational recovery and incident response are tested;
- all monetization mechanics are reviewed for each launch jurisdiction;
- support and moderation workflows are staffed and documented.

## Cross-phase requirements

These are not late add-ons:
- multiplayer-aware design from the first gameplay code;
- server authority for valuable state;
- profiling and repeatable tests;
- source-control discipline;
- accessibility and clear player feedback;
- mobile constraints considered from the first asset, UI, simulation, and networking decisions;
- optional cross-play with server-enforced experience/rank eligibility;
- security and privacy by design;
- documentation updates after decisions and verified milestones.

## Immediate next three actions

1. Profile the confirmed standard iPhone 13 (A15 Bionic) iOS baseline alongside the accepted Android minimum (6 GB physical RAM, Snapdragon 778G-class performance), then define the minimum iOS version and supported OS/device matrix.
2. Create the minimal Unreal C++ vehicle prototype and compare both Chaos vehicle paths.
3. Define measurable vehicle and two-client network acceptance tests before implementation expands.
