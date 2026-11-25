# Auto-Anthonyology Wiki

[English](Home) | [简体中文](首页)

Auto-Anthonyology generates a new structured card pool for every Slay the Spire 2 run. This Wiki documents both
player-facing setup and Component API v3 for custom-character authors.

## Players

- [v114 migration](v114-Migration)
- [Installation and build](Build-and-Diagnostics)
- [Save and multiplayer behavior](Save-and-Multiplayer)
- [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3786611028)

## Mod authors

Start with [Component API Overview](Component-API-Overview), then follow
[Authoring a Component Package](Authoring-a-Component-Package). The shortest complete integration path is:

1. Define reviewed native recipes and structured component atoms.
2. Register one generation profile and its stable localization/value/keyword metadata.
3. Register runtime routes for custom opcodes.
4. Register the external character, concrete generated-card slots, and optional runtime host.
5. Generate or restore definitions at run start and synchronize the same definitions to every peer.

The API is framework-neutral. It works with direct `CharacterModel`/`CardPoolModel` implementations and does not
require BaseLib or RitsuLib.

Companion card editors should use the structured [Card Tinkering and Settings API](Card-Tinkering-and-Settings-API)
instead of parsing localized descriptions or reflecting private generator methods.

See [API Changelog](API-Changelog) before updating an adapter. Current package API version: `3`. This Wiki is
verified against AutoAnthony `0.3.170`, targeting STS2 `0.114.x`.

Upgrading from the pre-Fool game version? Read [v113 and Fool integration](v113-and-Fool) for rebuild requirements,
typed name/tag metadata, current native catalog coverage, and save compatibility.
