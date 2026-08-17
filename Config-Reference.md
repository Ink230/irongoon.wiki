# Irongoon configuration reference

Irongoon reloads `config.yaml` when a save is loaded, so Severed Chains does not need to be restarted after most configuration changes. Place the file at `mods/irongoon/config.yaml`, not inside the `US` folder.

Option names and enum values are case-sensitive. This reference follows the bundled `config.yaml` order.

## Seed

## publicSeed

The base seed used for deterministic randomization. Use an eight-digit, 32-bit hexadecimal value such as `2F055604`.

When `useRandomSeedOnNewCampaign` is `FALSE`, this seed applies to every campaign loaded with Irongoon. When it is `TRUE`, a campaign-specific seed is generated and saved when a new campaign starts.

## Characters

## bodyTotalStatsPerLevel

Controls the total points available for Attack, Magic Attack, Defense, and Magic Defense at each character level.

| Value | Description |
|---|---|
| `RANDOMIZE_BOUNDS_PER_LEVEL` | Randomizes the total between the lowest and highest character totals available at that level |
| `MAINTAIN_STOCK` | Keeps each character's stock total, then redistributes it using `bodyTotalStatsDistributionPerLevel` |
| `AVERAGE_ALL_CHARACTERS` | Uses the average total across all characters at that level, then redistributes it |
| `STOCK` | Uses the stock stat values without redistributing them |

## bodyTotalStatsDistributionPerLevel

Controls how the selected total is distributed among the four character body stats.

| Value | Description |
|---|---|
| `RANDOM` | Uses a random distribution for each character and level |
| `DABAS_FIXED` | Uses one Dabas-style distribution per character across all levels |
| `DABAS_PER_LEVEL` | Uses a Dabas-style distribution that may change by level |
| `DABAS_FIXED_CUSTOM` | Reserved custom fixed distribution mode; not implemented |
| `DABAS_PER_LEVEL_CUSTOM` | Reserved custom per-level distribution mode; not implemented |

## hpStatPerLevel

| Value | Description |
|---|---|
| `MAINTAIN_STOCK` | Uses stock character HP |
| `RANDOMIZE_BOUNDS_PER_LEVEL` | Randomizes HP between the lowest and highest character HP values available at each level |
| `RANDOMIZE_STOCK_BOUNDS` | Applies one seeded percentage modifier to the character's stock HP progression |
| `RANDOMIZE_RANDOM_STOCK_BOUNDS` | Applies a newly rolled percentage modifier to stock HP when recalculated |
| `RANDOMIZE_BOUNDS_PERCENT_MODIFIED_PER_LEVEL` | Randomizes within the per-level character bounds and applies the configured percentage bounds |

## hpStatUpperPercentBound

The upper percentage-point bound used by character HP modes that apply percentage modifiers. `150` permits up to a 50% increase.

## hpStatLowerPercentBound

The lower percentage-point bound used by character HP modes that apply percentage modifiers. `75` permits up to a 25% decrease.

## speedStatPerLevel

| Value | Description |
|---|---|
| `MAINTAIN_STOCK` | Uses stock character Speed |
| `RANDOMIZE_BOUNDS` | Randomizes Speed between the lowest and highest character values available at that level |
| `RANDOMIZE_RANDOM_BOUNDS` | Applies a random percentage modifier to the character's stock Speed using the configured bounds |

## speedStatUpperPercentBound

The upper percentage-point bound used by `speedStatPerLevel: RANDOMIZE_RANDOM_BOUNDS`. `150` permits up to a 50% increase over stock Speed.

## speedStatLowerPercentBound

The lower percentage-point bound used by `speedStatPerLevel: RANDOMIZE_RANDOM_BOUNDS`. `30` permits up to a 70% decrease from stock Speed.

## characterElements

Controls normal-form character elements independently from Dragoon elements.

| Value | Description |
|---|---|
| `STOCK` | Uses each character's stock element |
| `RANDOM_CAMPAIGN` | Assigns a seeded element roster for the campaign |
| `RANDOM_BATTLE` | Assigns a new element roster for each battle |

Campaign and battle assignments shuffle the stock character-element roster, so duplicate stock elements remain possible where they already occur.

## characterNoElement

When `TRUE`, No Element has a 50% chance to replace one non-overridden randomized character slot. Divine is rolled separately with its existing 50% insertion rule. This setting has no effect with `characterElements: STOCK`.

## characterElementOverride

A positional list by character ID: Dart, Lavitz, Shana, Rose, Haschel, Albert, Meru, Kongol, and Miranda. Use `skip` or an empty value to leave a slot randomized.

Built-in values are `fire`, `water`, `wind`, `earth`, `dark`, `light`, `thunder`, `noelement`, and `divine`.

```yaml
characterElementOverride: ["skip", "light", "noelement", "skip"]
```

In this example Dart and Rose remain randomized, Lavitz is Light, and Shana is No Element. Overrides apply only to randomized character-element modes.

## Party

## enableAllCharacters

| Value | Description |
|---|---|
| `STOCK` | Leaves character availability under normal story control |
| `PERMANENTLY` | Enables all characters and keeps them enabled |
| `STORY_CONTROLLED` | Enables all characters initially, then allows story progression to control them |

This option only initializes correctly when starting a new campaign. Existing campaigns may require the Severed Chains game-state editor to correct party flags.

## battleParty

| Value | Description |
|---|---|
| `STOCK` | Keeps the current battle party |
| `RANDOM_CAMPAIGN` | Uses a seeded randomized party assignment |
| `RANDOM_BATTLE` | Randomizes the party for each battle |

Only enabled characters are eligible.

## battlePartyOverride

A positional list of character IDs that locks specific battle-party slots. Omitted slots remain randomized.

```yaml
battlePartyOverride: [3, 6]
```

This places Rose in slot 0 and Meru in slot 1, leaving the remaining configured slot randomized. Overrides take priority over `battlePartyPool` and must reference enabled characters.

## battlePartySize

The requested party size from `1` through `3`.

## battlePartyPool

A list of enabled character IDs eligible for randomized slots. An empty list uses every enabled character.

```yaml
battlePartyPool: [0, 3, 6]
```

## battlePartyDuplicates

| Value | Description |
|---|---|
| `TRUE` | Allows the same character to fill more than one randomized slot |
| `FALSE` | Uses each character at most once |

When duplicates are disabled and the eligible pool is smaller than `battlePartySize`, the generated party contains only the available unique characters.

## Dragoons

## dragoonTotalStatsPerLevel

Controls the total points available for Dragoon Attack, Magic Attack, Defense, and Magic Defense at each Dragoon level.

| Value | Description |
|---|---|
| `RANDOMIZE_BOUNDS_PER_LEVEL` | Randomizes the total between the lowest and highest Dragoon totals available at that level |
| `MAINTAIN_STOCK` | Keeps each character's stock Dragoon total, then redistributes it |
| `AVERAGE_ALL_CHARACTERS` | Uses the average Dragoon total across all characters at that level, then redistributes it |
| `STOCK` | Uses the stock Dragoon stat values without redistributing them |

## dragoonTotalStatsDistributionPerLevel

Controls how the selected total is distributed among the four Dragoon stats.

| Value | Description |
|---|---|
| `RANDOM` | Uses a random distribution for each character and Dragoon level |
| `DABAS_FIXED` | Uses one Dabas-style distribution per character across all Dragoon levels |
| `DABAS_PER_LEVEL` | Uses a Dabas-style distribution that may change by Dragoon level |
| `DABAS_FIXED_CUSTOM` | Reserved custom fixed distribution mode; not implemented |
| `DABAS_PER_LEVEL_CUSTOM` | Reserved custom per-level distribution mode; not implemented |

## dragoonElements

Controls Dragoon-form elements independently from `characterElements`.

| Value | Description |
|---|---|
| `STOCK` | Uses Severed Chains' stock Dragoon element, including Divine Dragoon Dart |
| `RANDOM_CAMPAIGN` | Assigns each Dragoon a seeded element for the campaign |
| `RANDOM_BATTLE` | Assigns each Dragoon an element for the current battle |
| `RANDOM_TRANSFORM` | Rolls an element when that character transforms and keeps it until detransformation |

Campaign and battle modes assign without replacement while unique eligible elements remain, then reuse the pool if necessary. Every registered built-in or custom element is eligible except No Element and Divine, which receive their special handling below.

Only the Dragoon's resolved defending element changes. Attack elements, Dragoon spells, items, enemies, weaknesses, resistances, immunities, equipment effects, custom-element behavior, and Dragoon Space effects continue to use Severed Chains' normal combat logic.

## dragoonNoElement

For campaign and battle modes, `TRUE` enables the existing 50% No Element insertion rule. Divine has a separate 50% insertion rule whether this setting is enabled or not. Explicit override slots are never replaced.

For `RANDOM_TRANSFORM`, `TRUE` adds No Element to the equally weighted transform pool; Divine is always in that pool.

## dragoonElementOverride

A positional list by character ID. Use `skip` or an empty value to leave a slot randomized. Overrides apply to all randomized Dragoon modes and are ignored by `STOCK`.

Accepted built-in aliases are `fire`, `water`, `wind`, `earth`, `dark`, `light`, `thunder`, `none`, `noelement`, and `divine`. Custom elements use their full registry ID.

```yaml
dragoonElementOverride: ["fire", "skip", "example_mod:cosmic"]
```

This forces Dart to Fire and Shana to `example_mod:cosmic`, while Lavitz and all unlisted Dragoons remain randomized. An invalid alias or registry ID stops loading with the affected character index in the error.

## Monsters

## monsterTotalStatsPerLevel

Controls Attack, Magic Attack, Defense, and Magic Defense for monsters.

| Value | Description |
|---|---|
| `RANDOMIZE_BOUNDS` | Randomizes combined offensive and defensive stat totals using the configured percentage bounds |
| `MAINTAIN_STOCK` | Uses stock monster body stats |
| `RANDOMIZE_STOCK_BOUNDS` | Applies the configured percentage bounds to each monster's stock values |

## totalStatsMonstersUpperPercentBound

The upper percentage-point modifier for monster body stats. `150` permits up to a 50% increase.

## totalStatsMonstersLowerPercentBound

The lower percentage-point modifier for monster body stats. `50` permits up to a 50% decrease.

## monsterDefenseFloor

The minimum randomized monster Defense value.

## monsterMagicDefenseFloor

The minimum randomized monster Magic Defense value.

## hpStatMonsters

| Value | Description |
|---|---|
| `MAINTAIN_STOCK` | Uses stock monster HP |
| `RANDOMIZE_BOUNDS` | Applies a seeded percentage modifier to stock monster HP using the configured bounds |

## hpStatMonstersUpperPercentBound

The upper percentage-point modifier for monster HP. `150` permits up to a 50% increase.

## hpStatMonstersLowerPercentBound

The lower percentage-point modifier for monster HP. `50` permits up to a 50% decrease.

## speedStatMonsters

| Value | Description |
|---|---|
| `MAINTAIN_STOCK` | Uses stock monster Speed |
| `RANDOMIZE_BOUNDS` | Assigns a seeded Speed between the configured absolute bounds |
| `RANDOMIZE_RANDOM_BOUNDS` | Rolls a new Speed between the configured absolute bounds whenever monster stats are loaded |

## speedStatMonstersUpperBound

The highest absolute Speed value generated by randomized monster Speed modes.

## speedStatMonstersLowerBound

The lowest absolute Speed value generated by randomized monster Speed modes.

## statsVarianceMonsters

| Value | Description |
|---|---|
| `STOCK` | Applies no additional spawn variance |
| `RANDOM_PERCENT_BOUNDS` | Applies an additional random variance when each monster spawns |

The current variance range is hardcoded to ±20% of the already calculated values.

## monsterElements

| Value | Description |
|---|---|
| `MAINTAIN_STOCK` | Uses the stock monster element and elemental immunity |
| `RANDOMIZE` | Assigns a seeded randomized monster element while retaining stock immunity |
| `RANDOMIZE_RANDOM` | Rolls a monster element each time its stats are loaded while retaining stock immunity |
| `RANDOMIZE_AND_TYPINGS` | Assigns seeded randomized element and elemental immunity values |
| `RANDOMIZE_RANDOM_AND_TYPINGS` | Rolls element and elemental immunity values each time monster stats are loaded |

## noElementMonsters

Controls whether No Element is eligible for randomized monster elements and immunities.

| Value | Description |
|---|---|
| `EXCLUDE` | Excludes No Element from both randomized elements and immunities |
| `INCLUDE` | Includes No Element in both randomized elements and immunities |
| `ELEMENTS_ONLY` | Includes No Element only as a monster element |
| `IMMUNITIES_ONLY` | Includes No Element only as an elemental immunity |

## Shops

## shopAvailability

| Value | Description |
|---|---|
| `STOCK` | Keeps every shop available |
| `RANDOM` | Deterministically randomizes whether each shop has inventory |
| `NO_SHOPS` | Removes all shop inventory |
| `NO_ITEMS` | Removes items while retaining equipment |
| `NO_EQUIPMENT` | Removes equipment while retaining items |

## shopQuantity

| Value | Description |
|---|---|
| `STOCK` | Keeps the shop's stock inventory count |
| `RANDOMIZE_BOUNDS` | Assigns a seeded inventory count between the configured bounds |

## shopQuantityUpperBound

The maximum inventory count for `shopQuantity: RANDOMIZE_BOUNDS`.

## shopQuantityLowerBound

The minimum inventory count for `shopQuantity: RANDOMIZE_BOUNDS`.

## shopQuantityLogic

Controls how newly created inventory slots are filled when randomized quantity exceeds the prepared shop contents.

| Value | Description |
|---|---|
| `RESPECT_SHOP_CONTENTS` | Respects item-only or equipment-only content modes when filling compatible shops |
| `FILL_ALL` | Fills every generated slot regardless of the original shop's inventory type |

Mixed-inventory shops may fill with both inventory types under either mode.

## shopContents

| Value | Description |
|---|---|
| `STOCK` | Keeps stock shop entries after quantity, pool, and recall processing |
| `RANDOMIZE_ITEMS` | Randomizes item entries and retains equipment entries |
| `RANDOMIZE_EQUIPMENT` | Randomizes equipment entries and retains item entries |
| `RANDOMIZE_ALL` | Randomizes items as items and equipment as equipment |
| `RANDOMIZE_ALL_MIXED` | Randomizes every entry from a mixed item-and-equipment selection |

`RANDOMIZE_ALL` preserves each slot's inventory type. `RANDOMIZE_ALL_MIXED` allows any randomized slot to become either an item or equipment.

## shopContentsItemPool

A list of full item registry IDs eligible for randomized item slots. An empty list uses all registered items after recalls are removed.

```yaml
shopContentsItemPool: ["lod:healing_potion", "lod:burn_out"]
```

## shopContentsEquipmentPool

A list of full equipment registry IDs eligible for randomized equipment slots. An empty list uses all registered equipment after recalls are removed.

```yaml
shopContentsEquipmentPool: ["lod:bastard_sword"]
```

## shopContentsRecalled

A list of full item or equipment registry IDs removed from stock preparation and random selection. Recalled entries are also removed from explicitly configured pools.

```yaml
shopContentsRecalled: ["lod:sachet", "lod:psyche_bomb_x"]
```

## shopDuplicates

| Value | Description |
|---|---|
| `NONE` | Prevents duplicate randomized entries within a shop |
| `ANY` | Allows duplicate randomized entries within a shop |

## Items

## itemCarryLimit

Sets the maximum combined quantity of each item that may be received when inventory is granted. `0` disables Irongoon's per-item carry limit.

```yaml
itemCarryLimit: 2
```

With this value, the player may hold up to two of each individual item type.

## Additions

Addition assignments are fixed by the active campaign seed and rebuilt when a save loads. Irongoon only randomizes additions already assigned to each character. It does not move additions between characters, borrow animation packages, or insert, remove, reorder, or replace hits.

All primary Addition modes default to `STOCK`. Dependent bounds and toggles are validated at load but ignored while their owning mode is `STOCK`.

### additionUnlocks

| Value | Description |
|---|---|
| `STOCK` | Uses the existing Addition unlock criteria |
| `RANDOMIZE_SEQUENCE` | Selects a seeded mastery-gated Addition first, a different guaranteed starter, then assigns ordered ordinary unlock levels to a shuffled per-character sequence |

`RANDOMIZE_SEQUENCE` uses only additions explicitly profiled as safe for unlock reordering. If a character has fewer than two compatible additions, that character keeps stock unlocks. Save loads recompute transient criteria, unlock state, unlock timestamp, and selected Addition from the campaign seed and current character level. Addition XP and Addition level remain campaign progression and persist whether the underlying stock Addition is locked or unlocked.

### additionUnlockLevelLowerBound and additionUnlockLevelUpperBound

Inclusive ordinary unlock-level range from `2` through `60`, defaulting to `2` and `60`. Level `1` is reserved for the single guaranteed starter. Levels are sampled without replacement when the range is large enough; otherwise ordered duplicate levels are allowed.

### additionBaseStats

Controls base damage and SP totals without transferring hit structures.

| Value | Description |
|---|---|
| `STOCK` | Keeps stock damage and SP |
| `SHUFFLE` | Shuffles totals within the stable compatible per-character Addition pool, then redistributes each total across the destination Addition's existing hits |
| `RANDOMIZE_BOUNDS` | Applies the configured percentage bounds to each Addition's stock total |
| `RANDOMIZE_RANDOM` | Deterministically chooses `STOCK`, `SHUFFLE`, or `RANDOMIZE_BOUNDS` per Addition and enabled field |

`additionRandomizeDamage` and `additionRandomizeSp` independently enable the two fields. Their lower and upper bounds are `additionDamageLowerPercentBound`, `additionDamageUpperPercentBound`, `additionSpLowerPercentBound`, and `additionSpUpperPercentBound`, all defaulting to `50` and `150`.

### additionLevelScaling

Controls the per-level damage and SP multiplier curves. It has the same `STOCK`, `SHUFFLE`, `RANDOMIZE_BOUNDS`, and `RANDOMIZE_RANDOM` values as `additionBaseStats`. Shuffle candidates are grouped by level count and never transfer hit or animation data.

`additionRandomizeDamageScaling` and `additionRandomizeSpScaling` independently enable the curves. Their lower and upper bounds are `additionDamageScalingLowerPercentBound`, `additionDamageScalingUpperPercentBound`, `additionSpScalingLowerPercentBound`, and `additionSpScalingUpperPercentBound`, all defaulting to `50` and `150`.

### additionHitTiming

| Value | Description |
|---|---|
| `STOCK` | Keeps stock timing |
| `RANDOMIZE_BOUNDS` | Applies one coherent seeded percentage to each hit's permitted timing tuple |
| `OVERRIDES` | Applies exact values from `mods/irongoon/addition-hit-overrides.csv` |
| `RANDOMIZE_WITH_OVERRIDES` | Generates bounded timing first, then applies nonblank exact overrides |

`additionHitTimingLowerPercentBound` and `additionHitTimingUpperPercentBound` default to `50` and `150`.

The CSV header is:

```csv
additionId,hitNumber,totalFrames,overlayHitFrameOffset,totalSuccessFrames,overlayStartingFrameOffset
```

Addition IDs are full registry IDs and hit numbers are one-based. Blank timing values inherit the already resolved value. Duplicate Addition/hit rows, unavailable IDs, invalid hit numbers, negative values, and tuples where `totalFrames < overlayHitFrameOffset + totalSuccessFrames + 1` stop campaign initialization with an error.

Only `totalFrames`, `overlayHitFrameOffset`, `totalSuccessFrames`, and `overlayStartingFrameOffset` may change. Hit count, order, final-hit markers, flags, animation scale, audio, camera movement, movement distance and speed, failure animation, models, and assets remain unchanged.

### additionElements

| Value | Description |
|---|---|
| `STOCK` | Adds no Addition element |
| `RANDOMIZE` | Assigns each Addition a seeded registered element for the campaign |

`additionNoElement` includes Severed Chains' No Element entry in the randomized pool when `TRUE`. The resolved Addition element is added to equipment attack elements, so SC's existing multi-element damage, immunity, Dragoon Space, and HUD behavior remains authoritative.

### additionStatuses

| Value | Description |
|---|---|
| `STOCK` | Adds no Addition status |
| `RANDOMIZE` | Assigns one seeded status and chance to each Addition for the campaign |

`additionStatusChanceLowerBound` and `additionStatusChanceUpperBound` are inclusive percentages from `0` through `100`, defaulting to `0` and `100`.

The allowed pool is controlled by:

- `additionStatusAllowPetrify`
- `additionStatusAllowBewitch`
- `additionStatusAllowConfuse`
- `additionStatusAllowFear`
- `additionStatusAllowStun`
- `additionStatusAllowWeaponBlock`
- `additionStatusAllowDispirit`
- `additionStatusAllowPoison`

At least one must be `TRUE` when status randomization is enabled. The status is eligible only after the entire Addition succeeds and rolls at most once. A configured equipment status mask suppresses the Addition status even when the later equipment roll fails because Severed Chains currently exposes one physical-status source per attack.

### Modded additions

Stock additions are explicitly profiled after registries populate. Third-party additions remain stock, including contextual element and status behavior, unless their mod registers an `AdditionProfile` through `GatherAdditionProfilesEvent` and opts into the applicable unlock, stat, scaling, or timing capabilities. Profiled additions participate only while assigned to that character; Irongoon never guesses that an unprofiled custom Addition is compatible.

## Data

## csvDataOverrides

Controls whether files in `mods/irongoon/irongoon-data` override data available directly from Severed Chains.

| Value | Description |
|---|---|
| `FALSE` | Prefers supported Severed Chains data; uses CSV only when SC cannot provide the complete table |
| `TRUE` | Uses a matching CSV as the authoritative source when that file exists; otherwise falls back to supported Severed Chains data |

Selected CSV data is validated and fails with a contextual error if invalid. Irongoon does not silently fall through from an invalid selected source.

## Seed behavior

## useRandomSeedOnNewCampaign

| Value | Description |
|---|---|
| `TRUE` | Generates and saves a new campaign seed when a new campaign starts |
| `FALSE` | Uses `publicSeed` for every campaign |

Use `TRUE` for normal long-term campaigns. `FALSE` is useful when repeatedly restarting from the same prepared save and intentionally reproducing the same public seed.

## Encounters

## battleStage

| Value | Description |
|---|---|
| `STOCK` | Uses the stock battle stage |
| `RANDOM` | Rolls a battle stage each time |
| `RANDOM_FIXED_ENCOUNTER` | Uses a seeded stage fixed by encounter ID |
| `RANDOM_FIXED_SUBMAP` | Uses a seeded stage fixed by submap ID |

## battleStageList

A list of battle-stage IDs used as the randomization pool. An empty list uses the full built-in stage-ID range.

```yaml
battleStageList: [3, 5, 29, 95]
```

## battleMusic

| Value | Description |
|---|---|
| `STOCK` | Uses the stock battle music |
| `RANDOM` | Randomly selects one of Irongoon's supported battle tracks |

The supported Severed Chains music indexes are `702`, `707`, `712`, `717`, `722`, `727`, and `732`.

## escapeChance

| Value | Description |
|---|---|
| `STOCK` | Uses the stock encounter escape chance |
| `RANDOMIZE_BOUNDS` | Rolls an escape chance between the configured bounds each time |
| `RANDOMIZE_BOUNDS_FIXED_ENCOUNTER` | Uses a seeded escape chance fixed by encounter ID |
| `RANDOMIZE_BOUNDS_FIXED_SUBMAP` | Uses a seeded escape chance fixed by submap ID |
| `NO_ESCAPE` | Sets escape chance to 0% |
| `COWARD` | Sets escape chance to 100% |

## escapeChanceUpperBound

The maximum escape percentage generated by a randomized escape mode.

## escapeChanceLowerBound

The minimum escape percentage generated by a randomized escape mode.

## Notes

- Per-level stats accumulate normally, so unusually high or low rolls at one level remain part of later totals
- Percentage bounds use `100` as stock, `50` as −50%, and `150` as +50%
- Lower percentage bounds must be below `100`
- Campaign and fixed modes derive deterministic results from the active Irongoon seed
- Changing installed mods can change Dragoon-element campaign results when those mods register additional eligible elements
