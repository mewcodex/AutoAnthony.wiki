# Save and Multiplayer

[English](Save-and-Multiplayer) | [简体中文](存档与联机)

Generated cards are data, not seed-only reconstruction. Persist and synchronize the complete ordered definition
list, including card data, runtime specs, upgrades, bilingual names/descriptions, portrait identity, and effects.

## Required invariants

- Use the same stable profile ID and component/runtime schema on every peer.
- The host chooses or generates definitions once and sends that exact list to clients.
- Install definitions before a generated card model is rendered, deserialized, or used.
- Preserve contiguous slot order. A card's concrete model type and `Slot` are its stable ModelDb address.
- Derive seeds with a stable algorithm such as SHA-256. Runtime-dependent hashes are not network-safe.
- Every participant needs compatible AutoAnthony and character-mod versions.

`ChaosCompositePower` stores the external profile ID with its structured operations. Multiplayer checksums include a
stable hash of that ID, so delayed and continuous effects resolve against the correct external definition after a
reload or reconnect.

## Built-in lobby preparation (0.3.146+)

The host prepares all built-in pools in the character-selection lobby. Clients do not independently generate a
second set of pools. The host sends a bootstrap followed by reliable snapshot chunks; the receiver checks size,
payload integrity, and the installed gameplay fingerprint before acknowledging readiness. Vanilla run startup waits
for every participant's installation acknowledgement. Host-owned generation settings travel with the preparation.

Handlers are registered when the lobby is constructed, and the bootstrap is sent again immediately before snapshot
chunks. A transfer can be attempted at most three times, with retries at 10-second intervals while peers are missing.
The host's acknowledgement wait is limited to 90 seconds after generation; failure cancels preparation and restores
the lobby rather than silently entering an original-card run. Clients show synchronization progress while receiving.
This timeout belongs only to lobby preparation, not to combat commands.

This built-in transport does not register or invent a third-party character's catalog. External profile owners must
still install compatible packages on every peer and synchronize their own complete definitions through their
integration. See [External Character Integration](External-Character-Integration).

## Multiplayer-only slots and QuickSL

The built-in pools now register 43 extra [multiplayer-only slots](v115-Migration) after the original 606.
Their generation uses a separate random stream and a separate per-pool uniqueness set. Ancient slots keep
their existing indices. A solo run can store a multiplayer definition without making the card eligible for rewards.
The native reference catalog still covers non-multiplayer cards only.

The optional QuickSL 1.9 integration stages a shared checkpoint while the previous run still exists. It can
compress the payload and sends reliable chunks. The receiving side verifies the hash and reconstructs the
checkpoint before the handover. QuickSL remains responsible for its own cleanup and load sequence.
This path is independent of a new lobby's pool transfer and a normal Continue. It provides no public transport
for another mod's data. Keep external definitions in the owning mod's synchronized run state.

When loading older snapshots, do not infer an operation from the current position in a source recipe. In
0.3.190 the built-in loader handles moved Fear and Steady Cadence operations and restores the saved melody
subset, orb type and return threshold. A v0.3.179 test save retained all 606 original definitions and gained
only the missing 43 multiplayer entries. This is a migration example, not a fixed size for custom pools.

## Version migration

Schema 10 is the current structured snapshot format. Live runs from schema 5-9 migrate card-by-card. Schema 1-4
records remain readable by run history, but an active run from those pre-all-pool layouts regenerates its generated
pools rather than installing ambiguous definitions.

When changing an opcode, variant, slot name, or flag:

1. Keep the old runtime route available for every currently supported save version.
2. Migrate the structured record before installation when possible.
3. Regenerate only definitions that cannot be parsed; do not regenerate an otherwise valid whole pool.
4. Treat localized text as display data, never as the migration key.

New snapshots store localization IDs and structured upgrade effects. Legacy bilingual upgrade labels and duplicated
keyword arrays are read only as migration inputs; do not emit them from new integrations.

If a removed card model cannot be restored, use the game's missing-card placeholder rather than mapping the old slot
to a different card.

## Pending balance adjustments

A pending adjustment is valid run state, not by itself evidence of corruption. In 0.3.102+, restoring a finished
combat reveals the native transition once the adjustment screen is ready, before awaiting confirmation. Do not make
an interactive reward hook wait for the caller's post-LoadRun fade-in: that caller is itself awaiting the hook.
Adjusted reward candidates are refreshed before presentation. Reward filters must remain serializable; do not store
custom filter delegates in vanilla `CardReward` options.

In the current multiplayer path, the first reward hook on each device presents the shared pending adjustment; it
does not wait for the local player to be first in the reward iteration. A shared plan is applied only once.

## Reconnect checklist

- Compare mod and API versions before starting the lobby.
- Synchronize next-run settings from the host.
- Verify definition count, slot order, stable signatures, and profile ID before entering combat.
- Install the synchronized definitions exactly once per run state.
- Clear run-scoped definitions only after the run is actually abandoned or completed.

## Cold Continue and reworked native components (0.3.165)

A complete compatible snapshot restores all definitions without generating pools to rebuild presentation caches.
Counts promoted from an implicit one-card Transform are restored as named slots before derivative text binding.
A current native localization ID is reused only when its opcode/variant matches the saved contract; old effects
retain their old prose and execution. A version change by itself is not a reason to reroll a readable card.

Persist complete definitions and names, including `GeneratedCardName.MelodyTags`; displayed names are not a source
of gameplay tags. New generation can change after balance updates, while already saved values remain authoritative.
