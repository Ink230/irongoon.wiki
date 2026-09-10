## Irongoon Randomizer config template

This is a complete custom profile for Irongoon [`main.future`](https://github.com/Ink230/irongoon/tree/main.future), currently packaged as v0.5.1. Its explicit values differ from the shipped **Blueprint** defaults.

Save it as `mods/irongoon/configs/<name>-ig.yaml`, then choose **Rescan Profiles**, **Load YAML Profile**, and **Use settings** in Irongoon's configuration screen. New campaigns apply staged settings when they start; existing campaigns require saving and reloading. `config.yaml` remains the Legacy fallback when no profiles are found. The rolling [Latest Irongoon Future](https://github.com/Ink230/irongoon/releases/tag/irongoon-future) prerelease includes matching Severed Chains `main.spike-testing` builds.

```yaml
# Seed
publicSeed: 2F055604

# Additions
additionUnlocks: STOCK
additionUnlockLevelLowerBound: 2
additionUnlockLevelUpperBound: 60
additionBaseStats: STOCK
additionRandomizeDamage: TRUE
additionDamageLowerPercentBound: 50
additionDamageUpperPercentBound: 150
additionRandomizeSp: TRUE
additionSpLowerPercentBound: 50
additionSpUpperPercentBound: 150
additionLevelScaling: STOCK
additionRandomizeDamageScaling: TRUE
additionDamageScalingLowerPercentBound: 50
additionDamageScalingUpperPercentBound: 150
additionRandomizeSpScaling: TRUE
additionSpScalingLowerPercentBound: 50
additionSpScalingUpperPercentBound: 150
additionHitTiming: STOCK
additionHitTimingLowerPercentBound: 50
additionHitTimingUpperPercentBound: 150
additionElements: STOCK
additionNoElement: FALSE
additionStatuses: STOCK
additionStatusChanceLowerBound: 0
additionStatusChanceUpperBound: 100
additionStatusAllowPetrify: TRUE
additionStatusAllowBewitch: TRUE
additionStatusAllowConfuse: TRUE
additionStatusAllowFear: TRUE
additionStatusAllowStun: TRUE
additionStatusAllowWeaponBlock: TRUE
additionStatusAllowDispirit: TRUE
additionStatusAllowPoison: TRUE
# Characters
bodyTotalStatsPerLevel: RANDOMIZE_BOUNDS_PER_LEVEL
bodyTotalStatsBounds: STOCK
bodyTotalStatsDistributionPerLevel: RANDOM
hpStatPerLevel: RANDOMIZE_BOUNDS_PER_LEVEL
hpStatUpperPercentBound: 150
hpStatLowerPercentBound: 75
speedStatPerLevel: RANDOMIZE_BOUNDS
speedStatUpperPercentBound: 150
speedStatLowerPercentBound: 30
characterElements: RANDOM_CAMPAIGN
characterNoElement: FALSE
characterElementOverride: [] # positional (ex dart first): ["skip", "fire", "water", "wind", "earth", "dark", "light", "thunder", "noelement", "divine"]
# Party
enableAllCharacters: PERMANENTLY # only works on new campaign start
battleParty: RANDOM_BATTLE
battlePartyOverride: [] # slot0: rose, slot1: meru, slot2: randomized would be ex: [3, 6]
battlePartySize: 3
battlePartyPool: [] # list of char ids to randomize from ex: [4,0,2,5], empty is all available
battlePartyDuplicates: TRUE
# Dragoons
enableAllDragoons: PERMANENTLY # only works on new campaign start
dragoonTotalStatsPerLevel: RANDOMIZE_BOUNDS_PER_LEVEL
dragoonStatsBounds: STOCK
dragoonTotalStatsDistributionPerLevel: RANDOM
dragoonElements: RANDOM_CAMPAIGN
dragoonNoElement: FALSE
dragoonElementOverride: [] # positional by character id; built-in aliases or full registry ids such as mod_id:element_id
dragoonSpellUnlocks: STOCK
dragoonSpellRandomizationPool: GLOBAL
dragoonSpellStats: STOCK
dragoonSpellRandomizePower: TRUE
dragoonSpellPowerLowerPercentBound: 50
dragoonSpellPowerUpperPercentBound: 150
dragoonSpellMpCosts: RANDOM_CAMPAIGN_CHARACTER
dragoonSpellMpCostLowerBound: 1
dragoonSpellMpCostUpperBound: 80
dragoonSpellRandomizeAccuracy: FALSE
dragoonSpellAccuracyLowerBound: 75
dragoonSpellAccuracyUpperBound: 100
dragoonSpellRandomizeStatusChance: TRUE
dragoonSpellStatusChanceLowerBound: 25
dragoonSpellStatusChanceUpperBound: 100
dragoonSpellElements: STOCK
dragoonSpellNoElement: FALSE
dragoonSpellEffects: STOCK
dragoonSpellAllowDamage: TRUE
dragoonSpellAllowHealHp: TRUE
dragoonSpellAllowRestoreMp: TRUE
dragoonSpellAllowRestoreSp: TRUE
dragoonSpellAllowRevive: TRUE
dragoonSpellAllowCleanse: TRUE
dragoonSpellAllowDrainHp: TRUE
dragoonSpellAllowDrainMp: TRUE
dragoonSpellAllowDrainSp: TRUE
dragoonSpellAllowStatus: TRUE
dragoonSpellAllowBuff: TRUE
dragoonSpellAllowDebuff: TRUE
dragoonSpellAllowRegenHp: TRUE
dragoonSpellAllowRegenMp: TRUE
dragoonSpellAllowRegenSp: TRUE
# Monsters
monsterTotalStatsPerLevel: RANDOMIZE_BOUNDS
totalStatsMonstersUpperPercentBound: 150
totalStatsMonstersLowerPercentBound: 50
monsterDefenseFloor: 50
monsterMagicDefenseFloor: 50
hpStatMonsters: RANDOMIZE_BOUNDS
hpStatMonstersUpperPercentBound: 150
hpStatMonstersLowerPercentBound: 50
speedStatMonsters: RANDOMIZE_BOUNDS
speedStatMonstersUpperBound: 70
speedStatMonstersLowerBound: 30
statsVarianceMonsters: RANDOM_PERCENT_BOUNDS
monsterElements: RANDOMIZE
noElementMonsters: EXCLUDE
# Shops
shopAvailability: STOCK
shopQuantity: RANDOMIZE_BOUNDS
shopQuantityUpperBound: 8
shopQuantityLowerBound: 1
shopQuantityLogic: RESPECT_SHOP_CONTENTS
shopContents: RANDOMIZE_ALL
shopContentsItemPool: []
shopContentsEquipmentPool: []
shopContentsRecalled: [
  "lod:sachet", "lod:enemy_healing_potion", "lod:psyche_bomb",
  "lod:psyche_bomb_x", "lod:soul_eater", "lod:ultimate_wargod",
  "lod:legend_casque", "lod:armor_of_legend", "lod:phantom_shield"
]
shopDuplicates: NONE
# Chests
# Drops
# Items
itemCarryLimit: 2
# Enemies
# Sound
# Data sources
csvDataOverrides: FALSE
# Options
# Custom
# Scaling
# Additions
# Randomizer
useRandomSeedOnNewCampaign: TRUE
# Encounters
battleStage: RANDOM
battleStageList: []
battleMusic: RANDOM
# Parsed for compatibility but currently not applied by Irongoon on current SC
escapeChance: STOCK
escapeChanceUpperBound: 99
escapeChanceLowerBound: 1
```
