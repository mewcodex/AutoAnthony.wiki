# v113 and Fool integration

[English](v113-and-Fool) | [简体中文](113版与愚者)

> These notes describe an earlier release. For AutoAnthony 0.3.190, see [v115 migration](v115-Migration).

Verified against AutoAnthony **0.3.165** and STS2 **0.113.x**. A third-party character can support AutoAnthony
without supporting Card Tinkering; every editor capability remains a separate opt-in.

## Compatibility

The [API version matrix](API-Changelog) is unchanged. Recompile integrations against the current game and mod
assemblies. `GeneratedCardName` gains optional `MelodyTags`: old three-argument source calls compile, but its
constructor/deconstructor binary signatures changed. Binaries which construct or deconstruct the record need
recompilation even when the API version constants match.

`GeneratedCharacter.Fool` was appended after Colorless without renumbering existing values. There are seven
built-in catalogs (six characters plus Colorless), not seven playable characters.

```csharp
using ChaosCardGenerator;

IComponentCatalog fool = CharacterComponentCatalogs.Get(GeneratedCharacter.Fool);
foreach (ComponentAtom atom in fool.Atoms)
    Inspect(atom.Template, OperationRuntimeSpecCompiler.GetOrCompile(atom));
```

`Inspect` is application code. The catalog contains 84 reviewed native pool cards. Its 60 Fool-specific contracts
are in [`fool_components.json`](https://github.com/mewcodex/AutoAnthony/blob/main/ChaosCardGenerator/Data/fool_components.json);
shared damage, Block and other operations reuse common contracts. Reviewed source recipes are in
[`fool_unit_operations.md`](https://github.com/mewcodex/AutoAnthony/blob/main/fool_unit_operations.md).

## Names and semantic tags

`GeneratedCardName.MelodyTags` is typed name-fragment provenance. Wah/Cho/Ki use `CardTag` values; translated
title text is never an interpreter input. Preserve metadata when copying a name:

```csharp
GeneratedCardName copy = originalName with { };
GeneratedCard normalized = FoolMelodyNames.ApplyNameTags(definition with { Name = copy });
```

When `MelodyTags` is present, `ApplyNameTags` synchronizes only the three melody tags and preserves unrelated tags.
The explicit identity API also normalizes them; it does not bypass normal shell validation. Use the supported
[editor APIs](Card-Tinkering-and-Settings-API) and check the owning external Profile's capabilities before editing.

Generated melody titles may contain only syllables, or syllables plus one body fragment, while avoiding exact
native names. Built-in Ultimate Chaos draws names from all six characters and Colorless; normal profiles use
their own corpus and external profiles retain their registered naming authority.

## Shoot and melody subsets

`F:ShootArrow` is a tag-granting damage modifier. New random assemblies require exactly that modifier plus one
unlinked selected-enemy damage operation, with no other effects, conditions, modifiers or Osty attack. Native
reconstruction data remains exact even for native designs outside this narrower random-assembly rule. Keywords
remain allowed. Use `FoolComponentRules.HasValidShootAssembly` as a focused check, then the full validator.

A nonempty melody subset uses bits **1/2/4 = Wah/Cho/Ki**, masks **1–7** only:

```csharp
ComponentAtom subsetSource = fool.Atoms.First(atom =>
    OperationRuntimeSpecCompiler.GetOrCompile(atom).Flags.Contains("melody_subset_slot"));
ComponentAtom wahOrKi = FoolMelodySubset.WithMask(subsetSource, 5);
```

The helper updates hidden `melody_mask`, the card filter and bilingual text slots together. The mask is a semantic
selector, never a random strength value or upgrade candidate. Runtime filtering uses tags, not names.

## Growth and contextual value

Permanent growth is split into low-frequency trigger and payoff where ownership can be preserved. Restricted
rewards still require Power/Exhaust as for other characters. The Sadness transformation/return transaction has
its own lifecycle and cost; it is not a free return-to-hand bonus.

`ChaosCardModel.ExtraAim` persists accumulated per-card Aim growth. `AutoAnthonyNativeCardApi` copies Show Off's
`IncreasedAim` when importing an instance. Use the adapter rather than replacing accumulated live state with
canonical base values. Upgrade/template metadata is separate from accumulated state.

Use full-card `CardTinkeringApi.Analyze(card)` / `EvaluateBudget(card)` for self-discounts:

- Each printed reduction is bounded by fixed base ordinary Energy.
- Expected savings include intrinsic counts and linked trigger cadence once.
- All self-discounts share a cap at that base Energy, allocated proportionally in component traces.
- Current rate: **700 per future Energy saved**. Reducing a 2-Energy card by 2 at frequency 2 has at most
  **1,400** value, not 2,800. Immediate Energy refunds and Star costs are separate.

Generation, upgrades and editor analysis share this rule. Standalone atomic value has no shell context and cannot
apply the cap. Zero-cost/X legality remains a separate validation rule.

## Native data and saves

The reference has **659 records / 651 classes / 517 contracts / 7 keywords**. All 566 character/Colorless recipes
support exact base/upgraded materialization; 93 special lifecycle records remain reference-only. Read
[`NativeBindings`](Native-Card-Decomposition) for variable identities and upgrade deltas, including zero deltas.

Schema 10 remains current. Complete compatible snapshots restore saved definitions without generating pools to
warm localization caches. Explicit counts for formerly one-card transforms are restored as named slots. A reused
native localization ID is checked against the saved opcode/variant so old effects keep their original prose.

The retired sources are Strength-scaled Block from Expect a Fight, discard-count damage from Memento Mori,
and Expertise's combined Draw-plus-Retain-only-those-cards effect. Their current native generation prior is zero;
saved execution support remains. Shared damage, Block, Draw and hand-Retain still have current sources. Do not
remove an execution route solely because new recipes no longer use it.
