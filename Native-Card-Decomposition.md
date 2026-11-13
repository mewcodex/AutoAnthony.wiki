# Native Card Decomposition

[English](Native-Card-Decomposition) | [简体中文](原版卡牌拆解)

`NativeCardDecompositionApi` is an opt-in, read-only catalog for tools that want to inspect or edit original v113
cards without replacing the native card pools. Reading the catalog never mutates a run.

## Coverage

- 659 records from 651 non-multiplayer native card classes.
- All six character pools and both Colorless rarities.
- Event, Status, Curse, Quest, Token/derivative, Fasten, and DeprecatedCard entries.
- Mad Science is represented by nine explicit type/rider variants.
- 517 component contracts and all seven native card keywords.

Every record is permanently marked `ReferenceOnly=true` and `GenerationEligible=false`.

## Resolve a native card

```csharp
if (!AutoAnthonyNativeCardApi.TryResolve(card, out NativeCardDecomposition recipe))
    return;

foreach (NativeCardComponentDescriptor component in recipe.Components)
    Inspect(component.ComponentId, component.TriggerOwner, component.Arguments);
```

For data-only tools, use `NativeCardDecompositionApi.FindByNativeId`. `MAD_SCIENCE` is intentionally ambiguous;
use `Resolve` with `CardType` and `Rider` bindings, or use the game-side API above.

## Materialization boundary

```csharp
if (!NativeCardDecompositionApi.TryCreateDefinition(recipe.CatalogId,
        out GeneratedCard definition, out IReadOnlyList<string> pending))
{
    ShowReadOnlyRecipe(recipe, pending);
    return;
}
```

All 566 reviewed character/Colorless recipes have executable base definitions and exact native upgrade actions.
The 93 special lifecycle records remain structured and read-only until their Event/Quest/Status/Curse/Token
adapters exist; the API never substitutes an approximate effect.

An editor should keep the original `CardModel` in the deck while browsing, dragging, cancelling, or previewing.
Only a confirmed edit should create and install one freeform `ChaosCardModel`. Untouched original cards and every
native card pool remain unchanged.

Card Tinkering exposes this through the disabled-by-default **Edit native cards** option. It imports native cards as
detached drafts and replaces only cards whose component payload actually changed when the edit is committed.

## v113 bindings and reconstruction

Use `component.Arguments[slotId].NativeBindings` to find the original variable and `ValueTransform`; do not match
numbers or assume that every damage-like field is named `Damage`. Speedster's component `damage` binds to
`SpeedsterPower` with base 3 and `UpgradeDelta = 0`: its native upgrade adds Innate. Zero delta is valid.

The native upgrade projection exposes exact actions, including keyword changes. `Upgradable=true` on a component
slot is not sufficient to infer the native upgrade amount. `HitCount` and calculated hit counts are distinct from
`Repeat`, which still serves non-attack repetition on some cards.

Fool uses typed melody/Shoot tags and records Show Off's Aim growth when importing a live instance. Read the
structured metadata described in [v113 and Fool](v113-and-Fool). Data and source reviews are versioned in the
[migration audit](https://github.com/mewcodex/AutoAnthony/blob/main/docs/game-v0.113-card-audit.md) and
[follow-up audit](https://github.com/mewcodex/AutoAnthony/blob/main/docs/game-v0.113-follow-up-audit.md).
