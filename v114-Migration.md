# v114 migration

[English](v114-Migration) | [简体中文](114版适配)

> These notes describe an earlier release. For AutoAnthony 0.3.190, see [v115 migration](v115-Migration).

AutoAnthony **0.3.170** targets STS2 **v0.114.x**. See the
[release and installation package](https://github.com/mewcodex/AutoAnthony/releases/tag/v0.3.170).
Public API versions and snapshot schema 10 are unchanged. Rebuild integrations against the v114 game assembly.

## Component changes

| Template | Parameters | Contract |
| --- | --- | --- |
| `F:OnKiGained` | none | Persistent event: the first Ki Melody each turn; linked effects remain separate components |
| `F:UpgradeRandomHand` | `amount` | Upgrade the requested random subset of upgradable hand cards |
| `F:TransformHandToTheShot` | `amount`, `shot` text reference | Select hand cards and transform them into The Shot; referenced-card upgrades produce The Shot+ |
| `F:TransformSadnessToCopy` | `amount` | Transform random Sadness in Hand into copies of the source card; requires another beneficial payload and excludes run-persistent restricted effects |
| `F:DislodgeAll` | selected enemy | Dislodge all Arrows belonging to the owner from that enemy |

New/reworked native recipes include Twin Shot, Optimism, Florescence, Growth, Harmonic Shield, Trick Shot, Tune,
and Recall. Updated native keyword upgrades include Quiver gaining Innate, Optimism/Recall removing Exhaust,
and Mythic Form removing Ethereal. Harmonic Shield and Vitriol use explicit native-variable associations rather
than guessing between equal printed numbers.

The native catalog contains 660 records from 652 classes, 515 component contracts, seven keywords, and 567
executable reviewed recipes. All 85 non-multiplayer Fool pool source cards have reconstructable upgrades.

## Existing generated cards

These retired source templates remain executable in saved runs and history: `F:CreateTheShot`,
`F:DiscardShootToHand`, `F:DiscardToDrawTop`, `F:ExhaustShoot`, `F:IfKi`, and `F:NextCardFree`.
The last operation uses an AutoAnthony-owned power because v114 removed the native `FreeCardPower` class.
Older count-scaled The Shot effects write their original damage formula onto the new native Damage variable.
The registered generated-slot layout stays stable to avoid changing saved card IDs and Ancient-slot identity.

`Shoot` is an operation-derived semantic tag. Reusing the name/art/source of an original Shoot card does not
make a generated card Shoot when its operations do not shoot an Arrow.

## Dependencies

AutoAnthony does not require RitsuLib. The local RitsuLib 0.6.15 package chooses its v113 runtime and fails its
AttackHitHook patch on v114; that dependency needs its own compatible update. AutoAnthony's combat checks also
run with it disabled in an isolated profile.
