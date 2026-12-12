# AUTOVERSE — Game Design Document

**Version:** 0.1 concept baseline  
**Status:** Pre-production; design intent, not an implementation specification  
**Studio:** KALIIA

## 1. High concept

AUTOVERSE is a persistent online automotive world built around believable vehicle simulation, player freedom, social interaction, and a player-driven economy.

Cars are the entry point. The broader experience is about building a life and identity inside an automotive society. A player may race, repair, tune, trade, own businesses, manage a team, organize events, invest, report on motorsport, or operate a broadcast network.

The game takes early inspiration from the spirit of *Juiced (2005)* but is not intended to be a remake or clone. Its scope expands into a persistent social and economic ecosystem.

## 2. Design pillars

### 2.1 Simulation with accessible interaction
Vehicle behavior and mechanical systems should have meaningful depth. However, the interface must not overwhelm players who simply want to drive and enjoy the world.

### 2.2 Player freedom
Players may pursue several careers. Specialization should emerge from time, experience, cost, and practice rather than a rigid one-career lock.

### 2.3 A living persistent world
Time, weather, businesses, jobs, events, and selected world systems continue according to persistent-world rules even when a player is offline.

### 2.4 Player-driven economy
Players create and consume services, trade goods, run businesses, organize events, and build teams. NPC businesses and agents fill gaps without replacing player agency.

### 2.5 Social participation beyond driving
Spectators, reporters, camera operators, promoters, mechanics, and business owners are first-class participants, not secondary menu features.

### 2.6 Trustworthy persistent state
Money, items, ownership, race outcomes, contracts, and insurance claims require server-side validation and auditable records.

## 3. Player start and progression

The player begins with:
- very limited starting funds,
- one basic vehicle,
- no established professional reputation,
- no mature business,
- access to entry-level driving and work opportunities.

Street-driving activities provide an early route into the automotive scene. Players can later progress toward higher-level street events, sanctioned motorsport, professional teams, and championships.

Progression must not be limited to racing. A player may build a successful garage, parts store, tuning operation, dealership, media company, or event business.

Potential progression dimensions:
- driving skill and racing record,
- professional skills,
- financial stability and business reputation,
- social standing and network,
- team and event history.

Exact progression curves and unlock conditions remain OPEN.

## 4. Vehicle systems

### 4.1 Customization

Customization should cover visual and functional parts, including:
- bumpers, fenders, hoods, body kits, side skirts, spoilers;
- wheels, tires, offset, fitment, tire dimensions;
- ride height, suspension, alignment, camber and related setup;
- paint, finishes, lighting, mirrors, grille, exhaust;
- interior and cockpit components;
- engine, transmission, drivetrain, brakes, cooling, electrical components.

Where technically and design-wise appropriate, a part change must affect vehicle behavior, reliability, durability, appearance, or value. Cosmetic-only items must be clearly distinguished from functional parts.

### 4.2 Mechanical simulation and damage

Vehicle components should have independent condition and failure states. Candidate systems:
- engine health, oil level and pressure, cooling and temperature;
- battery, alternator, starter, electrical faults;
- gearbox, clutch, differential and drivetrain;
- suspension, steering, brakes and tires;
- body panels, glass, lights, alignment and structural damage.

Examples of intended systemic consequences:
- low oil pressure can cause engine damage;
- overheating can reduce performance and cause failures;
- worn suspension can reduce stability;
- gearbox damage can disrupt shifts;
- alternator failure can drain the battery;
- collisions can damage mechanical, electrical, and cosmetic systems.

The dashboard should communicate meaningful vehicle state through functional indicators such as check-engine, oil pressure, coolant temperature, battery/charging, ABS, brake warning, tire pressure, fuel, seatbelt, speed, and RPM. The exact set depends on vehicle type and scope.

### 4.3 Driving experience layers

Two broad experiences are desired:

**Arcade / Hybrid**
- approachable steering and braking;
- optional driving assists;
- manageable cornering and drifting;
- simplified tuning presentation;
- believable but forgiving behavior.

**Simulation**
- detailed weight transfer and per-wheel behavior;
- suspension and tire dynamics;
- throttle/brake sensitivity;
- tire condition and temperature;
- mechanical condition affecting handling;
- deeper setup controls.

DESIGN INTENT: both experiences should share a coherent vehicle and parts model. Differences should primarily come from assists, presentation, and exposed tuning depth. This must be validated in prototypes; it is not yet a locked implementation architecture.

### 4.4 Tuning depth

Accessible setup may use presets and clear upgrade choices. Advanced setup may expose spring/damper behavior, preload, ride height, alignment, gear ratios, differential, tire pressure/compound, and part-specific parameters.

## 5. Careers and professions

Players may pursue multiple professions over time. Candidate roles include:
- street and professional driver;
- mechanic and diagnostic technician;
- tuner / performance specialist;
- painter and body repair specialist;
- parts, engine, and accessory trader;
- garage, shop, dealership, or service-business owner;
- team owner, manager, driver, mechanic, or engineer;
- event organizer and promoter;
- investor and property developer;
- journalist, commentator, camera operator, broadcaster, or media-network owner.

Professional mastery should require investment and practice. Do not force players to choose a single permanent career.

## 6. Jobs, contracts, and shared time

Work should use an order/booking model rather than forcing every task to consume equivalent real-world time.

Example service flow:
1. Customer submits a job request and vehicle condition.
2. Business inspects or evaluates the request.
3. Business quotes price, parts, and estimated completion.
4. Customer accepts or declines.
5. If accepted, funds may be reserved and the job enters the business schedule.
6. Work progresses according to staff, capacity, required parts, and world time.
7. Completion is recorded and payment is settled.

Painting or cosmetic work may use an abstracted booking duration. Mechanical jobs can have different durations and dependencies. Any example durations are balancing values, not real-time simulation commitments.

**Confirmed direction:** shared continuous world time. Offline progress is desired. The technical design must define bounded simulation, catch-up calculations, staffing, costs, and failure handling so that offline progression does not require every entity to run continuously.

## 7. World, environment, and traffic

Desired world features:
- day/night cycle;
- dynamic weather including rain, snow, fog, storms, and temperature variation;
- seasonal changes;
- wet-road grip, tire temperature, visibility, dust, water accumulation, and weather-sensitive driving;
- NPC traffic with varied lawful, hurried, and reckless behavior;
- NPC accidents, breakdowns, and service demand.

Weather may influence:
- vehicle grip and risk;
- race scheduling and event rules;
- repair demand;
- seasonal tire and parts demand;
- market prices and business opportunities.

These effects must be balanced and communicated, not used as arbitrary punishment.

## 8. Police, law, and reputation

Police patrols and traffic enforcement are part of the world. The system may consider:
- driver history;
- vehicle plate;
- color and visible modifications;
- observed driving behavior;
- prior offenses and evidence.

Changing a vehicle's appearance may make identification harder, but should not erase a driver's historical record.

Reputation is multidimensional, not one global number:
- street-racing reputation;
- sanctioned / official racing reputation;
- police standing or notoriety;
- public popularity;
- commercial reputation;
- charisma.

A player may be notorious with police or disliked by the general public while being respected in underground racing. Official motorsport standing may consider both achievements and notoriety in a controlled way.

Charisma may influence sponsorship, media attention, fans, invitations, negotiation, and social influence. It must not replace actual driving skill.

## 9. Economy and player businesses

The economy should support:
- vehicle, part, and accessory trade;
- repair and tuning services;
- stores, garages, dealerships, and workshops;
- event entry fees and prizes;
- tickets and sponsorship;
- property ownership and business expansion;
- contracts, employment, and potentially loans.

Players may own multiple businesses in different districts and expand them over time. A small garage can grow into a large operation; vacant land may support new construction if the eventual world design allows it.

NPC-operated businesses may coexist with player businesses. Their role is to provide baseline services and fill supply gaps, while avoiding an economy that makes player businesses irrelevant.

### 9.1 Accounts and ledger

Candidate account types:
- personal player account;
- business account;
- team treasury;
- event organizer account;
- insurance account;
- escrow / settlement account.

All valuable transactions require server-side validation and an auditable ledger. Administrative corrections must be recorded rather than silently changing balances.

Separate accounting domains may be needed for:
- virtual currency;
- real-money purchase records;
- item ownership and transfer;
- refunds, chargebacks, and insurance claims.

### 9.2 Loans and credit (PROPOSED)

Virtual loans may finance vehicles, businesses, or event participation. Potential mechanics include credit history, repayment schedules, interest, collateral, and default consequences. These are not confirmed rules and require economic balancing.

### 9.3 Events and settlement

Organizers may configure entry fees, capacity, prizes, and organizer compensation. A proposed escrow flow:
- collect entry fees into an event escrow;
- verify event completion and results;
- distribute prizes and organizer share;
- refund eligible participants if the event is cancelled or invalid.

Public and private/invitation events are candidate types. Rules for disputes, disconnects, cheating, and race result verification remain OPEN.

## 10. Paid cosmetics, item transfer, insurance, and wagering

Concept discussed:
- cosmetic skins and visual components may be sold for real money;
- some purchased cosmetics may be transferable or giftable;
- some items may be wagered in player-organized activities;
- severe damage may permanently destroy selected items;
- real-money insurance may cover eligible repair or replacement costs under a policy.

This is a high-risk design area, NOT an approved implementation specification. Before any such feature is designed for production, obtain jurisdiction-specific legal, platform, payment-provider, consumer-protection, gambling, digital-goods, fraud, tax, and chargeback review. Do not assume that virtual currency, item wagering, paid item transfer, or insurance labels make the mechanics legally safe. A safer MVP should exclude real-money wagering and permanent destruction of paid items until review is complete.

## 11. AI business representatives

Player-owned businesses may use AI agents as representatives or assistants.

Desired behavior:
- respond to customers using business information and policies;
- consider customer purchase history and relevant reputation;
- recommend suitable goods or services;
- apply reputation-based discounts within owner-defined limits;
- help manage orders and routine business operations.

**Confirmed constraint:** the agent follows the policies and authority set by the player-owner/manager. It must not exceed configured budgets, discount limits, purchase/sale limits, or other permissions.

Potential later capabilities such as autonomous negotiation or market purchasing are proposals and require strict permission scopes, audit logs, human override, and abuse prevention.

AI must not receive unrestricted access to balances, credentials, or account ownership. Economic actions should go through deterministic server-side authorization and transaction services.

## 12. Teams

Candidate team features:
- team identity, logo, roster, and manager;
- shared garage and vehicles;
- drivers, mechanics, engineers, and staff;
- sponsorship and contracts;
- team treasury and expense records;
- team competitions and championships;
- configurable revenue sharing.

Whether players can buy/sell shares in teams or businesses and receive voting/profit rights is still OPEN.

## 13. Spectators, events, and media

Players who are not racing should be able to watch events.

Candidate spectator experiences:
- free or paid spectator access depending on event type;
- fixed grandstand viewpoints;
- controllable drone or broadcast cameras;
- event information and results.

Official events may sell tickets. Ticket revenue can be allocated according to organizer-defined rules, including prize pool, organizer revenue, and operating costs. Exact percentages are not decided.

Players may create media networks, report on races, operate cameras, commentate, and potentially acquire broadcast rights for important events. Rights, exclusivity, revenue, and moderation rules remain OPEN.

## 14. Progression and social identity

A player's identity should emerge from more than vehicle ownership:
- driving and professional skills;
- career history;
- business success;
- reputation dimensions;
- team membership and achievements;
- social relationships and media presence.

Avoid making wealth the only measure of success. Skill, reliability, reputation, and community contribution should create meaningful opportunities.

## 15. Monetization and trust principles

Monetization is not finalized. Candidate revenue sources may include the base game, optional cosmetics, expansions, or other carefully reviewed services.

Principles:
- avoid pay-to-win advantages in competitive driving;
- communicate purchase and item-loss rules clearly;
- protect account and payment integrity;
- provide transparent transaction history;
- design refunds, chargebacks, moderation, and fraud controls early;
- do not introduce paid random rewards or wagering without explicit legal and platform review.

## 16. First playable experience (PROPOSED)

The first vertical slice should prove only the foundation:
1. one small test environment;
2. one drivable vehicle with a coherent physics setup;
3. basic acceleration, braking, steering, suspension, and tire behavior;
4. a small set of configurable parts or tuning values;
5. a basic damage/condition demonstration;
6. two or more clients connected to an authoritative server;
7. a short repeatable driving or time-trial activity;
8. basic persistence of player and vehicle identity.

Do not attempt the full city, player economy, AI businesses, media network, real-money items, or large-scale MMO concurrency in the first slice.

## 17. Non-goals for the first slice

- full persistent MMO world;
- full vehicle catalog;
- complete mechanical failure simulation;
- real-money marketplace or insurance;
- player-owned businesses;
- autonomous economic AI;
- full police campaign;
- large city traffic simulation;
- full spectator broadcast network.

These may be later goals after core technical risks are reduced.
\n\n## 18. Mobile platform experience\n\n**CONFIRMED DIRECTION:** AUTOVERSE is intended to support mobile as a first-class way to participate in the same persistent world, not merely as a companion app or isolated spin-off. The mobile client should share player identity, progression, vehicle ownership, economy rules, event data, and core career systems with PC/console, subject to platform and product constraints.\n\nThe mobile client must use platform-appropriate controls, UI, rendering settings, streaming budgets, and interaction flows. Feature parity means access to the core game activities, not identical graphics, input methods, screen layouts, or necessarily identical performance.\n\nMobile players should be able to participate in the broader ecosystem, including driving, vehicle ownership and tuning, repair/business workflows, trading, team participation, event registration, spectating, and social activity. The exact feasibility and control design of each activity must be validated on real devices.\n\n### 18.1 Mobile quality tiers (PROPOSED targets)\n\n- **Entry tier:** reduced effects, traffic and view distance; scalable resolution; prioritize stable play around a 30 FPS target where hardware permits.\n- **Mid tier:** balanced effects and scene complexity; target 30–60 FPS depending on device and scene.\n- **High tier:** higher visual quality and effects; pursue 60 FPS where sustained thermal and performance budgets permit.\n\nThese are planning targets, not device guarantees. Final profiles require a tested device matrix, thermal testing, memory budgets, and sustained-session profiling.\n\n### 18.2 Cross-play eligibility\n\n**CONFIRMED:** Cross-play is optional, not forced. An eligible mobile player chooses whether to queue for mobile-only competition or a cross-platform event with PC and console players.\n\n**CONFIRMED:** Mobile players must satisfy minimum experience and competitive-rank requirements before being admitted to cross-play. The exact thresholds are OPEN and must be calibrated using real competitive data.\n\n**PROPOSED additional safeguards:**\n- a driving-skill qualification assessment before first cross-play access;\n- distinct rating records for mobile-only and cross-play competition, preventing one queue's results from silently distorting the other;\n- matchmaking based primarily on demonstrated skill and event rules;\n- device and input-method telemetry for fairness analysis, with privacy-conscious collection;\n- ability to choose mobile-only events even after qualifying for cross-play.\n\nA high rank is an eligibility signal, not proof that touch input is inherently equivalent to a wheel, controller, or keyboard. Event formats and control rules must be tested for fairness. Avoid arbitrary platform handicaps unless measured evidence supports them.\n\n## 19. Design decisions still required\n\n- Final supported mobile operating-system versions and device minimums.\n- Whether all competitive event classes permit touch input or some require compatible controllers.\n- Cross-play rank/experience thresholds and qualification test.\n- Whether cross-play rating is fully separate or partially calibrated against platform-specific ratings.\n- Final mobile graphics and frame-rate targets based on physical-device tests.\n

## 20. Minimum mobile hardware target

**CONFIRMED ANDROID BASELINE:** The initial minimum Android target is 6 GB physical RAM and Qualcomm Snapdragon 778G-class CPU performance with Adreno 642L-class GPU performance. MediaTek Dimensity 1080/7050-class devices are provisional equivalents pending real-device validation. Virtual RAM and memory expansion do not count toward the physical RAM requirement.

This is a baseline for development and optimization, not a guarantee of a particular frame rate or visual preset. The initial iOS minimum target is the standard iPhone 13 (A15 Bionic), selected instead of the Pro model to broaden the intended device audience. This is a development baseline, not a fixed-FPS or compatibility guarantee. The minimum iOS version and final supported/certified-device list remain OPEN and require physical-device testing.
