## publicSeed
This is the base seed used to generate the randomness in the randomizer. By using a fixed seed, the randomizer will play the same on repeated playthroughs for different people.

To reroll your seed, generate a 32-bit hexadecimal number (8 digits). A default seed is provided but it is expected to change this seed (and for each playthrough).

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
|RANDOMIZE_STOCK_BOUNDS|The stock HP stat of a character is calculated by a percent modifier from percentage point bounds|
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

## speedStatMonstersLowerBoundedStatPerLevel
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
|MAINTAIN_STOCK|Monster elements remain stock, they are not randomized.|
|RANDOMIZE|Monster elements are randomized once.|
|RANDOMIZE_RANDOM|Monster elements are randomized on every encounter.|
|RANDOMIZE_AND_TYPINGS|Monster elements and monster immunities are randomized once.|
|RANDOMIZE_RANDOM_AND_TYPINGS|Monster elements and monster immunities are randomized on every encounter.|

## noElementMonsters
| Value | Description |
|---|---|
|EXCLUDE|Do not include the 'No Element' element in monster immunity logic.|
|INCLUDE|Include the 'No Element' element in monster immunity logic.|
|ELEMENTS_ONLY|Include the 'No Element' element in only Monster element logic.|
|IMMUNITIES_ONLY|Include the 'No Element' element in only Monster immunity logic.|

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