# AUTOVERSE — Mobile Platform Strategy

**Status:** Mobile-first multi-platform strategy accepted; implementation details remain subject to prototype validation.  
**Owner:** KALIIA  
**Related records:** ADR-0013 and ADR-0014 in [DECISIONS.md](DECISIONS.md)

## 1. Product intent and target platforms

AUTOVERSE targets Android/iOS, PC, and console. Android and iOS are first-class clients for the shared persistent world. Development follows a mobile-first baseline: optimize the foundational game loop and resource budgets for a defined mobile target first, then scale presentation and selected capabilities for PC and console. Mobile is not limited to a companion application, a separate economy, or a disconnected simplified game mode.

The intended shared foundation includes player identity and account progression; vehicle ownership, configuration, and condition; career skills; virtual economy and inventory; teams, events, businesses, social identity; and world time.

Feature parity means meaningful access to the core game ecosystem. It does not mean identical rendering quality, input methods, screen layouts, frame rates, or unrestricted access to every event format.

## 2. Mobile gameplay experience

The mobile client needs touch-first driving controls with configurable layout and sensitivity; controller support where available; UI redesigned for small screens; scalable graphics; adjustable traffic density, view distance, shadows, resolution, and nonessential detail; and careful bandwidth, memory, storage, battery, and thermal budgets.

Mobile participation should extend beyond driving where practical. Garage management, repair orders, trading, business operations, team administration, event registration, spectating, and social interaction are important parts of the shared world.

## 3. Mobile baseline and scalable platform tiers

**CONFIRMED MINIMUM ANDROID BASELINE:** 6 GB of physical RAM and a Qualcomm Snapdragon 778G-class SoC, using Adreno 642L-class graphics as the reference GPU. MediaTek Dimensity 1080/7050-class devices are provisional performance equivalents, subject to physical-device profiling. This is the minimum target for the initial mobile optimization baseline, not a guarantee of a particular frame rate or graphics preset.

**CONFIRMED MINIMUM iOS BASELINE:** Standard iPhone 13 (A15 Bionic). The standard model, not iPhone 13 Pro, is the minimum project target. This is an initial optimization baseline, not a guarantee of a particular frame rate, graphics preset, or compatibility with every iOS device. The minimum iOS version and complete supported-device matrix remain OPEN pending physical-device profiling. Android SoC names and RAM figures must not be mapped directly to Apple hardware.

| Tier | Intended profile | Planning target |
|---|---|---|
| Entry | Reduced effects, traffic, view distance, scalable resolution | Around 30 FPS where hardware permits |
| Mid | Balanced scene complexity and effects | 30–60 FPS depending on device and scene |
| High | Higher visual quality and effects | Up to 60 FPS where sustained performance permits |

The mobile profile is the initial optimization baseline. The Android minimum reference is now set to 6 GB physical RAM and Snapdragon 778G-class performance. PC and console should use scalable higher-fidelity profiles rather than being forced to run at mobile visual quality. The hardware baseline is a development target, not a device guarantee or a promise of a fixed frame rate. Define the supported-device matrix through physical-device tests, sustained thermal profiling, memory measurement, and representative gameplay scenes.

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
- Final entry/mid/high hardware definitions beyond the confirmed Android and iOS minimum baselines.
- Minimum iOS version and complete tested/supported iOS device matrix.
- Final graphics and frame-rate targets.
- Exact experience and rank thresholds.
- Qualification assessment design.
- Rating calibration between mobile-only and cross-play.
- Whether specific high-precision event classes require a controller or wheel.

## 9. Mobile-first development workflow

1. Use the confirmed Android minimum baseline (6 GB physical RAM, Snapdragon 778G-class CPU/GPU performance) and the confirmed standard iPhone 13 (A15 Bionic) iOS baseline; validate both on physical devices and expand the device matrix.
2. Build the first driving and world-interaction prototype against mobile CPU, GPU, memory, thermal, battery, and bandwidth budgets.
3. Keep vehicle rules, gameplay state, economy, progression, and server authority platform-independent.
4. Add scalable PC and console presentation profiles without changing the authoritative gameplay contract.
5. Validate network sessions and competitive behavior across platform families.
6. Expand the device matrix before claiming broad compatibility.

Mobile-first is an optimization and validation order, not a commitment to mobile-only scope or permanently limiting PC/console features. Avoid a lowest-common-denominator design: higher-end platforms may receive better visual fidelity, richer noncompetitive detail, and more capable presentation while maintaining fair shared gameplay rules.

## 10. Open platform decisions

- Exact mobile baseline devices, minimum SoC/GPU/RAM/storage, and supported Android/iOS versions.
- PC minimum and recommended specifications.
- Console generation(s) and platform-holder development/certification requirements.
- Whether any optional world simulation or visual population systems scale by platform without affecting competitive outcomes.
