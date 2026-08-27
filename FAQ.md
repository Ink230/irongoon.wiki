# Frequently asked questions

## What is Irongoon?

Irongoon is a randomizer mod for [Severed Chains](https://github.com/Legend-of-Dragoon-Modding/Severed-Chains). Its original ruleset emphasizes difficulty, restrictions, and campaign seeds that are not guaranteed to be completable, but the configuration can also be used for less restrictive randomizer runs.

The work-in-progress Irongoon ruleset is available [here](https://gist.github.com/Ink230/76197fd8251de5e0927d99077e0c1124)

## Which version does this wiki document?

The wiki tracks current Irongoon `main`, including the upcoming v0.5.0 schema. The latest published release is v0.4.16. Addition randomization, Dragoon spell randomization, and `enableAllDragoons` are current-main/v0.5.0 features and are not all available in v0.4.16.

## How do I install it?

1. Download the desired archive from [Irongoon Releases](https://github.com/Ink230/irongoon/releases)
2. Extract it into the Severed Chains `mods` directory without flattening the archive
3. Confirm the configuration is located at `mods/irongoon/config.yaml`

The old `mods/irongoon/US` data directory is no longer the configuration location

## Where can I build a configuration?

- Read the complete [Config Reference](Config-Reference)
- Copy the full [Config Template](Config-Template)
- Use the [Dragoon Mods Irongoon builder](https://dragoonmods.com/mods/irongoon)

Option names and enum values are case-sensitive

## When is `config.yaml` reloaded?

Irongoon reloads the file when a save is loaded. Most resolved stats and campaign-stable assignments are then rebuilt from the active configuration and seed.

Some settings are new-campaign lifecycle settings and cannot be fully applied to an existing save. These include `enableAllCharacters` and `enableAllDragoons`. Use Severed Chains' game-state editor when an existing save needs party or inventory correction.

## How do seeds work?

`publicSeed` is the base for deterministic modes. Given the same Irongoon version, configuration, registered content, and seed, campaign/fixed modes reproduce their assignments.

Modes explicitly named for a battle, transformation, spawn, or per-use randomization can reroll at that lifecycle boundary. Changing installed mods can also change a result when the eligible registry pool changes.

With `useRandomSeedOnNewCampaign: TRUE`, Irongoon creates and saves a campaign-specific seed when a new campaign starts. With `FALSE`, campaigns use `publicSeed` directly.

## Can I change settings during a campaign?

Yes, but changes intentionally recompute campaign-resolved values when the save is loaded. For example, changing the seed or Dragoon spell unlock mode can change which spell occupies an already-unlocked slot.

Persistent progression such as Addition XP and Addition level remains save data, while transient randomized mappings are rebuilt from the current configuration.

## Why did configuration loading stop with an error?

Current Irongoon validates bounds, required effect pools, external tables, registry IDs, and compatible profile data. It fails loudly instead of silently replacing an invalid explicit configuration.

Read the complete exception, correct the named option or source row, and reload the save. Common causes include a lower bound above its upper bound, no enabled Addition statuses, or no usable Dragoon spell effect type.

## Do custom spells and Additions participate automatically?

No. Irongoon does not guess that third-party content is structurally compatible.

Another mod can opt in a Dragoon spell through `GatherDragoonSpellProfilesEvent` or an Addition through `GatherAdditionProfilesEvent`. Unprofiled custom content remains stock.

## Why did my randomized Addition status not activate?

The Addition must complete successfully. In addition, an equipped status mask takes priority over the randomized Addition status because Severed Chains currently exposes one physical-attack status source. The Addition status remains suppressed even when the equipment status chance later fails.

## Do escape-chance settings currently work?

No. Current Severed Chains no longer exposes Irongoon's former writable global escape-chance value, so Irongoon parses the settings but does not apply them at runtime. The options remain in the schema for compatibility until a safe per-battle integration exists.

## Does a build prove the randomizer works in gameplay?

No. Compilation and packaging verify Java and asset integration, but combat, audio, save lifecycle, and randomized runtime behavior still require targeted Severed Chains gameplay checks
