# AUTOVERSE — Decision Log

This file records decisions that should survive chat changes and agent handoffs. Update it when a decision is approved, reversed, or superseded.

Status meanings:
- **ACCEPTED:** explicitly approved.
- **PROVISIONAL:** recommended direction pending prototype or owner approval.
- **OPEN:** no decision yet.
- **SUPERSEDED:** replaced by a later decision.

---

## ADR-0001 — Product identity

**Status:** ACCEPTED  
**Decision:** The game is named **AUTOVERSE**. The developer/studio identity is **KALIIA**.  
**Context:** The game name and studio name must remain distinct.  
**Consequences:** Use “AUTOVERSE by KALIIA” where both identities are needed. Trademark and domain clearance remain separate business tasks; selection in this document does not establish legal availability.

## ADR-0002 — Game scope and identity

**Status:** ACCEPTED  
**Decision:** AUTOVERSE is a persistent online automotive world with simulation, racing, careers, businesses, social participation, and a player-driven economy. It is not limited to racing.  
**Context:** The concept expanded from street-racing inspiration into a broader automotive society.  
**Consequences:** Preserve viable non-driving roles and avoid reducing the design to a conventional racing career.

## ADR-0003 — Player career freedom

**Status:** ACCEPTED  
**Decision:** Players may develop mastery in multiple professions.  
**Context:** A fixed single-career choice would unnecessarily restrict the world.  
**Consequences:** Skill growth should cost time, experience, and resources, but should not permanently lock a player into one role.

## ADR-0004 — Shared persistent world time

**Status:** ACCEPTED  
**Decision:** The world uses continuous shared time, and eligible business jobs progress while owners are offline.  
**Context:** Persistent jobs and business operations are part of the desired economy.  
**Consequences:** Backend design must support authoritative time, bounded offline catch-up, and clear rules for costs and capacity.

## ADR-0005 — Reputation is multidimensional

**Status:** ACCEPTED  
**Decision:** Reputation dimensions are separate, including street-racing reputation, official-racing reputation, police standing, public popularity, commercial reputation, and charisma.  
**Context:** A player may be respected in one community and notorious in another.  
**Consequences:** Avoid one global reputation score that collapses distinct social contexts.

## ADR-0006 — AI business agents are owner-governed

**Status:** ACCEPTED  
**Decision:** AI agents representing player businesses must follow owner-defined policies and permission limits. They may recommend goods and apply reputation-aware discounts only within those limits.  
**Context:** Agents are business representatives, not unrestricted autonomous account owners.  
**Consequences:** Enforce permissions outside the language model. Log and validate every economic action.

## ADR-0007 — Spectators and media are first-class activities

**Status:** ACCEPTED  
**Decision:** Players not participating in races should be able to spectate. Official events may sell tickets. Players may operate media and broadcast businesses.  
**Context:** The game should create careers and social experiences around events, not only driving.  
**Consequences:** Plan spectator access, camera modes, event metadata, and future broadcast rights.

## ADR-0008 — Engine direction

**Status:** PROVISIONAL  
**Decision:** Use **Unreal Engine 5** as the leading engine candidate for the prototype. Do not lock the exact minor version or vehicle physics implementation until validated.  
**Context:** The project needs high-quality real-time 3D, deep vehicle systems, C++ extensibility, and multiplayer support. Unreal offers Chaos vehicle systems and client/server networking, but these do not automatically solve large-scale MMO architecture or guarantee the desired simulation quality.  
**Consequences:**
- prototype in C++;
- compare Chaos Vehicles and Chaos Modular Vehicles;
- validate two-client dedicated-server behavior early;
- keep persistent economy/account services architecturally separate from the game client;
- record the exact engine version after compatibility and stability checks.

## ADR-0009 — Paid item destruction, transfer, wagering, and insurance

**Status:** OPEN / HIGH RISK  
**Decision:** No production implementation is approved yet.  
**Context:** Ideas included real-money cosmetics, transfer/gifting, item wagering, permanent destruction, and real-money insurance.  
**Consequences:** Obtain jurisdiction-specific legal, platform, payment-provider, consumer-protection, gambling, fraud, and tax review. A first playable version should exclude real-money wagering and permanent destruction of paid items until the design is reviewed.

## ADR-0010 — Shared ownership of teams and businesses

**Status:** OPEN  
**Decision:** Whether shares, voting rights, profit/loss participation, or transferable ownership stakes will exist is undecided.  
**Consequences:** Do not implement shareholding or securities-like mechanics until product, economy, and legal requirements are clear.

## ADR-0011 — Backend technology

**Status:** OPEN  
**Decision:** No backend language, database, hosting provider, or microservice topology is selected.  
**Context:** Requirements must be established through the prototype and service design.  
**Consequences:** Evaluate a modular backend and transactional database before adopting distributed microservices.

## ADR-0012 — Initial platform and concurrency

**Status:** OPEN  
**Decision:** Target platform(s), minimum hardware, world population, and concurrency targets are undecided.  
**Consequences:** Do not promise seamless MMO scale or commit to a content/streaming architecture before these requirements are defined.


## ADR-0013 — Mobile as a first-class client

**Status:** ACCEPTED  
**Decision:** AUTOVERSE will plan for Android/iOS as first-class clients to the same persistent world and core ecosystem. Mobile shares core gameplay rules, identity, progression, vehicle ownership, and economy semantics with PC/console, while using platform-appropriate rendering, input, UI, and quality profiles.  
**Context:** Mobile support must not be postponed until the architecture and content pipeline make it prohibitively expensive.  
**Consequences:**
- account, persistence, economy, and gameplay rules must not be forked unnecessarily by platform;
- touch controls and mobile UI require dedicated design;
- scalable rendering and real-device profiling are required from early development;
- device minimums and exact performance targets remain OPEN;
- feature parity means access to core activities, not identical visuals, controls, or frame rates.

## ADR-0014 — Optional mobile cross-play with experience and rank gate

**Status:** ACCEPTED  
**Decision:** Mobile players may choose mobile-only competition or opt into cross-play with PC and console. Mobile cross-play participation requires minimum account experience and competitive rank.  
**Context:** Cross-play should be earned through demonstrated progression and remain optional, rather than exposing new mobile players to established desktop/console competitors by default.  
**Consequences:**
- the player chooses the queue/event each time; qualification does not force cross-play;
- eligibility thresholds are enforced server-side and cannot be trusted to the client;
- exact experience and rank thresholds remain OPEN pending competitive testing;
- separate mobile-only and cross-play rating records are the initial recommendation, pending calibration;
- a skill assessment and input-method fairness analysis are proposed safeguards, not yet confirmed requirements;
- event-specific control restrictions require evidence and explicit design review.


## ADR-0015 — Target platforms and mobile-first development baseline

**Status:** ACCEPTED  
**Decision:** AUTOVERSE targets mobile (Android/iOS), PC, and console. Development and initial optimization use a defined mobile hardware baseline. PC and console receive scalable higher-fidelity presentation profiles while sharing the authoritative gameplay, vehicle, progression, and economy rules.  
**Context:** Mobile performance constraints should shape foundational architecture early, reducing the risk of discovering late that core systems, assets, UI, or networking cannot run on mobile. The project is still intended as a cross-platform product, not a mobile-only game.  
**Consequences:**
- define an explicit mobile baseline device and physical-device test matrix before setting final budgets;
- keep core simulation and authoritative rules platform-independent;
- scale graphics, effects, view distance, traffic presentation, UI, and other non-authoritative detail by platform;
- validate PC scalability during the early prototype;
- define console generation(s), development access, and certification constraints before console implementation commitments;
- exact minimum/recommended hardware and supported OS versions remain OPEN;
- mobile-first does not require limiting PC/console visual quality or feature scope to mobile levels.


## ADR-0016 — Minimum Android hardware baseline

**Status:** ACCEPTED  
**Decision:** The initial minimum Android target for AUTOVERSE is **6 GB of physical RAM** and a **Qualcomm Snapdragon 778G-class system-on-chip**, using **Adreno 642L-class GPU** performance as the reference. MediaTek Dimensity 1080/7050-class devices are provisional equivalents, subject to physical-device validation.  
**Context:** A concrete mobile baseline is required to guide early optimization, scene complexity, memory budgets, and the vehicle/world prototype. RAM capacity alone is insufficient, so CPU and GPU performance are included in the baseline.  
**Consequences:**
- use this baseline for initial Android profiling and resource-budget decisions;
- do not count virtual RAM or memory expansion toward the 6 GB physical RAM requirement;
- do not promise a fixed frame rate or graphics preset solely from these specifications;
- validate candidate equivalent chipsets on real devices under sustained thermal load;
- define an iOS performance-equivalent device target separately through physical-device testing;
- supported OS versions and the full certified-device matrix remain OPEN.


## ADR-0017 — Minimum iOS hardware baseline

**Status:** ACCEPTED  
**Decision:** The initial minimum iOS target for AUTOVERSE is the **standard iPhone 13** with the **A15 Bionic** chip. The iPhone 13 Pro is not the minimum requirement.  
**Context:** The project needs a concrete iOS target alongside the accepted Android baseline. Selecting the standard iPhone 13 broadens the intended iOS audience compared with setting the minimum at the Pro model.  
**Consequences:**
- use a standard iPhone 13 as the initial minimum iOS profiling and optimization target;
- do not treat this device choice as a guarantee of a fixed frame rate, graphics preset, or compatibility with every iOS device;
- validate sustained performance, thermal behavior, memory use, battery impact, and representative gameplay scenes on physical devices;
- the minimum iOS version and complete supported/certified device matrix remain OPEN;
- do not infer direct RAM or chipset equivalence between iPhone and Android devices.
