# AUTOVERSE — Project Status

**Last updated:** 2026-12-12  
**Project stage:** Pre-production / concept consolidation  
**Repository:** `lyingtiger88/Autoverse`  
**Studio:** KALIIA

## 1. Current state

This repository is being established as the durable source of truth for the AUTOVERSE concept, design, architecture, and roadmap.

At the time of this document:
- The game concept has been discussed and consolidated.
- The project name AUTOVERSE has been selected conceptually.
- KALIIA is the studio identity.
- Unreal Engine 5 is the provisional engine direction.
- Target platforms are mobile (Android/iOS), PC, and console.
- Development baseline is mobile-first: mobile performance and resource budgets constrain foundational design, while PC and console receive scalable quality tiers.
- No playable build, production code, server backend, or validated vehicle simulation is claimed.
- No milestone should be marked complete without implementation evidence.

## 2. Confirmed product direction

The following points were explicitly accepted during concept discussions:

- A global, independent automotive world rather than a racing-only title.
- The player begins with very little money and one basic vehicle, initially entering street-driving culture.
- Players can progress into higher levels of racing and other careers.
- The game should support deep vehicle customization and meaningful mechanical systems.
- Accessible and simulation-oriented driving experiences should coexist.
- Players may become skilled in multiple professions; the game should not force one permanent career.
- Time is continuous and shared across the persistent world. Business jobs can progress while their owner is offline.
- The world includes a day/night cycle, dynamic weather, and seasons.
- NPC traffic has varied driving behavior; police react to player conduct and vehicle/driver history.
- Reputation is multidimensional: street-racing reputation, official-racing reputation, police standing, public popularity, commercial reputation, and charisma are distinct concepts.
- Player businesses can use AI agents as representatives. Agents follow owner-defined policies and permissions, including reputation-aware recommendations and discounts.
- Players not participating in a race can spectate. Official events may sell tickets.
- Players may establish media/broadcasting operations and cover races.
- Players can establish and expand businesses and own businesses in multiple districts.
- Certain purchased cosmetic items were envisioned as transferable/giftable and potentially wagerable; severe crashes may permanently destroy some items.
- Real-money insurance was proposed as a way to cover eligible repair/replacement costs. This remains a high-risk open design area requiring legal and platform review.

## 3. Provisional / proposed design

These ideas are present in the design direction but still require detailed validation or approval:

- A shared underlying vehicle simulation with different assistance and tuning layers.
- A server-authoritative dedicated-server architecture with separate persistent services.
- Escrow for event entry fees and prize distribution.
- Virtual banking, loans, credit history, interest, and default handling.
- Team treasuries, sponsorship, employment contracts, and profit sharing.
- Player-owned property development and larger real-estate systems.
- NPC businesses operating alongside player businesses.
- AI agents that can negotiate or make market transactions within strict owner-set limits.
- A modular economy and service architecture.
- The precise division of game simulation across zones, shards, or instances.

## 4. Major open decisions

1. Supported OS versions and device certification matrix for mobile, PC, and console; the minimum Android hardware baseline is now confirmed.
2. Initial world scale, city layout, and player concurrency targets.
3. Exact Unreal Engine minor version.
4. Vehicle physics implementation: standard Chaos Vehicles, Chaos Modular Vehicles, or a custom/hybrid solution.
5. First playable loop and vertical-slice scope.
6. Backend language, database, hosting model, and service boundaries.
7. Persistence rules for offline world simulation.
8. Economy sinks/sources, inflation control, fraud prevention, and moderation.
9. Legal and platform feasibility of real-money items, transferability, wagering, insurance, and permanent destruction.
10. Team/business ownership and shareholding rules.
11. Monetization model and supported payment regions.
12. Minimum iOS version and the complete mobile device certification matrix; the initial iOS hardware baseline is now set to standard iPhone 13.
13. Exact cross-play experience/rank thresholds, qualification test, and matchmaking calibration.
14. Accessibility, localization, and control-device priorities.

## 5. Immediate priorities

- [ ] Establish repository documentation and agent instructions.
- [x] Confirm target platforms: mobile, PC, and console; adopt a mobile-first development baseline.
- [x] Set the initial Android minimum target: 6 GB physical RAM and Snapdragon 778G-class performance (Adreno 642L-class GPU).
- [x] Set the initial iOS minimum hardware target: standard iPhone 13 (A15 Bionic).
- [ ] Define the minimum iOS version and complete supported OS/device matrix for all target platforms.
- [ ] Create a minimal Unreal C++ vehicle test project.
- [ ] Evaluate handling, suspension, tire behavior, damage hooks, and performance.
- [ ] Test two or more networked clients with server-authoritative vehicle state.
- [ ] Define the first vertical slice and measurable acceptance criteria.
- [ ] Record decisions in `docs/DECISIONS.md`.

## 6. Risks

- **Scope:** the full vision is too large for a first release; staged delivery is mandatory.
- **Vehicle fidelity:** built-in vehicle systems are foundations, not proof of simulation quality.
- **Networking:** vehicle physics, spectators, persistent world state, and high concurrency are difficult and must be prototyped early.
- **Economy security:** client-authoritative money or inventory would invite exploits.
- **Persistence cost:** simulating every NPC and business continuously may be too expensive; offline progression needs bounded rules.
- **Real-money mechanics:** tradable paid items, wagering, insurance, chargebacks, consumer rights, and gambling classifications may create legal and platform restrictions.
- **Content workload:** a believable city, vehicle catalog, interiors, parts, audio, and animation require a realistic content pipeline.

## 7. Status update rule

Update this file whenever a major decision changes, a milestone is verified, a blocker appears, or the next priorities change. Include evidence for every item marked IMPLEMENTED or VERIFIED.


## 8. Mobile-first, cross-platform and cross-play direction

**CONFIRMED:** Mobile (Android/iOS), PC, and console are target platforms. Development follows a mobile-first baseline: establish performance and resource budgets against the mobile target, then scale presentation upward for PC and console. Mobile is part of the product plan from early architecture, with a shared world/economy and access to the core career ecosystem. Mobile is not required to render the same fidelity or use the same interface as PC/console.

**CONFIRMED:** Cross-play is opt-in for each eligible competition/session. Mobile players must meet minimum experience and competitive-rank requirements before entering PC/console cross-play.

**PROPOSED safeguards:** a practical skill assessment, separate mobile-only and cross-play rating records, input/device telemetry for balance analysis, and matchmaking by demonstrated skill rather than platform alone. Rank is an eligibility gate, not proof that touch controls are equally competitive.

**CONFIRMED ANDROID MINIMUM BASELINE:** 6 GB physical RAM and Snapdragon 778G-class SoC/GPU performance (Adreno 642L reference; Dimensity 1080/7050-class devices are provisional equivalents pending testing).

**CONFIRMED iOS MINIMUM BASELINE:** Standard iPhone 13 (A15 Bionic). This is a development/optimization target, not a frame-rate or compatibility guarantee.

**OPEN:** Minimum iOS version, supported OS/device matrix, exact rank/experience thresholds, assessment design, control-device policy, target frame rates, and whether specific high-precision event classes should restrict input types.

## 9. Next priorities

- [x] Define the initial Android minimum hardware target and the standard iPhone 13 iOS minimum; [ ] define remaining supported OS/device matrices for Android, iOS, PC, and console.
- [ ] Build a vehicle prototype with platform-independent vehicle rules and swappable input/presentation layers.
- [ ] Define cross-play eligibility data and test cases before matchmaking implementation.
- [ ] Profile a representative mobile scene on physical low-, mid-, and high-tier devices.
