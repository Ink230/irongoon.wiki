## Irongoon Randomizer v0.4.11

*config.yaml reloads on loading a Save. No need to restart Severed Chains.*

## publicSeed
This is the base seed used to generate the randomness in the randomizer. By using a fixed seed, the randomizer will play the same on repeated playthroughs for different people.

To reroll your seed, generate a 32-bit hexadecimal number (8 digits). A default seed is provided but it is expected to change this seed (and for each playthrough). [Dragoon mods](https://dragoonmods.com/mods/irongoon) has a seed generator.

## useRandomSeedOnNewCampaign
When `TRUE` a seed will be generated for your Campaign automatically. This Campaign seed will be saved to your Campaign. Only this seed will be used, not the publicSeed above. If you make another Campaign, that Campaign will have a different seed.

When `FALSE` only the publicSeed above will be used. This publicSeed will apply to any Campaign loaded with Irongoon.

For long-term playthroughs (where you save and don't restart on game over) setting this to `TRUE` is recommended. For fast restarts with a single pre-ready Campaign save, use `FALSE`.

## bodyTotalStatsPerLevel
| Value | Description |
|---|---|
|RANDOMIZE_BOUNDS_PER_LEVEL|All character's body stats (Attack, Magic Attack, Defense, Magic Defense) are summed. A minimum and maximum is found from the sums. A random value in this bound is chosen as the available total stats per level for the character. These are then distributed (see below) to the body stats.|
|MAINTAIN_STOCK|The character's body stats (Attack, Magic Attack, Defense, Magic Defense) are summed. They are randomly assigned back via a configured distribution.|
|AVERAGE_ALL_CHARACTERS|Similar to RANDOMIZE_BOUNDS_PER_LEVEL but instead of choosing a minimum and maximum of the total stats per character, an average of the total stats is taken.|
|STOCK|The character's body stats are not altered from the source .csv data file.|


## dragoonTotalStatsPerLevel
| Value | Description |
|---|---|
|RANDOMIZE_BOUNDS_PER_LEVEL||
|MAINTAIN_STOCK||
|AVERAGE_ALL_CHARACTERS||
|STOCK||

## monsterTotalStatsPerLevel
| Value | Description |
|---|---|
|RANDOMIZE_BOUNDS|Attack and Magic Attack are summed. Defense and Magic Defense are summed. The two sums are multipled by 1.2, and then multipled by a random percentage (totalStatsMonstersBounds). This value is then split by a random ratio. These two values per sum are then assigned to the two originating values of each sum.|
|MAINTAIN_STOCK|The stock monster body stats are used|
|RANDOMIZE_STOCK_BOUNDS|Use the stock values of the mob but modify them by +/- 50%|

## monsterDefenseFloor
| Value | Description |
|---|---|
|int|Lowest value body defense may be for monsters|

## monsterMagicDefenseFloor
| Value | Description |
|---|---|
|int|Lowest value body magic defense may be for monsters|

## totalStatsMonstersUpperPercentBound
| Value | Description |
|---|---|
|Int32|Will dictate what upper limit percent point modifier is used to adjust monster body stats|

**Example**

Given X as a monster stat, the X stat can be increased by a maximum of the upper bound.

150 => +50% maximum increase of X

## totalStatsMonstersLowerPercentBound
| Value | Description |
|---|---|
|Int32|Will dictate what lower limit percent point modifier is used to adjust monster body stats|

**Example**

Given X as a monster stat, the X stat can be decreased by a maximum of the lower bound.

50 => -50% maximum decrease of X

## nonBaselineStatsUpperPercentBound
| Value | Description |
|---|---|
|Int32|Will dictate what upper limit percent point modifier is used to adjust character HP and speed|

**Example**

Given X as a stat, the X stat can be increased by a maximum of the upper bound.

150 => +50% maximum increase of X

## nonBaselineStatsLowerPercentBound
| Value | Description |
|---|---|
|Int32|Will dictate what lower limit percent point modifier is used to adjust character HP and speed|

**Example**

Given X as a stat, the X stat can be decreased by a maximum of the lower bound.

50 => -50% maximum decrease of X

## bodyTotalStatsBounds
Not implemented

## dragoonStatsBounds
Not implemented

## bodyTotalStatsDistributionPerLevel
| Value | Description |
|---|---|
|RANDOMIZE|The distribution of body stats is different per level but is unique to each character|
|DABAS_FIXED|The distribution of body stats is fixed per level but is unique to each character|
|DABAS_PER_LEVEL|The distribution of body stats is fixed per level but the distribution is shuffled per level|
|DABAS_FIXED_CUSTOM|Not implemented|
|DABAS_PER_LEVEL_CUSTOM|Not implemented|

## dragoonTotalStatsDistributionPerLevel
| Value | Description |
|---|---|
|RANDOMIZE|The distribution of dragoon stats is different per level but is unique to each character|
|DABAS_FIXED|The distribution of dragoon stats is fixed per level but is unique to each character|
|DABAS_PER_LEVEL|The distribution of dragoon stats is fixed per level but the distribution is shuffled per level|
|DABAS_FIXED_CUSTOM|Not implemented|
|DABAS_PER_LEVEL_CUSTOM|Not implemented|

## hpStatPerLevel
| Value | Description |
|---|---|
|MAINTAIN_STOCK|The stock HP of the character is used|
|RANDOMIZE_BOUNDS_PER_LEVEL|The HP stat of a character is calculated between the lowest and highest values found in the .csv character data of all characters HP on a per level basis |
|RANDOMIZE_STOCK_BOUNDS|The stock HP difference per level is modified by a randomly rolled but fixed modifier for every level|
|RANDOMIZE_RANDOM_STOCK_BOUNDS|The stock HP difference per level is modified by a randomly rolled modifier for every level|
|RANDOMIZE_BOUNDS_PERCENT_MODIFIED_PER_LEVEL|Same as RANDOMIZE_BOUNDS_PER_LEVEL except the available HP points per level is adjusted by a percentage modifier by percentage point bounds|


## hpStatUpperPercentBound
| Value | Description |
|---|---|
|Int32|Will dictate what upper limit percent point modifier is used to adjust character HP for hpStatPerLevel = RANDOMIZE_BOUNDS_PERCENT_MODIFIED_PER_LEVEL|

**Example**

Given X as character HP, X can be increased by the percent bounds value.

150 => +50% maximum increase of X

## hpStatLowerPercentBound
| Value | Description |
|---|---|
|Int32|Will dictate what lower limit percent point modifier is used to adjust character HP for hpStatPerLevel = RANDOMIZE_BOUNDS_PERCENT_MODIFIED_PER_LEVEL|

**Example**

Given X as character HP, X can be decreased by the percent bounds value.

50 => -50% maximum reduction of X

## speedStatPerLevel
| Value | Description |
|---|---|
|MAINTAIN_STOCK|The stock speed stat of the character is used|
|RANDOMIZE_BOUNDS|The speed stat of a character is calculated between the lowest and highest values found in the .csv character data of all characters|
|RANDOMIZE_RANDOM_BOUNDS|The stock speed stat of the character is calculated by a random percentage between two percentage point bounds. Uses nonBaselineStats bounds.|

## hpStatMonsters
| Value | Description |
|---|---|
|MAINTAIN_STOCK|The stock HP stat of the monster is used|
|RANDOMIZE_BOUNDS|The HP stat is calculated by a random percentage between two percentage point bounds|

## hpStatMonstersUpperPercentBound
| Value | Description |
|---|---|
|Int32|Will dictate what upper limit percent point modifier is used to adjust monster HP|

**Example**

Given X as monster HP, X can be increased by the percent bounds value.

150 => +50% maximum increase of X

## hpStatMonstersLowerPercentBound
| Value | Description |
|---|---|
|Int32|Will dictate what lower limit percent point modifier is used to adjust monster HP|

**Example**

Given X as monster HP, X can be decreased by the percent bounds value.

50 => -50% maximum reduction of X

## speedStatMonsters
| Value | Description |
|---|---|
|MAINTAIN_STOCK|The stock speed stat of the monster is used|
|RANDOMIZE_BOUNDS|The speed stat is calculated between two given bounds|
|RANDOMIZE_RANDOM_BOUNDS|The speed stat is calculated as RANDOMIZE_BOUNDS but is recalculated randomly on each monster stat load|

## speedStatMonstersUpperBound
| Value | Description |
|---|---|
|Int32|Will dictate what upper limit percent point modifier is used to adjust monster HP|

**Example**

Given X as speed, X can be randomly generated at or below the upper bound.

## speedStatMonstersLowerBound
| Value | Description |
|---|---|
|Int32|Will dictate what lower limit percent point modifier is used to adjust monster HP|

**Example**

Given X as speed, X can be randomly generated at or above the lower bound.

## statsVarianceMonsters
| Value | Description |
|---|---|
|STOCK|Use no variance|
|RANDOM_PERCENT_BOUND|Provide a random variance to each spawned mob. The base randomizer is the same for every mob, but additional variance is different on each monster spawn|

Currently hardcoded to be +/- 20% of the already calculated values.

## monsterElements
| Value | Description |
|---|---|
|MAINTAIN_STOCK|Monster elements remain stock, they are not randomized|
|RANDOMIZE|Monster elements are randomized once|
|RANDOMIZE_RANDOM|Monster elements are randomized on every encounter|
|RANDOMIZE_AND_TYPINGS|Monster elements and monster immunities are randomized once|
|RANDOMIZE_RANDOM_AND_TYPINGS|Monster elements and monster immunities are randomized on every encounter|

## noElementMonsters
| Value | Description |
|---|---|
|EXCLUDE|Do not include the 'No Element' element in monster immunity logic|
|INCLUDE|Include the 'No Element' element in monster immunity logic|
|ELEMENTS_ONLY|Include the 'No Element' element in only Monster element logic|
|IMMUNITIES_ONLY|Include the 'No Element' element in only Monster immunity logic|

## characterElements
| Value | Description |
|---|---|
|STOCK|Use the stock elements loaded in Severed Chains for the available characters|
|RANDOM_CAMPAIGN|Randomize uniquely all character elements once for the entire campaign (shuffle)|
|RANDOM_BATTLE|Randomize uniquely all character elements per each battle (shuffle)|

## characterNoElement
Permits the NoElement element to be a rollable element.

## characterElementOverride
List of elements by character position (of character registry loaded by SC) to force an element.

All elements are still shuffled uniquely but overrides will be overwrite any randomizations.

Example: `characterElementOverride: [
  "skip", "light", "noelement", "skip"
]`

In the stock character registry Dart will not be given an override (rollable random element), Lavitz will be give Light, Shana NoElement, and Rose will be left to be randomized as with Dart. Haschel, Albert, Meru, Kongol, and Miranda are also left to be randomized despite no further options provided for them.

## enableAllCharacters
| Value | Description |
|---|---|
|STOCK|Leave character progression vanilla|
|PERMANENTLY|Enable on characters forever|
|STORY_CONTROLLED|Enable all characters initially but let the story dictate thereafter|

Notes
* In-submap scripts that manipulate party flags will require gamestate editor to fix
* Only works on new campaign start elsewise will need gamestate editor to correct party state once
* We enable all chars on submap load, good debug tip

## battleParty
| Value | Description |
|---|---|
|STOCK|Use the stock party in the character swap screen|
|RANDOM_CAMPAIGN|Randomize the battle party once for the entire campaign|
|RANDOM_BATTLE|Randomize the battle party differently for every battle|

Characters must be enabled (Character Swap Screen) for them to be included in the randomization.

## battlePartyOverride
| Value | Description |
|---|---|
|[]|Will override any randomizations and insert the character id(s) in its respective slot(s)|

To force Rose in Slot 0, Meru in Slot 1, and to have Slot 2 remain randomized:

`battlePartyOverride: [3, 6]`

## battlePartySize
| Value | Description |
|---|---|
|Int32|The size of the battle party to generate|

Further SC support or mods are needed to support above 3 battlePartySize. Though Irongoon should work seamlessly.

## battlePartyPool
| Value | Description |
|---|---|
|[]|List of character ids to include in the battle party generation|

Empty list will use all enabled characters (0x1). Provided character ids must also be enabled to be chosen.

To only have Rose and Meru be apart of the character chosen for the battle party randomization

`battlePartyPool: [3, 6]`

battlePartyOverride will take priority and ignore this option.

## battlePartyDuplicates
| Value | Description |
|---|---|
|TRUE|Characters may appear in the battle party more than once|
|FALSE|Character may only appear once in the battle party|

If there are not enough unique characters to fill the battlePartySize then the generated battle party will only contain the number of valid choices.

## battleStage
| Value | Description |
|---|---|
|STOCK|Battle stages are vanilla|
|RANDOM|Battle stages are randomized|
|RANDOM_FIXED_ENCOUNTER|Battle stages are randomized but fixed per encounter|
|RANDOM_FIXED_SUBMAP|Battle stages are randomized but fixed per submap|

## battleStageList
Comma separated list of battle stage ids (int) you wish to roll from.

Example: `battleStageList: [3, 5, 29, 95]`

## battleMusic
| Value | Description |
|---|---|
|STOCK|Battle music is vanilla|
|RANDOM|Battle music is randomized|

Valid music ids: `0, 1, 2, 16, 17, 18, 19`

## escapeChance
| Value | Description |
|---|---|
|STOCK||
|RANDOM_BOUNDS|Randomize a random escape chance on every encounter by provided bounds|
|RANDOM_BOUNDS_FIXED_ENCOUNTER|Randomize a fixed escape chance per encounter by provided bounds|
|RANDOM_BOUNDS_FIXED_SUBMAP|Randomize a fixed escape chance per submap by provided bounds|
|NO_ESCAPE|No escape possible|
|COWARD|Always be able to escape|

## escapeChanceUpperBound
| Value | Description |
|---|---|
|Int32|Will dictate what upper limit percent is permitted for escape chance rolls|

## escapeChanceLowerBound
| Value | Description |
|---|---|
|Int32|Will dictate what lower limit percent is permitted for escape chance rolls|

## shopAvailability
| Value | Description |
|---|---|
|STOCK|All shops will be enabled as vanilla|
|RANDOM|Random shops will be disabled|
|NO_SHOPS|All shops will be disabled|
|NO_ITEMS|Items in shops will be recalled|
|NO_EQUIPMENT|Equipment in shops will be recalled| 

## shopQuantity
| Value | Description |
|---|---|
|STOCK|All shops will have their vanilla shop quantities|
|RANDOMIZE_BOUNDS|Randomize the amount of shop quantity by bounds per shop|

## shopQuantityUpperBound
| Value | Description |
|---|---|
|Int32|Will dictate what upper limit percent is permitted for shop quantity|

## shopQuantityLowerBound
| Value | Description |
|---|---|
|Int32|Will dictate what lower limit percent is permitted for shop quantity|

## shopQuantityLogic
| Value | Description |
|---|---|
|RESPECT_SHOP_CONTENTS|Defaults to respecting the `shopContents` setting|
|FILL_ALL|Ignores `shopContents` and fills all empty shop quantities|

This setting configures how shops fill empty quantity. If a vanilla shop has only 4 quantity but the randomizer gave it 8 quantity, the question arises on how to 'fill' those remaining 4 quantities.

`RESPECT_SHOP_CONTENTS` will respect the selection in `shopContents`. If `RANDOMIZE_ITEMS` is selected alongside `RESPECT_SHOP_CONTENTS`, then equipment shops with only equipment items will not be filled out if that shop rolled higher than its vanilla shop quantity. Likewise, if it was rolled lower, no equipment will be removed.

If a shop has mixed inventory, `RESPECT_SHOP_CONTENTS` will be ignored.

## shopContents
| Value | Description |
|---|---|
|STOCK|Shop contents will be as vanilla minus any other shop settings|
|RANDOMIZE_ITEMS|Items in shops will be randomized|
|RANDOMIZE_EQUIPMENT|Equipment in shops will be randomized|
|RANDOMIZE_ALL|Items and equipment in shops will be randomized distinctly|
|RANDOMIZE_ALL_MIXED|Items and equipment in shops will be randomized together|

`RANDOMIZE_ALL` will produce 4 randomized items and 4 randomized equipment if the shop contents originally had 4 items and 4 equipment.
`RANDOMIZE_ALL_MIXED` will produce any 8 of randomized items and equipment if the shop contents originally had 4 items and 4 equipment.

## shopContentsRecalled
Comma separated list of item and equipment registryIds to remove from shops.

Example: `shopContentsRecalled: [
  "lod:sachet", "lod:enemy_healing_potion", "lod:psyche_bomb",
  "lod:psyche_bomb_x", "lod:soul_eater", "lod:ultimate_wargod",
  "lod:legend_casque", "lod:armor_of_legend", "lod:phantom_shield"
]`

This setting will always be enforced and is never overriden.

When `RESPECT_SHOP_CONTENTS` is respected, no item or equipment will replace the recalled inventory.

Otherwise, the recalled inventory slot will attempt to be filled randomly or through a valid pool.

## shopContentsItemPool
Comma separated list of items that are only permitted to be in shops and to be rolled from in the randomizer.

Example: `shopContentsItemPool: [ "lod:sachet", "lod:enemy_healing_potion", "lod:psyche_bomb" ]`

In the above example only (3) items will be found in item shops. Sachet, Enemy Healing Potion, and Pysche Bomb.

## shopContentsEquipmentPool
Comma separated list of equipment that are only permitted to be in shops and to be rolled from in the randomizer.

Example: `shopContentsItemPool: [ "lod:bastard_sword" ]`

In the above example only (1) equipment will be found in equipment shops. Bastard Sword.

## shopDuplicates
| Value | Description |
|---|---|
|NONE|No shop will have duplicate inventory|
|ANY|Shops can have duplicate inventory|

Purpose of `ANY` is support for future settings where shops have an `stock quantity` for each inventory item.

## itemCarryLimit
The amount you can carry of an item in your Inventory.

Example: `itemCarryLimit: 2`

You will only be able to carry 2 of any item. So you can carry 2 Burn Out and 2 Healing Potions. If you acquire another Healing Potion from Shops / Chests / ?Drops?, you will receive the appropriate error.

## Notes

- Per Level
  - We calculate the stats on a per level basis, so you can be super unlucky (very very low stat) or super lucky (very very high stat). Thus, if you gain 13 HP at level x, then at level x+1 if you gain 5 points, you will have a total of 18 HP.
- Percentage Points
  - 50 is -50%
  - 150 is +50%
  - Lower bound will throw error if it is not below 100
- CSV Data
  - Is considered the single source of truth
  - All logic is intended to work with any CSV data
  - Feel free to modify the CSV data files