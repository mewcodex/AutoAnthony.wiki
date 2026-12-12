# Runtime and Presentation

[English](Runtime-and-Presentation) | [简体中文](运行时与提示)

Custom opcodes need a runtime handler. Register all routes during initialization, before any generated operation
executes.

## Runtime package

```csharp
using AutoAnthony;

ComponentRuntimeApi.RegisterPackage(
    "my_watcher:autoanthony:runtime",
    [
        new ComponentRuntimeRoute(
            "watcher_stance",
            "enter_calm",
            new EnterCalmHandler())
    ]);

sealed class EnterCalmHandler : IComponentRuntimeHandler
{
    public async Task<bool> ExecuteAsync(ComponentRuntimeContext context)
    {
        await WatcherActions.EnterCalm(context.Card.Owner, context.Amount);
        return true;
    }
}
```

`WatcherActions` above represents the owning mod's normal game-action implementation. An exact opcode/variant
registration takes priority over an opcode-wide registration (empty variant). Returning `true` completes the
operation. Returning `false` proceeds to the built-in compatibility dispatcher. It does not call another registered
handler for the same operation.

`HasRoute`, `RegisteredRoutes`, and `RegisteredPackages` can be queried during startup without sealing registration.
The first operation that reaches the extension dispatcher seals its route table, even when no handler matches.

## Runtime context

`ComponentRuntimeContext` exposes:

- `Card`, `OperationIndex`, `Operation`, and validated `RuntimeSpec`
- resolved `Amount`, including supported X/dependency scaling
- `TryGetValue(slotId, out value)` for a named numeric slot after applying upgrades, live card values, or the captured
  X. This works for secondary values such as a hit count. It returns `false` for an absent slot.
- `Target`, `CardPlay`, `ChoiceContext`, `IsTriggered`, `EventCard`, and `EventAmount`
- read-only named `CardSlots`
- `RecordDamageDealt`, `ReplaceDrawnCards`, and `SetCardSlot` for sibling-operation state
- `RequestEndTurn()` for the same deferred, play-phase-safe end-turn path used by built-in effects

```csharp
int count = context.TryGetValue("count", out var resolvedCount) ? resolvedCount : 1;
```

Use `Amount` for the primary payoff when it should include an operation dependency. Use `TryGetValue` to read the
slot itself, before dependency scaling and temporary damage/block modifiers. A present slot can legitimately be zero.
`ReplaceDrawnCards` records an independent copy of the actual draw result for later clauses in the same play.
The built-in Skill condition succeeds when that result contains at least one Skill.

Handlers must await all game actions they create. Do not open an interactive choice from an enemy-only timing unless
the owning mechanic has a safe noninteractive path. Do not resolve semantics from localized card text.

## Eligibility and return events in v115

A card with an operation marked `ComponentSemanticFlags.Restricted` fails the built-in random combat-generation
check. Examples include healing the player, raising maximum HP, permanent run growth and post-combat rewards.
Healing Osty alone remains eligible. Use `CanBeGeneratedInCombat` instead of matching individual templates.
Continue to apply the native multiplayer, pool and rarity rules separately.

Two return operations have different lifecycles.

| Operation | Count and timing | Eligible source |
| --- | --- | --- |
| `R:ReturnAfterSkillsPlayed` (Make It So) | Each exact multiple of the threshold, at least 2, among the owner's Skills finished this turn | Draw, Discard or Exhaust |
| `NCR:ReturnFromDiscardOnHighCostPlay` (Right Hand Hand) | The owner's play reaches the Energy threshold in the linked `NCR:WheneverHighCostCardPlayed` operation | Discard only |

Make It So counts completed Skills throughout the turn. Moving the host does not reset this count. A missed
threshold does not trigger a late return. The model checks its live pile, so it cannot pull itself out of Play
during its own resolution. A full hand follows the normal game overflow rule. For Right Hand Hand, follow
the trigger's `ThresholdSlot` with its upgrade applied. Never assume the threshold is always 2.

See [v115 migration](v115-Migration) for cases where a single turn contains multiple melody completions.

## Counts, X expressions, and card caches

`Amount` is already resolved for the active X/dependency context. Do not multiply it by the same count again in a
custom handler. A count prefix and its dedicated damage modifier must consume one count, not produce quadratic growth.

`OperationLocalizedText.ScaledSummonX` uses `[[amount:scaled_x]]`: the fixed `amount` slot is a coefficient and the
`hits` slot carries the X source and offset. For example, coefficient 3 and `hits = X+2` render as **3X+6**; a fixed
`hits` value renders the ordinary product. This is a supported structured format, not a general expression parser.
Bind upgrade effects to these RuntimeSpec slots so unified X upgrades also update the offset correctly.

Since 0.3.147, a canonical generated card becoming mutable invalidates its initial base Star-cost cache. This does
not clear temporary discounts or reset mutable combat copies. Definition replacement/deserialization must continue
to rebuild the card's cached dynamic variables through the existing application lifecycle, rather than merely
changing description text.

## Nested localization templates

Keep SmartFormat expressions intact, including nested expressions, newlines and empty `{}` placeholders. A selector
such as `GainsBlock` is an identifier, not prose to decorate. Since 0.3.102 the built-in keyword highlighter protects
the complete balanced expression; native templates should carry any desired styling inside their literal branches.

## Hover tips

```csharp
ComponentPresentationApi.RegisterPackage(
    "my_watcher:autoanthony:presentation",
    [new ComponentPresentationRoute(
        "watcher_stance", "enter_calm", new CalmHoverTips())]);

sealed class CalmHoverTips : IComponentHoverTipProvider
{
    public IEnumerable<IHoverTip> BuildHoverTips(ComponentPresentationContext context)
    {
        return [WatcherHoverTips.Calm()];
    }
}
```

Presentation routes are optional. Exact opcode/variant routes override an opcode-wide registration using an empty
variant. Providers receive the generated card, operation index, operation, runtime spec, and upgrade state.

Avoid adding a tip that merely repeats the generated card's own same-name Power. Respect AutoAnthony's Surprise Mode:
the host suppresses registered tips when the card should remain hidden.

## Custom keywords

Register a stable ASCII ID in `ComponentPackageRegistration.Keywords`, put that ID on source recipes, and register
its game projection with `ComponentKeywordRuntimeApi.RegisterPackage`. An `IComponentKeywordRuntimeAdapter` may
provide native `CardKeyword` values, semantic card tags, hover tips, and an upgrade callback. The keyword's actual
gameplay and balance still belong to a structured operation with runtime and valuation routes.

Runtime, presentation, and keyword package registration preflights the whole route set before committing it. Prefer
the package APIs so one duplicate route cannot leave a partially registered integration.

## v113 presentation and value contracts

For ordinary Energy decreases, render a quantity of Energy icons, for example `{energyPrefix:energyIcons(2)}`.
Use a numeric cost plus an icon when naming a cost filter or final cost. Do not append another word “cost/Energy”
to the icon quantity. A generic dynamic numeric field must pass its numeric preview value to `energyIcons`, not
the DynamicVar object; the built-in formatter handles this distinction.

Use full-card `CardTinkeringApi.Analyze` / `EvaluateBudget` for self-cost reductions. All self-discounts share one
cap at fixed base Energy after their trigger cadence is applied. They are future savings, not immediate Energy
refunds. The current rate is 700 value units per future Energy saved: reducing a 2-Energy card by 2 twice has
at most 1,400 value, and component traces divide that cap proportionally. Standalone atomic value cannot apply
this shell-aware cap. See [v113 and Fool](v113-and-Fool) for typed melody and arrow rules.
