# AUTOVERSE — Mobile Platform Strategy

**Status:** Product direction accepted; implementation details remain subject to prototype validation.  
**Owner:** KALIIA  
**Related records:** ADR-0013 and ADR-0014 in [DECISIONS.md](DECISIONS.md)

## 1. Product intent

Android and iOS are first-class clients for AUTOVERSE's shared persistent world. Mobile is not limited to a companion application, a separate economy, or a disconnected simplified game mode.

The intended shared foundation includes player identity and account progression; vehicle ownership, configuration, and condition; career skills; virtual economy and inventory; teams, events, businesses, social identity; and world time.

Feature parity means meaningful access to the core game ecosystem. It does not mean identical rendering quality, input methods, screen layouts, frame rates, or unrestricted access to every event format.

## 2. Mobile gameplay experience

The mobile client needs touch-first driving controls with configurable layout and sensitivity; controller support where available; UI redesigned for small screens; scalable graphics; adjustable traffic density, view distance, shadows, resolution, and nonessential detail; and careful bandwidth, memory, storage, battery, and thermal budgets.

Mobile participation should extend beyond driving where practical. Garage management, repair orders, trading, business operations, team administration, event registration, spectating, and social interaction are important parts of the shared world.

## 3. Provisional device quality tiers

| Tier | Intended profile | Planning target |
|---|---|---|
| Entry | Reduced effects, traffic, view distance, scalable resolution | Around 30 FPS where hardware permits |
| Mid | Balanced scene complexity and effects | 30–60 FPS depending on device and scene |
| High | Higher visual quality and effects | Up to 60 FPS where sustained performance permits |

These are planning targets, not device guarantees or final minimum specifications. Define the supported-device matrix through physical-device tests, sustained thermal profiling, memory measurement, and representative gameplay scenes.

## 4. Shared simulation and platform-specific controls

The authoritative vehicle configuration, component condition, event rules, and economy semantics should remain consistent across platforms. Separate input adapters (touch, controller, keyboard/mouse, wheel), UI layouts, rendering profiles, and optional driving assists.

Assists must not silently create different competitive vehicle specifications. Any assist policy that affects competitive outcomes must be explicit, measurable, and governed by event rules.

## 5. Optional cross-play

Cross-play between mobile, PC, and console is optional. A qualified mobile player may select mobile-only competition or an eligible cross-platform event. Qualification is not a permanent migration and does not force the player into cross-play.

### 5.1 Confirmed eligibility gates

A mobile account must meet a minimum account experience requirement and a minimum competitive-rank requirement. Exact values are OPEN and must be chosen from playtest data.

### 5.2 Recommended safeguards (proposed)

- A driving-skill assessment before first cross-play access.
- Server-side eligibility checks at queue entry and race-session creation.
- Separate mobile-only and cross-play rating records initially, or a documented rating calibration model.
- Matchmaking based on demonstrated skill, event format, latency, region, party constraints, and relevant input method.
- Monitoring of completion rates, disconnects, race outcomes, complaints, and control-method performance.
- Ability to revoke eligibility temporarily for disciplinary or integrity reasons under published rules.

A high rank is a qualification signal, not proof that touch input is inherently equivalent to a steering wheel, controller, or keyboard. Fairness must be measured.

## 6. Server and data requirements

The server, not the client, determines account experience, competitive rating and uncertainty, cross-play eligibility, disciplinary restrictions, and event-specific input permissions.

Conceptual records:
- PlatformProfile: platform, device class, client version, supported input methods.
- CompetitiveRating: mode, rating, uncertainty, sample count, season.
- CrossPlayEligibility: thresholds, qualification state, policy version, restriction state.
- InputSession: active input method and event capabilities.

These are design concepts, not final database schemas. Collect only telemetry required for performance and fair matchmaking, with appropriate disclosure and retention limits.

## 7. Required validation before release

- Sustained frame pacing and thermal stability on named devices.
- Memory, battery, storage, and network consumption.
- Touch-control accuracy and accessibility.
- Cross-platform latency and reconnect behavior.
- Server enforcement of experience/rank eligibility.
- Resistance to client-side eligibility tampering.
- Rating integrity and queue separation.
- Fairness analysis across skill cohorts and input methods.
- Platform certification and store-policy compliance.

## 8. Open decisions

- Android/iOS minimum OS versions and supported device list.
- Final entry/mid/high hardware definitions.
- Final graphics and frame-rate targets.
- Exact experience and rank thresholds.
- Qualification assessment design.
- Rating calibration between mobile-only and cross-play.
- Whether specific high-precision event classes require a controller or wheel.