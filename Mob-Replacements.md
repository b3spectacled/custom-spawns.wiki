Options specifying the rules for replacing a mob with another mob in a biome or set of biomes via tags.

## Options

### `biomeId`

Specify the fully-qualifed biome identifier. See [here](https://minecraft.fandom.com/wiki/Biome/ID) for a list of vanilla biome ids.

Should be empty if using `biomeTag` instead.

**Examples:** `minecraft:forest`, `byg:rose_fields`

### `biomeTag`

Specify the fully-qualifed biome tag identifier. See [here](https://minecraft.fandom.com/wiki/Tag#Biomes) for a list of vanilla biome tags.

Should be empty if using `biomeId` instead.

**Examples:** `minecraft:is_overworld`, `c:aquatic`

### `originalMobId`

Specify the fully-qualified identifier of the original mob.  See [here](https://minecraft.fandom.com/wiki/Java_Edition_data_values#Entities) for a list of vanilla entity ids.

**Examples:** `minecraft:pig`, `minecraft:zombie`

### `replacementMobId`

Specify the fully-qualified identifier of the replacement mob.  See [here](https://minecraft.fandom.com/wiki/Java_Edition_data_values#Entities) for a list of vanilla entity ids.

**Examples:** `minecraft:pig`, `minecraft:zombie`

### `replacementSpawnGroup`

Specify the spawn category for the replacement mob to be placed in. See [Mob Categories](https://github.com/b3spectacled/custom-spawns/wiki/Mob-Categories) for more info.

### `replacementWeight`

Specify the spawn likelihood of the replacement mob. Larger weights mean increased likelihood of spawning this mob instead of another one in the same category.

### `replacementMinCount`

Specify the minimum replacement mob group size.

### `replacementMaxCount`

Specify the maximum replacement mob group size.

## Config Examples

_If replacing a mob in a specific biome:_
```
{
     "biomeId": "minecraft:plains",
     "biomeTag": "",
     "originalMobId": "minecraft:pig",
     "replacementMobId": "minecraft:frog",
     "replacementSpawnGroup": "CREATURE",
     "replacementWeight": 10,
     "replacementMinCount": 4,
     "replacementMaxCount": 4
}
```

_If replacing a mob in a set of biomes specified by tag:_
```
{
     "biomeId": "",
     "biomeTag": "minecraft:is_overworld",
     "originalMobId": "minecraft:pig",
     "replacementMobId": "minecraft:frog",
     "replacementSpawnGroup": "CREATURE",
     "replacementWeight": 10,
     "replacementMinCount": 4,
     "replacementMaxCount": 4
}
```