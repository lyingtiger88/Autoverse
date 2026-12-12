# Instructions for AI Agents

You are assisting with **AUTOVERSE**, a game developed by **KALIIA**. This file is the required entry point for coding agents and autonomous project assistants.

## 1. Mandatory reading

Before proposing or changing implementation, read:

- `README.md`
- `docs/PROJECT_STATUS.md`
- `docs/GAME_DESIGN.md`
- `docs/MOBILE_PLATFORM_STRATEGY.md`
- `docs/TECHNICAL_ARCHITECTURE.md`
- `docs/ROADMAP.md`
- `docs/DECISIONS.md`

Do not assume that a previous chat is available. The repository is the durable source of project context.

## 2. Truth and status discipline

Never claim that a feature, build, test, integration, or milestone is complete unless repository evidence or an executed test proves it.

Use these labels consistently:

- **CONFIRMED:** explicitly agreed product direction or project decision.
- **PROPOSED:** a design or technical recommendation not yet approved.
- **OPEN:** requires a decision, experiment, or research.
- **IMPLEMENTED:** exists in the repository and has been inspected.
- **VERIFIED:** implemented and validated by a reproducible test.
- **BLOCKED:** cannot proceed because of a named dependency or issue.

The presence of an idea in the GDD does not mean it is implemented. A roadmap item is not complete merely because files or placeholder classes exist.

## 3. Product principles

- AUTOVERSE is an automotive world and social/economic simulation, not merely a racing game.
- Driving and racing are core activities, but multiple non-driving careers must remain viable.
- The underlying vehicle model should be coherent across accessible and simulation-oriented control experiences.
- Keep complexity in the simulation where useful, but make common player interactions understandable.
- Multiplayer and server authority must be considered from the beginning.
- Target platforms are Android/iOS, PC, and console. Development is mobile-first. The accepted initial Android minimum is 6 GB physical RAM and Snapdragon 778G-class CPU/GPU performance (Adreno 642L reference); Dimensity 1080/7050-class equivalents require physical-device validation. The accepted initial iOS minimum is the standard iPhone 13 (A15 Bionic), not the Pro model; the minimum iOS version and full supported-device matrix remain open. Neither platform baseline is an FPS guarantee.
- Keep authoritative simulation, vehicle rules, economy, progression, and competitive outcomes platform-independent; do not mistake mobile-first for mobile-only or a lowest-common-denominator PC/console product.
- Mobile cross-play is opt-in and gated by server-validated minimum experience and competitive rank. Never trust client-submitted eligibility.
- The persistent economy must be auditable, secure, and resistant to client manipulation.
- AI business agents act only within owner-defined permissions and policies.
- The world should continue progressing while a player is offline, but offline simulation must be designed with bounded, testable rules.
- Do not silently remove or weaken a confirmed design pillar. Explain trade-offs and ask for approval when a product decision changes.

## 4. Engineering rules

- Do not introduce a large framework, service, plugin, or external dependency without explaining why it is needed.
- Prefer small vertical slices over broad placeholder implementations.
- Keep gameplay simulation, persistence, economy, identity, and presentation concerns separated.
- The server is authoritative for valuable state: money, inventory ownership, item transfers, race results, contracts, damage persistence, and business operations.
- Never trust client-submitted prices, balances, race results, inventory changes, or business permissions.
- Use stable identifiers and explicit transaction records for persistent entities.
- Treat real-money purchases, tradable items, insurance, wagering, and permanent item destruction as a legal/security review area. Do not implement monetization mechanics as if regulatory approval were already established.
- Document data migrations, failure handling, idempotency, and recovery for persistent systems.
- Do not store secrets, API keys, credentials, private player data, or production endpoints in source control.
- Follow the exact engine version and build instructions once selected. Until then, mark version-specific implementation as provisional.

## 5. Unreal Engine direction

Unreal Engine 5 is the provisional engine choice. The exact minor version and vehicle physics path are not yet locked.

Before building production systems, create and test a small C++ project. Compare the standard Chaos Vehicles system with Chaos Modular Vehicles for the project's needs. Do not assume either provides complete simulation fidelity, robust large-scale networking, or a finished damage/repair economy out of the box.

Use C++ for foundational systems and performance-sensitive, authoritative gameplay. Use Blueprint for iteration, configuration, UI flow, and content scripting where appropriate. Avoid putting critical economic authority exclusively in client-side Blueprint logic.

## 6. Workflow

For every task:

1. Inspect the repository and current branch before editing.
2. Read the relevant design and decision documents.
3. Identify the smallest useful deliverable.
4. State assumptions and risks.
5. Implement only the agreed scope.
6. Run relevant tests/builds and report exact commands and results.
7. Update status, roadmap, and decision records when the project state changes.
8. Summarize changed files, verification evidence, remaining risks, and the next concrete step.

Do not overwrite unrelated work. Do not force-push or rewrite shared history unless explicitly instructed.

## 7. Definition of done

A task is done only when:
- the requested behavior exists,
- relevant tests or manual verification have been run,
- failures and limitations are reported,
- documentation is updated where needed,
- no unverified claims are made.

## 8. Communication

The project owner prefers direct, critical, beginner-friendly explanations. When explaining implementation work, identify exact file paths and the purpose of each change. Avoid unrelated debugging commentary. The owner may communicate in Persian; answer in Persian unless asked otherwise. Keep canonical repository documentation in English unless requested to change it.
