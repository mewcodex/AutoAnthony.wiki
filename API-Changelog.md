# API Changelog

[English](API-Changelog) | [简体中文](API-更新记录)

This page records public integration changes. It is not the player-facing mod changelog. The documentation and
version table below were verified against AutoAnthony `0.3.147` for Slay the Spire 2 `0.111.x`.

## Current version matrix

Each public surface has its own version. The mod version, API versions, and save schema are separate compatibility
numbers.

| Assembly | API | Version | Responsibility |
| --- | --- | ---: | --- |
| `ChaosCardGenerator` | `ComponentApi` | 3 | Profiles, catalogs, composition, occurrence and value policies |
| `ChaosCardGenerator` | `ComponentPackageApi` | 3 | Atomic component-package registration |
| `ChaosCardGenerator` | `ComponentLocalizationApi` | 2 | Named localization templates bound to RuntimeSpec slots |
| `ChaosCardGenerator` | `ComponentValuationApi` | 1 | Custom opcode/variant valuation routes |
| `ChaosCardGenerator` | `ComponentKeywordApi` | 1 | Stable custom keyword definitions and generation rules |
| `ChaosCardGenerator` | `CardTinkeringApi` | 6 | Profile-aware palette, persistence, valuation, validation, and rebuild |
| `ChaosCardGenerator` | `NativeCardDecompositionApi` | 1 | Read-only reviewed native-card component catalog |
| `AutoAnthony` | `ExternalComponentCharacterApi` | 4 | External profile identity, definitions, runtime host, and Ancient relic bridge |
| `AutoAnthony` | `ComponentPresentationApi` | 2 | Atomic hover-tip route registration |
| `AutoAnthony` | `ComponentRuntimeApi` | 1 | Structured opcode execution routes |
| `AutoAnthony` | `ComponentKeywordRuntimeApi` | 1 | Custom keyword projection into cards and tips |
| `AutoAnthony` | `ComponentRunSettingsApi` | 2 | Local and host-authoritative generation settings |
| `AutoAnthony` | `ComponentGenerationProgressApi` | 1 | Shared card-pool generation overlay |
| `AutoAnthony` | `ComponentTriggerApi` | 1 | Safe player/card trigger dispatch and effective operation values |
| `AutoAnthony` | `ComponentSurpriseApi` | 1 | Generated-card knowledge and concealment queries |
| `AutoAnthony` | `AutoAnthonySettingsApi` | 5 | Read-only snapshot of all user-facing settings |
| `AutoAnthony` | `AutoAnthonyEditorApi` | 2 | Optional external editor capabilities and per-card identity boundary |
| `AutoAnthony` | `AutoAnthonyFreeformCardApi` | 2 | Built-in and profile-aware generated-card host creation |
| `AutoAnthony` | `AutoAnthonyNativeCardApi` | 3 | Built-in and optional external native-card adapters |
| `AutoAnthony` | `AutoAnthonyBalanceAdjustmentApi` | 1 | Optional notification after a live card adopts a rebalanced pool definition |

`CardNameGenerator.RegisterExternalParts` is also public in `0.3.32`. It atomically registers reviewed Chinese and
English name morphology for an external source catalog, but does not have a separate version constant.

## AutoAnthony 0.3.105–0.3.147 — generation fitting and lifecycle safeguards

The public API versions above and snapshot schema 10 remain unchanged. These are implementation and behavior
updates, not a new registration contract.

- Multiplayer startup generates the built-in pools once on the host and transfers the exact snapshot in bounded,
  reliable chunks. Clients install it and acknowledge its gameplay fingerprint before the vanilla run starts.
  Version 0.3.146 registers receivers at lobby construction, repeats the bootstrap before snapshot transfers,
  and adds bounded retry/cancellation. See [Save and Multiplayer](Save-and-Multiplayer).
- Version 0.3.147 invalidates the generated card's initial base Star-cost cache when a canonical model becomes a
  mutable card. Upgrades, temporary discounts, and mutable combat copies retain their normal native behavior.
- Unified X upgrades cover all eligible X payoffs together while excluding costs and negative values. The structured
  `[[amount:scaled_x]]` format handles coefficient/offset expressions such as 3(X+2) = 3X+6; see
  [Runtime and Presentation](Runtime-and-Presentation).
- Dedicated damage-growth modifiers and their count prefixes apply a count once. Valuation and discrete fitting
  account for the full repeat count instead of flattening high-count payoffs. Printed values remain subject to
  whole-card budgets; an expensive component can legitimately retain a small coefficient.
- Named card-target bindings are checked even without legacy reference metadata. Internally owned selections do not
  require a second selector. Editor integrations should continue to use strict `Validate` before committing.
- Starting-pool repair spreads bounded attempts across fresh shells. Component-frequency feedback uses cached
  native occurrence targets, and defensive allocation, contextual Exhaust combinations, and Ancient pool uniqueness
  have received further tuning. These changes affect new generation, not already saved card definitions.
- The default transformation pool respects generated/original pool inclusion even when the source is a retained
  native starter. Explicit transformation choices and third-party pools are not replaced indiscriminately.
- Multiplayer balance-adjustment presentation no longer depends on the local player reaching a particular reward
  hook first. Delayed self-cost changes resolve the live combat card rather than a trigger proxy.
- New focused generator/runtime regressions are included under `tests/`; see [Build and Diagnostics](Build-and-Diagnostics).

## AutoAnthony 0.3.95–0.3.104 — runtime, valuation, and composition fixes

The versioned API contracts in the table remain unchanged. Adapters do not need to re-register their packages.

- Empty-hand conditions reject linked actions requiring existing hand cards. Draw-pile-empty playability rejects
  actions requiring existing draw-pile cards, including selection, transformation, Exhaust and autoplay. Actual
  draw commands remain legal because they can reshuffle. These rules apply during candidate selection and final
  assembly validation. `CardEffectRules.HasValidEmptyPileConditions` exposes the focused check.
- Per-Star-gained-this-turn counts now use an expected count of **3**, previously 1.5, in both generic payoffs and
  legacy hit-count modifiers. Valuation changes affect newly generated cards; saved printed values are not rewritten.
- Live count prefixes and their dedicated hit modifiers consume a count once, rather than squaring it or collapsing
  it to one. Draw-based damage growth excludes opening-hand draws. Rolling growth retains its owning trigger.
- Generated derivative transformations honor their selection count. Generated-card insertion failures remain logged.
- Balance adjustments refresh already-created reward candidates and avoid persisting reward-filter delegates which
  vanilla cannot serialize. When restoring a finished combat, the ready confirmation screen reveals the native
  transition before waiting for input, avoiding a LoadRun/FadeIn wait cycle.
- Description styling preserves entire nested, multiline SmartFormat expressions, including empty `{}` placeholders.
  This fixes raw Sovereign Blade templates without replacing native dynamic variables.
- Generated Basic cards are eligible for the Spiraling Whirlpool enchantment while starting-card replacement is active;
  native enchantment eligibility restrictions remain in force.
- Detailed nested-command observation and combat-end timing are opt-in. See [Build and Diagnostics](Build-and-Diagnostics).

## AutoAnthony 0.3.94 — balance-adjustment integration

- `AutoAnthonySettingsApi` v5 adds the optional biweekly balance-adjustment preference; its immutable snapshot now
  contains all sixteen user-facing settings.
- `AutoAnthonyBalanceAdjustmentApi` v1 lets an optional companion register a definition-change listener. It is
  called after an unedited live deck card adopts a rebalanced pool definition, allowing the companion to rebuild
  cached component indexes or capacity without reflection.
- Pool adjustments compare complete structured definitions. A per-instance definition changed by Card Tinkering is
  not overwritten merely because it still uses the same generated slot ID.

## AutoAnthony 0.3.70 — profile-aware optional editing

- `CardTinkeringApi` v6 enumerates components and keywords by stable Profile ID and exposes localization-independent
  `ComponentCategory` metadata.
- `ExternalComponentCharacterApi` v4 resolves the profile which owns a generated card or is active for a player.
- `AutoAnthonyEditorApi` v2 makes every external editor feature an explicit capability. Registering an AA character
  alone grants no Card Tinkering support.
- `AutoAnthonyFreeformCardApi` v2 can create previews, deck cards, and combat cards through an external Profile's
  registered host, but only after the owning mod opts into freeform creation.
- `AutoAnthonyNativeCardApi` v3 accepts optional external native-card adapters. Registering one opts that Profile into
  native decomposition and freeform creation.
- Custom keyword definitions may expose Chinese and English display names, and editor palettes report base/add/remove
  availability from the resolved Profile's keyword policy.

## Earlier editor contract redesign

- `AutoAnthonySettingsApi` v2 introduced `Current`; v4 expanded its immutable snapshot to fifteen
  user-facing settings. Internal history bookkeeping and temporary generation overrides remain private.
- `CardTinkeringApi` v5 replaces the split `Evaluate*` calls with `Analyze`, `AnalyzeAtX`, and focused queries.
  Component results now include atomic and contextual values, trigger cadence, downside pricing, and resource refund.
- The companion editor no longer reflects into private balance classes or patches private valuation methods.
- The card payload schema advances to 2. Older temporary Card Tinkering payloads are intentionally unsupported.
- `AutoAnthonyEditorApi` v1 adds deterministic identity rerolls and an explicit, save-safe application boundary;
  ordinary tinkering remains unable to rename cards or override portraits.

## AutoAnthony 0.3.42 — structured editing and shared composition

- Published `CardTinkeringApi` v3 for lossless structured-card serialization, production budget inspection,
  composition validation, and description/upgrade rebuilds.
- Published `AutoAnthonySettingsApi` v1 so a companion editor can honor the master switch and the user's
  outside-combat editing preference without reflection.
- Consolidated semantically identical built-in effects onto shared authoring components while preserving old
  character-prefixed aliases for supported snapshots.
- Standardized ordinary next-turn clauses as a trigger plus reusable payoff. Stateful delayed transactions remain
  atomic when they must capture a card, target, current value, or future choice.
- Unified selected-target and enemy-event Poison payoff through `T:Poison`; adapters should model target capability
  structurally rather than introducing wording-specific copies.

This release does not change `ComponentApi.ApiVersion`: the registration/profile contract remains v3. Consumers
that use the new editor surfaces must check their own version constants and require AutoAnthony `0.3.42` or newer.

Built-in legacy Template spellings are migration inputs, not a public list to clone into new packages. Match reusable
effects by RuntimeSpec schema and author against the current catalog IDs.

## AutoAnthony 0.3.32 — external runtime integration

This release extends Component API v3 without changing the original four-argument
`ExternalComponentCharacterRegistration` record.

- `ExternalComponentCharacterApi` is now v3. `RegisterRuntime` binds a profile to its fixed card-slot types,
  run-active predicate, and card pool.
- Persistent generated Powers can reconstruct an external character's concrete card model when their trigger fires
  after play, save/load, or reconnect.
- `GetActiveCardPools` lets vanilla cross-pool effects, including Colorful Philosophers, include active external
  generated pools without reflecting private AutoAnthony methods.
- `ComponentRunSettingsApi` exposes the complete local setting record and resolves the host-owned multiplayer
  carrier.
- `ComponentGenerationProgressApi` exposes the same loading overlay used by built-in generated pools.
- `ComponentTriggerApi` exposes guarded player/card trigger dispatch, captured X/dependency handling, and effective
  operation values.
- `ComponentSurpriseApi` exposes generated-card, known-card, and concealment queries.
- `CardNameGenerator.RegisterExternalParts` replaces reflection-based mutation of the internal name table.

Existing API-v2 external adapters that only use the original character registration remain binary compatible. To
use the new services, declare AutoAnthony `0.3.32` or newer as the dependency; checking only
`ComponentApi.ApiVersion == 3` is insufficient because Component API v3 first shipped before these additive APIs.

### Migration from an older external adapter

1. Keep the existing `ExternalComponentCharacterRegistration` call.
2. Add one `ExternalComponentCharacterRuntimeRegistration` after character registration and before any definitions
   are installed or read.
3. Replace reflection into settings, generation progress, trigger execution, Surprise Mode, and name tables with the
   public APIs above.
4. Generate definitions once on the host, synchronize the complete ordered list, and install it on every peer.
5. Keep the owning mod's snapshot/network fields; AutoAnthony does not create them for an external character.

## AutoAnthony 0.3.10 — Component API v3

- Added stable custom keyword IDs, profile-local generation/upgrade permissions, and runtime keyword adapters.
- Added `ComponentSemanticFlags` for cross-cutting legality instead of inferring semantics from template names or
  localized prose.
- Added named localization templates and text slots bound directly to `OperationRuntimeSpec` values.
- Made package, presentation, and keyword registration atomic and expanded package validation.
- Moved new snapshots to structural upgrade effects and localization IDs; legacy bilingual labels remain migration
  inputs only.
- Unified all five built-in character catalogs and Colorless behind the same reviewed structured-catalog path.

## AutoAnthony 0.3.8 — Component API v2

- Added recipe-preserving catalog composition and automatic weighted contribution to Ultimate Chaos.
- Added profile-local native keyword and keyword-upgrade policy.
- Added the optional external Ancient relic adapter for Archaic Tooth and Dusty Tome.
- Kept external profile identity separate from its borrowed built-in balance archetype.

## AutoAnthony 0.3.7 — Component API v1

The first public release established structured component catalogs, independent occurrence/value policies, custom
runtime and presentation routes, component multiplicity, external fixed card slots, and run-scoped definition
installation.

## Compatibility checklist

- Check every API your adapter actually calls; do not rely on one umbrella number.
- Register packages and external hosts during mod initialization, before the first profile resolution, definition
  install, or operation execution freezes the corresponding registry.
- Use stable ASCII package/profile/opcode/variant/slot IDs and never derive behavior from localized text.
- Treat snapshot schema separately from API version. Current snapshots use schema 10; live schema 5-9 runs migrate
  card-by-card, while schema 1-4 remains history-readable only.
- Preserve old structured routes needed by supported saves, and synchronize host definitions instead of regenerating
  independently on clients.

For current signatures, continue to [API Reference](API-Reference). For a complete character flow, see
[External Character Integration](External-Character-Integration).
