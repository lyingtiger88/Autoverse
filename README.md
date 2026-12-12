# AUTOVERSE

**A persistent online automotive world by KALIIA.**

AUTOVERSE is an ambitious multiplayer automotive simulation and social-economy game. Driving and racing are the entry points, not the limits of the experience. Players may become drivers, mechanics, tuners, shop owners, traders, team managers, event promoters, broadcasters, investors, and more.

> **Project stage:** Pre-production / concept and architecture definition.  
> **Platform strategy:** Mobile-first development baseline; ship targets are mobile, PC, and console.  
> **Engine direction:** Unreal Engine 5 (provisional selection; prototype validation required).  
> **Implementation status:** No gameplay implementation is claimed by this documentation.

## Start here (especially for AI agents)

Read these documents in order:

1. [Project status](docs/PROJECT_STATUS.md) — what is decided, proposed, unresolved, and not yet implemented.
2. [Game design document](docs/GAME_DESIGN.md) — the complete product vision and gameplay systems.
3. [Mobile platform strategy](docs/MOBILE_PLATFORM_STRATEGY.md) — mobile scope, performance tiers, and cross-play eligibility.
4. [Technical architecture](docs/TECHNICAL_ARCHITECTURE.md) — proposed technical boundaries and constraints.
5. [Roadmap](docs/ROADMAP.md) — staged development plan and exit criteria.
6. [Decision log](docs/DECISIONS.md) — durable decisions and their status.
7. [AI agent handoff](AGENTS.md) — how to work safely and maintain project continuity.

## Initial Android hardware baseline

The confirmed initial minimum Android target is **6 GB physical RAM** and **Snapdragon 778G-class CPU/GPU performance** (Adreno 642L reference). Dimensity 1080/7050-class devices are provisional equivalents pending physical-device validation. This is a development baseline, not a fixed-FPS guarantee. The initial iOS minimum target is the standard iPhone 13 (A15 Bionic), not the Pro model. The minimum iOS version and complete supported-device matrix remain open; this is a development baseline, not a fixed-FPS guarantee.

## Product identity

- **Game:** AUTOVERSE
- **Developer / studio:** KALIIA
- **High concept:** A living automotive world where players build a life and a business around cars.
- **Design pillars:** believable vehicle simulation, accessible interaction, player-driven economy, persistent world, social participation, and meaningful progression.

## Core promise

A player can begin with one inexpensive car and very little money, then choose their own path. They may become a respected racer, a master mechanic, a successful business owner, a team principal, an event organizer, or a media operator. Multiple careers are allowed; mastery requires time, experience, and investment.

## Important scope warning

The complete vision is much larger than a conventional racing game. Do not attempt to implement every system at once. The project must prove a small, coherent, multiplayer-capable vertical slice before expanding into persistent economy, businesses, media, AI agents, and large-scale world simulation.

## Documentation language

English is the canonical language of the repository so that international collaborators and AI coding agents can use it reliably. The project owner may discuss and receive explanations in Persian. When updating these documents, preserve explicit distinctions between confirmed decisions, proposals, assumptions, and open questions.

## Current next step

Complete pre-production decisions, then build a mobile-baseline vehicle-and-driving prototype in Unreal Engine 5. Validate shared simulation behavior, mobile performance, scalable PC/console presentation, damage representation, multiplayer authority, and development cost before committing to a large content pipeline.
