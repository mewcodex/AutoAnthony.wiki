# Card Tinkering and Settings API

[English](Card-Tinkering-and-Settings-API) | [简体中文](卡牌编辑与设置-API)

This page is for companion mods that inspect or rearrange AutoAnthony cards. It documents the public bridge only;
an editor remains responsible for its own UI, persistence, undo behavior, and multiplayer transport.

For AutoAnthony 0.3.190 target `CardTinkeringApi` v6, `AutoAnthonySettingsApi` v5 and `AutoAnthonyEditorApi` v2.
The version fields are compile-time constants. For a registered profile, use the actual feature query before
enabling an editor action.

```csharp
if (!AutoAnthonyEditorApi.Supports(profileId, ExternalEditorCapabilities.GeneratedCardEditing))
    return;
```

## Rules

- Work with `GeneratedCard`, `GeneratorOperation`, and `OperationRuntimeSpec`; never parse a rendered description.
- Treat RuntimeSpec schema identity as the component identity. Template text is authoring/compatibility metadata.
- Use numeric-balanced mode unless the user explicitly edits an aggressive-mode card.
- Validate the complete proposed operation list before rebuilding or installing it.
- Synchronize the serialized result from one authority in multiplayer. Do not let peers rebuild independently.

## Resolve a profile palette

Use `CardTinkeringApi.GetComponentPrototypes(profileId)` and `GetKeywordPrototypes(profileId)` for built-in and
external profiles. Entries carry the stable profile ID, borrowed balance archetype, structured operation, reference
requirements, and `ComponentCategory`; an editor must not classify components by localized text. A character may
support AutoAnthony without supporting any editor feature, so check `AutoAnthonyEditorApi.Supports(...)` before
offering creation, identity rerolls, or native-card decomposition.

## Read the user's preference

```csharp
AutoAnthonySettingsSnapshot settings = AutoAnthonySettingsApi.Current;
if (!settings.Enabled || !settings.AnytimeCardEditing)
    return;
```

The settings API is read-only. `Current` is one immutable snapshot containing all sixteen user-facing settings:
the master switch, both numeric modes, biweekly balance adjustments, Ultimate Chaos, starting-card replacement,
original-pool preservation, generated-pool inclusion (`AddGeneratedCards`), native-description decomposition (`DecomposeOriginalCards`), random art, anytime editing, generation-mode tips, internal IDs, and the three Surprise modes. Derived
`AnySurpriseMode` and `ActiveSurpriseMode` properties make the mutually exclusive display mode easy to consume.

### Settings on v115

Preferences are stored per account through `ModStorage.For("AutoAnthony")`. On first load with no stored
settings, the mod imports `user://AutoAnthony/settings.json` if it exists. The old file is kept. A stored
ModStorage value takes precedence. Read `AutoAnthonySettingsApi.Current` instead of opening either file.

For run generation, use `ComponentRunSettingsApi.TryResolveMultiplayer(modifiers, out var settings)`.
With the host carrier the result is `true` and the gameplay settings come from the host. Surprise display stays
local. With no carrier it returns `false` and supplies `ComponentRunSettingsApi.Local`. During multiplayer
synchronization, wait for the host's state before generating or installing definitions.
See [Save and Multiplayer](Save-and-Multiplayer).

If a companion caches per-card metadata derived from operation indexes, register one
`AutoAnthonyBalanceAdjustmentApi.RegisterDefinitionChangedListener` callback and rebuild that metadata for the
reported card. AutoAnthony excludes independently edited definitions from pool-wide balance mutations.

## Inspect value

```csharp
CardTinkeringCardAnalysis analysis = CardTinkeringApi.Analyze(card);
CardTinkeringBudgetBreakdown budget = analysis.Budget;

bool aboveEnvelope = analysis.ExceedsOrdinaryUpperBound;
```

The native value currency is one hundredth of one point of ordinary single-target damage. The exact terms are:

- `PositiveValue`: sum of positive finalized effects after trigger composition.
- `LinearCompensation`: additive downside value deducted from the positive side.
- `DownsideMultiplier`: multiplicative capacity granted by strong downside rules; never below `1`.
- `NetValue`: `(PositiveValue - LinearCompensation) / DownsideMultiplier`.
- `OrdinaryUpperBound`: the shell's production upper bound for cost, rarity, type, fields, and mode.
- `EffectiveCost`: the card's resource cost after expected Energy/Star refunds and the shared nonlinear cost curve.
- `PositiveRewardFields`: the number of independently useful reward families used by the envelope.

`analysis.Components` contains both `AtomicValue` and the exact `ContextualValue`, plus trigger cadence, downside
terms, and expected resource refund. `AnalyzeStandaloneComponent` is available for a component outside a card.
Use `AnalyzeAtX(card, x)` for a concrete Energy-X/Star-X payment; `GetEffectiveCost` and `GetKeywordValue` expose the
corresponding focused queries. No public valuation method uses reflection or a copied special-component list.

`ExceedsOrdinaryUpperBound` includes the API's rounding tolerance. Passing this check alone does not establish
generation eligibility. The generator also checks the active share of a card with passive effects and other
composition rules. See the [balance model](https://github.com/mewcodex/AutoAnthony/blob/main/BALANCE_MODEL.md).

## Validate and rebuild

```csharp
IReadOnlyList<GeneratorOperation> proposed = BuildProposedOperations();
CardTinkeringValidationResult validation = CardTinkeringApi.Validate(card, proposed);

if (!validation.IsValid)
{
    ShowErrors(validation.Errors);
    return;
}

GeneratedCard rebuilt = CardTinkeringApi.Rebuild(card, proposed, proposedUpgradeEffects);
```

Validation covers trigger ownership/order, target availability, X-resource compatibility, Power-only operations,
self-card movement, selectors, Grand Finale/return-to-hand costs, numeric self-cost reduction, and contextual
component dependencies. During drag/drop only, pass `CardTinkeringValidationOptions` to allow incomplete triggers,
orphan selectors, or temporarily missing selectors; the default remains strict for save/commit.
Do not repair an invalid result at runtime; keep the original card or ask the user to change the composition.

`CardTargetSlot` is an explicit binding even when legacy reference metadata is absent: `thisCard` denotes the source
card, while another named slot must resolve to its selector. Components owning their own selection (for example,
choosing a generated candidate) do not need a second external selector. Do not infer these relationships from prose.

`Rebuild` retains shell-level upgrade effects, applies the supplied operation upgrades, and renders Chinese and
English descriptions from structured localization. It does not mutate the input card.

## Persist or synchronize an edited card

```csharp
string payload = CardTinkeringApi.SerializeCard(rebuilt);

// Store or transmit payload as an opaque versioned string.
GeneratedCard restored = CardTinkeringApi.DeserializeCard(payload);
```

The payload preserves RuntimeSpecs, localization metadata, and upgrade value-slot IDs. Its schema is independent of
the API version. Treat it as opaque: use the API to deserialize it and reject unsupported schemas instead of editing
the JSON by hand.

In multiplayer, one peer must own the edit. Send that serialized payload to every client and install the same
ordered result. AutoAnthony validates and reconstructs the card but does not provide the editor's network message or
save field.

## Reroll one generated card's identity

Ordinary component editing deliberately preserves a card's name and portrait. A deliberate right-click reroll must
use `AutoAnthonyEditorApi` v2:

```csharp
GeneratedCard rebuilt = CardTinkeringApi.Rebuild(liveCard.Generated, proposed);
AutoAnthonyEditorIdentity identity =
    AutoAnthonyEditorApi.RerollEditorIdentity(rebuilt, seed);
AutoAnthonyEditorApi.ApplyEditorDefinition(liveCard, rebuilt, identity);
```

`RerollEditorIdentity` does not mutate the card. For a fixed card and seed it deterministically selects a related
bilingual name from the profile's name catalog and a related portrait using the production component/cost/type/color ranking. It
preserves the Strike and Form naming rules. Ordinary cards exclude Ancient art; Ancient cards use only their own
character's Ancient sources. Random Card Art variants are retained by source and variant ID, with the native source
as a safe fallback when that cosmetic provider is absent on a save-loading or multiplayer machine.

`ApplyEditorDefinition` is the explicit permission boundary. It may replace the name and one card instance's art,
but still rejects cost, Star cost, type, target, rarity, character, tags, or shell-upgrade changes. The identity and
definition are saved on that card. Direct `ApplyTinkeredDefinition` calls continue to reject identity changes.

For an external profile, call the overloads which take `profileId`. The character mod must explicitly register the
needed `ExternalEditorCapabilities`; ordinary `ExternalComponentCharacterApi.Register` and `RegisterRuntime` calls
grant none. `RegisterIdentityProvider` opts into generated-card editing and identity rerolls. Registering an external
native-card adapter opts into native decomposition and freeform creation. A generation-only AA adapter therefore
does not need to support or depend on Card Tinkering.

## Trigger and atomic-component guidance

An ordinary delayed or event-driven operation should be a trigger plus the same reusable payoff used immediately.
For example, targeted Poison is always `T:Poison`; a compatible enemy-event trigger supplies the event target.

Keep an operation atomic if it must capture a selected card, target, current value, or future choice before firing.
Target-Vulnerable-to-Strength also remains atomic because the practical value of Strength diminishes at very high
Vulnerable stacks. Moving only half of such an operation is invalid even if the localized sentence appears
grammatically separable.

Continue with [API Reference](API-Reference) for the complete surface and [API Changelog](API-Changelog) before
changing an existing integration.
