# Irongoon

Irongoon is a configurable randomizer mod for [Severed Chains](https://github.com/Legend-of-Dragoon-Modding/Severed-Chains). It randomizes character progression, parties, Dragoons, Dragoon spells, Additions, monsters, shops, encounters, and other game systems while preserving seeded campaign results where the selected mode promises determinism.

## Documentation version

This wiki tracks the current [`main`](https://github.com/Ink230/irongoon) branch, including the upcoming v0.5.0 configuration schema. The latest published release is [v0.4.16](https://github.com/Ink230/irongoon/releases/tag/v0.4.16), which does not contain every option documented for v0.5.0.

Use documentation matching the Irongoon build you installed. Unknown enum values or options from a newer build can prevent an older build from loading its configuration.

## Start here

- [Config Reference](Config-Reference) explains every current option and its lifecycle
- [Config Template](Config-Template) provides a complete editable `config.yaml`
- [FAQ](FAQ) covers installation, seeds, reloads, save behavior, and current limitations
- [Code Style](Code-Style) documents the architecture and contribution conventions
- [Dragoon Mods](https://dragoonmods.com/mods/irongoon) provides the web configuration builder

## Installation

1. Download an Irongoon release archive from [GitHub Releases](https://github.com/Ink230/irongoon/releases)
2. Extract the archive into the Severed Chains `mods` directory while preserving its folders
3. Edit `mods/irongoon/config.yaml`, then start or load a campaign

Do not place `config.yaml` or Irongoon data files inside the old `US` directory

## Major systems

- Seeded and per-use character, Dragoon, monster, party, shop, and encounter randomization
- Independent normal-form and Dragoon-form element policies
- Dragoon spell unlock, stat, MP-cost, element, target, and effect randomization
- Addition unlock, damage, SP, scaling, hit-timing, element, and status randomization
- CSV or live Severed Chains data-source selection
- Registry-aware extension events for compatible third-party Dragoon spells and Additions

Irongoon intentionally supports difficult or unwinnable seeds. A game over may be treated as the end of that seed, depending on the ruleset you choose
