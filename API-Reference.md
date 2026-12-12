# API Reference

[English](API-Reference) | [简体中文](API-参考)

## Generator namespace: `ChaosCardGenerator`

### `NativeCardDecompositionApi` v1

Use `Get(catalogId)` for an exact key or `Resolve(nativeId, templateBindings)` for a native class. Resolve
returns null for an unknown ID or an ambiguous variant without bindings. Use `ExecutionSupport` to decide
whether to enable editing. Preserve the full definition from `TryCreateDefinition`. See
[Native Card Decomposition](Native-Card-Decomposition) for the two different index spaces and upgrade bindings.

### v113 data additions

`GeneratedCharacter.Fool` is appended after Colorless. `GeneratedCardName` has an optional fourth positional
member, `MelodyTags`; consumers which construct/deconstruct it must recompile. Use `FoolMelodyNames.ApplyNameTags`
to normalize typed melody provenance, `FoolMelodySubset.WithMask` for nonempty semantic subsets, and
`FoolComponentRules.HasValidShootAssembly` for the focused arrow restriction. See [v113 and Fool](v113-and-Fool).

`DerivativeSlotCatalog.RestoreSourceCountLocalization(operation, localized, spec)` is a presentation migration
helper for the two originally implicit one-card Transform producers. It does not change RuntimeSpec values or
gameplay. The built-in snapshot loader uses it before derivative binding. New custom components should provide
explicit named numeric slots and localizations from the start instead of relying on this built-in compatibility path.

### `ComponentProfileRequest`

Identifies one generation profile with `ProfileId`, balance `Character`, and `UnlockComponentRoles`. Use stable ASCII
profile IDs. The two-argument constructor is for built-in profiles.

### `ComponentGenerationProfile`

Contains `ShellCatalog`, `ComponentCatalog`, `NameCatalog`, an occurrence-policy factory, and an
`IComponentValuePolicy`. `CreateOccurrencePolicy()` must return fresh pool-scoped state. Its optional
`ComponentKeywordPolicy` independently controls native/custom base-keyword and upgrade availability.

### `ComponentPackageApi`

`Register(ComponentPackageRegistration)` atomically preflights and installs profile, stable named localization,
keyword definitions/upgrades, multiplicity, and custom valuation metadata. Register before the first
`ComponentApi.Resolve`. Duplicate package IDs are rejected without leaving partial registry state.
`IncludeInUltimateChaos` defaults to true and contributes the complete normal source catalog to the weighted union.

`ComponentApi.ComposeCatalog` combines complete source catalogs without losing occurrence weighting. An external
normal profile can be resolved with `UnlockComponentRoles=true` without registering a duplicate Ultimate profile.

### `ImmutableComponentCatalog`

Builds all structural indexes from reviewed `IroncladCardRecipe` values. The historical type name is retained for
binary/source compatibility; it is valid for any balance archetype.

### `ComponentSemanticFlags`

Stable flags for cross-cutting assembly facts: `Beneficial`, `Negative`, `Restricted`, `EnemyDamage`,
`PowerFoundation`, `ScalableReward`, and `SelfCardMovement`. Targets, zones, values, triggers, conditions, execution,
and valuation stay in their dedicated RuntimeSpec/route fields.

### `ComponentLocalizationRegistration`

Registers Chinese/English templates by component `SemanticId`. Named placeholders bind to RuntimeSpec value slots
(`[[damage]]`, `[[hits]]`, `[[energy:energy]]`, `[[stars:stars]]`) or registered text slots (`[[token]]`). Generated
operations persist the small localization ID, not the compiled template. The older `ComponentLocalizedText` exact
sentence registry remains an API v2 compatibility surface only.

### `ComponentKeywordApi`

Registers stable ASCII custom keyword IDs and optional deterministic `IComponentKeywordRule` legality. Recipe and
upgrade records carry those IDs without extending the game's closed enums. A custom keyword is presentation and
classification metadata, not a hidden gameplay effect; its effect still needs structured runtime and valuation routes.

### `IComponentOccurrencePolicy`

- `SourcePriorWeight`: native/source family prior.
- `SelectionWeight`: closed-loop correction after accepted cards.
- `VariantWeight`: choice within a family.
- `Observe`: receives finalized cards only, never failed attempts.

Use `ComponentApi.CreateNativeOccurrencePolicy(catalog)` unless the character needs a custom distribution.

### `IComponentValuePolicy`

Controls numeric scalability, native-value preservation, sampling, clamping, value bonuses, and trigger payoff
scaling. Use `ComponentApi.DefaultValuePolicy` unless you need a fully custom numeric model.

### `IComponentValuation`

Returns finalized effect value in hundredths of one point of single-target damage. Exact opcode/variant routes win
over opcode-wide routes.

`ComponentValuationRegistration` also supports one downside mode:

- `NegativeLinearValuePerUnit > 0`: linear compensation per unit; or
- `NegativeMultiplier > 1`: whole-card multiplicative downside compensation.

Do not set both.

### `CardTinkeringApi` v6

- `SerializeCard` and `DeserializeCard` round-trip the card, RuntimeSpecs, named localization metadata, and upgrade
  value-slot identities.
- `Analyze(card, options)` returns one exact production analysis containing the whole-card budget and every
  operation's atomic/contextual value, trigger multiplier, downside terms, and expected resource refund.
- `AnalyzeAtX(card, resolvedX, balancedValues)` evaluates an Energy-X/Star-X card at a concrete payment.
- `AnalyzeStandaloneComponent` prices one operation outside a card context.
- `GetEffectiveCost` and `GetKeywordValue` expose focused resource/keyword queries.
- `Validate(shell, operations, options)` checks X-resource compatibility, targets, trigger ownership, selectors,
  contextual dependencies, Power legality, self-movement, cost reduction, and whole-assembly invariants. Optional
  relaxed flags exist only for an editor's intermediate drag/drop state.
- `Rebuild` accepts only a valid operation list and regenerates localized descriptions and operation upgrades.
- `GetComponentPrototypes(profileId)` and `GetKeywordPrototypes(profileId)` expose a built-in or external profile's
  actual palette without collapsing ownership to `GeneratedCharacter`.
- `CardTinkeringProfileComponentPrototype.Category` is localization-independent component metadata suitable for
  editor grouping and coloring.

`CardTinkeringEvaluationOptions` defaults to numeric-balanced mode and unresolved X. Set `BalancedValues` to false
only for an aggressive-mode card. All values use hundredths of one point of ordinary single-target damage.

### `ComponentMultiplicity`

- `Repeatable`: ordinary component.
- `SinglePerCard`: at most once on one generated card.
- `UniquePerPool`: at most once in the generated pool.

Register with `ComponentMultiplicityRegistration`. Pool uniqueness is consumed only by accepted finalized cards.

## Runtime namespace: `AutoAnthony`

### Built-in cards in v115

| Question | Public member |
| --- | --- |
| How many built-in slots are registered? | `ChaosCardRegistry.Count`, now a runtime property |
| Which slots belong to this pool? | `ChaosCardRegistry.TypesFor(pool)`, including multiplayer-only models |
| How large is the ordinary layout? | `ChaosRunDefinitions.CountFor(pool)` |
| Which pool and slot own this model? | `ChaosCardRegistry.TryGetGeneratedCardSlot(card.Id, out var pool, out var slot)` |
| Is a generated card multiplayer-only? | `card.MultiplayerConstraint == CardMultiplayerConstraint.MultiplayerOnly` |
| Does the model allow random creation in combat? | `card.CanBeGeneratedInCombat` |

Apply the usual native filters as well. For an external card use `ExternalComponentCharacterApi.TryGetProfileId`
and the owning profile. See [v115 migration](v115-Migration) for the card counts and an example.

### `ComponentRuntimeApi` v2

- `Register(opcode, variant, handler)` registers one route.
- `RegisterPackage(packageId, routes)` validates and commits a route set.
- `HasRoute`, `RegisteredRoutes`, and `RegisteredPackages` support startup inspection without sealing registration.
- Registration freezes when the first operation reaches the extension dispatcher.
- `ComponentRuntimeContext.TryGetValue(slotId, out value)` reads a resolved named value separately from `Amount`.

### `ComponentPresentationApi`

`RegisterPackage` atomically registers optional `IComponentHoverTipProvider` routes. Registration freezes on first
generated hover-tip render.

### `ComponentKeywordRuntimeApi`

`RegisterPackage` maps generator keyword IDs to `IComponentKeywordRuntimeAdapter` instances. An adapter can expose
native `CardKeyword` values, semantic tags, hover tips, and an upgrade callback. Registration freezes on the first
generated-card keyword query.

### `ExternalComponentCharacterApi`

- `Register` declares profile identity, archetype, and energy-icon prefix.
- `RegisterRuntime` optionally declares the fixed slot type table, run-active predicate, and generated card pool.
  With it, persistent Powers reconstruct external cards without patching the private executor, and vanilla
  cross-pool events discover the active external pool.
- An optional `IExternalAncientRelicAdapter` supplies Archaic Tooth and Dusty Tome behavior without a hard-coded
  character ID.
- `InstallDefinitions` replaces one profile's complete run-scoped definition list.
- `GetDefinitions` returns the installed immutable list.
- `ClearDefinitions` removes run-scoped definitions.
- `TryGetProfileId` resolves the stable owner of a generated card; `TryGetActiveProfile` resolves the profile active
  for a player.
- API v4 can construct the registered external fixed-slot host for profile-aware freeform creation.

Character registration freezes when definitions are first installed or read.

### External integration services

- `ComponentRunSettingsApi` returns immutable local settings or resolves the host-authored multiplayer carrier,
  including preserve-original and random-art options.
- `ComponentGenerationProgressApi` exposes the standard pool-generation/loading overlay.
- `ComponentTriggerApi` dispatches custom player/card triggers through normal recursion guards, X snapshots,
  dependency resolution, and selection cleanup. It also exposes effective operation amounts.
- `ComponentSurpriseApi` exposes generated-card, known-card, and concealment queries without UI reflection.
- `CardNameGenerator.RegisterExternalParts` atomically registers reviewed bilingual name morphology without
  reflecting into the built-in name dictionary.

### `AutoAnthonySettingsApi` v5

`Current` returns an immutable `AutoAnthonySettingsSnapshot` containing all sixteen user-facing preferences. It
also derives `AnySurpriseMode` and `ActiveSurpriseMode`. The snapshot reports persisted local choices only; use
`ComponentRunSettingsApi` for effective run generation and multiplayer host settings. The API cannot mutate them. [Storage and settings precedence](Card-Tinkering-and-Settings-API) cover the ModStorage migration.

### `AutoAnthonyBalanceAdjustmentApi` v1

`RegisterDefinitionChangedListener(listener)` registers an optional process-lifetime callback. AutoAnthony invokes
it after a live deck card adopts a balance-adjusted pool definition. Independently edited per-instance definitions
are excluded from that pool mutation. A companion may use the callback to invalidate metadata derived from the old
operation list; it must not mutate unrelated cards or assume that Card Tinkering is installed.

### `AutoAnthonyEditorApi` v2

- `RerollEditorIdentity(card, seed)` deterministically selects a related bilingual name from the profile's name catalog and a
  production-compatible portrait identity without mutating the card.
- `ApplyEditorDefinition(card, definition, identity)` is the explicit boundary that may change one generated card's
  name and art. All non-identity shell fields remain immutable, and the result is stored in saved properties.
- Ordinary portraits exclude Ancient sources. Ancient portraits are restricted to the card character's native
  Ancient sources. Optional art-mod variants fall back to the stable native source when unavailable.
- External profiles grant no editor support by default. `RegisterExternalCapabilities` opts into individual
  `GeneratedCardEditing`, `FreeformCardCreation`, `IdentityReroll`, or `NativeCardDecomposition` features;
  `Supports` lets consumers hide unsupported UI.
- `RegisterIdentityProvider` and the profile-aware reroll/apply overloads let the owning character preserve its own
  names, portrait sources, and Ancient-art rules.

### `AutoAnthonyFreeformCardApi` v2

Profile-aware `CreatePreview`, `CreateForDeck`, and `CreateForCombat` overloads use an external character's registered
runtime host. External use requires explicit `FreeformCardCreation` capability.

### `AutoAnthonyNativeCardApi` v3

`RegisterExternalAdapter` adds an optional exact native-card decomposition adapter for one Profile. It is not part of
ordinary external character integration. Built-in and external definitions can then be queried or materialized
through the same preview path while the adapter remains responsible for copying character-specific instance state.

## Deliberate boundaries

Native execution still contains compatibility branches for built-in templates; custom namespaced opcodes use the
generic runtime registry. The game's keyword enums remain closed, so API v3 stores custom identity as ASCII IDs and
projects it through runtime adapters instead of manufacturing enum members. The owning mod still supplies its save
field, host-authoritative definition synchronization, concrete card classes/art, custom token/orb/status resolution,
and any novel card lifecycle hook.

### `ExternalChaosCardModel`

Base class for concrete fixed-slot card models. Override `ComponentProfileId`, `Slot`, and `Pool`; generated text,
upgrades, trigger dispatch, and operation execution are inherited.

## Validation and failure behavior

Registration throws immediately for non-ASCII IDs, duplicate routes, missing RuntimeSpecs or named localization,
unknown keyword IDs, duplicate semantic IDs, invalid trigger owners, empty catalogs, or a catalog whose character
differs from its profile archetype. Package registries preflight before mutation; treat failures as initialization
errors and retry only after fixing the complete registration.
