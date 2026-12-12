# Migrating to STS2 v0.115.0

[English](v115-Migration) | [简体中文](115版适配)

**AutoAnthony 0.3.190** targets the STS2 public beta. Keep all peers on compatible game and mod builds.
For the current package use [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3786611028)
or [build from source](Build-and-Diagnostics). The v0.3.170 GitHub package targets STS2 v114.

## What an adapter needs to change

1. Recompile with the v115 game assemblies and `AutoAnthony.dll`. All 20 [API version constants](API-Changelog)
   match 0.3.174. C# inlines constants, so they cannot detect a mismatched installed DLL at runtime.
2. Replace fixed card counts and last-two-slot Ancient lookups. Use the built-in registry for slot identity,
   the native card constraints for eligibility, and the actual rarity for Ancient cards.
3. Keep the complete executable definition when editing. A selector may follow the visible components.
4. Use [run settings](Card-Tinkering-and-Settings-API) for generation. The mod handles migrating its own
   preferences to ModStorage. No character mod needs to copy the settings file.

The component API remains v3, runtime API v2, editor catalog API v6 and settings API v5.
`OperationRuntimeSpec` uses schema 1, the native reference data uses schema 2 and built-in run snapshots use schema 10.
Each number versions a different format.

## Registry and multiplayer eligibility

| Built-in pool | Ordinary | Multiplayer only | Registered |
| --- | ---: | ---: | ---: |
| Ironclad | 92 | 5 | 97 |
| Silent | 94 | 5 | 99 |
| Defect | 92 | 5 | 97 |
| Necrobinder | 92 | 5 | 97 |
| Regent | 92 | 5 | 97 |
| Fool | 91 | 6 | 97 |
| Colorless | 53 | 12 | 65 |
| **Total** | **606** | **43** | **649** |

`ChaosCardRegistry.Count` changed from a constant to a property. Older callers can still contain the literal 606.
`ChaosRunDefinitions.CountFor(pool)` returns the ordinary layout size. `ChaosCardRegistry.TypesFor(pool).Count`
includes the appended multiplayer slots. These are registration counts. A given run can expose fewer cards.

After ModelDb initialization, identify one built-in card by its model ID.

```csharp
using AutoAnthony;
using ChaosCardGenerator;
using MegaCrit.Sts2.Core.Entities.Cards;
using MegaCrit.Sts2.Core.Models;

static (GeneratedCharacter Pool, int Slot, bool MultiplayerOnly)? Locate(CardModel card)
{
    if (!ChaosCardRegistry.TryGetGeneratedCardSlot(card.Id, out var pool, out var slot))
        return null;

    return (pool, slot, card.MultiplayerConstraint == CardMultiplayerConstraint.MultiplayerOnly);
}
```

For external cards use `ExternalComponentCharacterApi.TryGetProfileId`. A profile owns its own slots.
For reward or discovery pools, preserve the game's native filters. For **random creation in combat** also check
`card.CanBeGeneratedInCombat`. For example, a player-healing card may appear in rewards while combat discovery
excludes it. Healing Osty alone does not exclude a card.

## Original cards and upgrades

The [native catalog](Native-Card-Decomposition) has 660 non-multiplayer entries, 514 component contracts and
seven keywords. All 567 executable recipes include their native upgrade behavior. The 93 other entries stay
read-only. The 43 multiplayer slots above are generated separately.

- **Harmonic Shield** binds two `block` slots to `Block`. Both go from 5 to 7. Only the second one repeats
  per melody. Preserve both component indices and `TriggerOwner`.
- **Sculpting Strike** binds `Cards` to the number of selected hand cards, 1 → 2. It has two source
  components and a trailing selector. Keep the selector for execution. Show only the visible effects.
- **Steady Cadence** draws for each melody and then clears the melodies once. Binding a saved effect to a
  new operation by source index alone can give the old card the wrong text or behavior.

See [compiled examples](https://github.com/mewcodex/AutoAnthony/blob/main/ApiContractSmoke/IntegrationExamples.cs)
and the [30-card comparison](https://github.com/mewcodex/AutoAnthony/blob/main/docs/game-v0.115-native-audit.zh-CN.md)
covering 25 Fool and 5 Necrobinder cards.

## Fool triggers

A player can lose all melodies and complete another set in the same turn. The game assigns a completion ID to
the play that completed the set. AutoAnthony tracks paid IDs in `ChaosCompositePower.PaidFoolMelodyCompletions`.
The old `FoolAllMelodiesTriggered` boolean was removed. Use the event associated with the play. Avoid writing
the Power's internal accounting state or deducing completion from the hand after nested plays.

| Current operation | Lifetime |
| --- | --- |
| `F:LoseAllMelodies` | Clears the current set once |
| `F:ReplayMelodyCards` | Remaining replays carry into later turns |
| `F:NextShotVulnerable` | Applies to the next qualifying shot against that enemy |
| `F:OnArrowDislodged` | Fires on each dislodge |
| `F:NextShotKills` | Binds the payoff to a kill by the next shot |

Preserve `GeneratedCardName.MelodyTags` and `melody_mask`. Earlier saved effects keep their own lifetimes.
The [save guide](Save-and-Multiplayer) covers older indices, returning cards, and the separate QuickSL checkpoint path.
