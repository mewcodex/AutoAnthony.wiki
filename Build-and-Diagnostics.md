# Build and Diagnostics

[English](Build-and-Diagnostics) | [简体中文](构建与诊断)

## Requirements

- Slay the Spire 2 `0.115.0`
- .NET 10 SDK
- Python 3
- PowerShell

```powershell
git clone git@github.com:mewcodex/AutoAnthony.git
cd AutoAnthony
$env:STS2_GAME_DIR = "C:\path\to\Slay the Spire 2"
.\build.ps1
```

Output is written to `ChaosMode/build/AutoAnthony`. `deploy.ps1` copies only the DLL, manifest JSON, and PCK; it does
not deploy PDB files.

## Build audits

The normal build runs:

- structured catalog verification;
- catalog RuntimeSpec verification;
- execution-template coverage;
- localized-text dependency boundary verification;
- an external API consumer compile test.

Run the full deterministic generator suite separately:

```powershell
dotnet run --project .\ChaosCardGenerator\ChaosCardGenerator.csproj -c Release -- --self-test
```

Useful scripts are in `scripts/`. Native valuation reports are generated locally and intentionally excluded from Git;
the scripts and reviewed structural fixtures remain versioned.

## Focused regression tests

After building, keep `STS2_GAME_DIR` set and run the relevant tests from the repository root:

```powershell
dotnet run --project tests/GeneratedStarCostRegression -c Release
dotnet run --project tests/MultiplayerPreparationRegression -c Release
dotnet run --project tests/CounterModifierRegression -c Release
dotnet run --project tests/TransformationPoolRegression -c Release
dotnet run --project tests/ModifierAndAutoplayAudit -c Release -- --regression
dotnet run --project tests/StartingRepairRegression -c Release
dotnet run --project tests/UnifiedXUpgrade -c Release
```

Runtime regressions reference the freshly built mod and game assemblies. They cover isolated code paths without
starting a real multiplayer session; passing them is not a substitute for a host/client playtest. Generator audits
and occurrence probes are authoring tools, not additional normal-play polling.

For Fool and v115, `dotnet run --project tests/FoolComponentRegression -c Release` checks the reviewed native
recipes, arrow/name/slot constraints, self-discount budgets and cold producer-localization recovery. Compile the
external consumer with `dotnet build ApiContractSmoke -c Release -p:Sts2GameDir="C:/path/to/Slay the Spire 2"`.
It compiles the [public examples](https://github.com/mewcodex/AutoAnthony/blob/main/ApiContractSmoke/IntegrationExamples.cs)
against the mod as a separate consumer. To focus on registration, passive budgets or all 85 native Fool upgrades,
run the following after the first build.

```powershell
dotnet run --project tests/FoolComponentRegression -c Release -- --external-registration
dotnet run --project tests/FoolComponentRegression -c Release -- --passive-budget
dotnet run --project tests/FoolComponentRegression -c Release -- --native-upgrades
```

`tests/NativeCardVersionRegression`, `tests/FoolCombatRegression` and `tests/RunLoadRegression` are optional
in-engine test plugins. Use only a disposable game copy and the custom isolated profile described in their READMEs;
never install them into a player's normal game. Run/load testing also verifies that a cold Continue does not
regenerate a complete same-version snapshot. Do not include test DLLs/manifests in a release package.

## Development diagnostics

The standard Release package omits verbose tracing, startup self-audits and timing patches. Setting environment
variables alone cannot enable them in the Workshop DLL. For an isolated development copy, run
`.\build.ps1 -Configuration Debug` or pass `-p:AutoAnthonyDevelopmentDiagnostics=true` when building
`ChaosMode/ChaosMode.csproj`. Install the diagnostic build in the test copy only.

Before starting that copy, set `AUTOANTHONY_VERBOSE_RUNTIME=1` for effect traces or `AUTOANTHONY_PERF_TRACE=1`
for combat-end timing. Restart after changes. Remove the diagnostic build when testing normal performance.
Operational warnings and gameplay safety guards remain in Release.

The bounded lobby preparation/retry timeout documented in [Save and Multiplayer](Save-and-Multiplayer) is a separate
startup protocol safeguard; it is not a timeout for card execution.

The nested-description regression can run without launching the game:

```powershell
pwsh -NoProfile -File .\scripts\Test-DescriptionTokenProtection.ps1
```

## Common integration failures

| Symptom | Check |
| --- | --- |
| Registration frozen | Register every package/route/provider during mod initialization |
| Missing external definition slot | Install contiguous definitions before ModelDb renders or restores the card |
| Component never selected | Confirm it exists in `ComponentCatalog`, has a positive occurrence weight, and passes legality |
| Text and runtime disagree | Ensure every printed variable maps to a named RuntimeSpec slot |
| Multiplayer mismatch | Send the host's complete definition list; do not regenerate independently on clients |
| Power fails after reload | Persist the same profile ID and structured operations, and keep migration routes |
| Choice hangs combat | Await the action and avoid interactive choices at enemy-only timings |

For a bug report, include the mod version, STS2 version, enabled mods, single/multiplayer mode, the generated card's
internal ID, save/reconnect sequence, and the relevant `godot.log` section.
