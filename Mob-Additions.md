Options specifying the rules for adding a new mob to a biome or set of biomes via tags.

## Options

### `biomeId`

Specify the namespaced biome identifier. See [here](https://minecraft.fandom.com/wiki/Biome/ID) for a list of vanilla biome ids.

Should be empty if using `biomeTag` instead.

**Format:** `namespace:id`

**Examples:** `minecraft:forest`, `byg:rose_fields`

### `biomeTag`

Specify the namespaced biome tag identifier. See [here](https://minecraft.fandom.com/wiki/Tag#Biomes) for a list of vanilla biome tags.

Should be empty if using `biomeId` instead.

**Format:** `namespace:id`

**Examples:** `minecraft:is_overworld`, `c:aquatic`

### `mobId`

Specify the namespaced mob identifier. See [here](https://minecraft.fandom.com/wiki/Java_Edition_data_values#Entities) for a list of vanilla entity ids.

**Format:** `namespace:id`

**Examples:** `minecraft:pig`, `minecraft:zombie`

### `spawnGroup`

Specify the spawn category for the mob to be placed in. See [Mob Categories](https://github.com/b3spectacled/custom-spawns/wiki/Mob-Categories) for more info.

### `weight`

Specify the spawn likelihood. Larger weights mean increased likelihood of spawning this mob instead of another one in the same category.

### `minCount`

Specify the minimum mob group size.

### `maxCount`

Specify the maximum mob group size.

## Config Examples

_If adding to a specific biome:_
```
{
     "biomeId": "minecraft:plains",
     "biomeTag": "",
     "mobId": "minecraft:pig",
     "spawnGroup": "CREATURE",
     "weight": 10,
     "minCount": 4,
     "maxCount": 4
}
```

_If adding to a set of biomes specified by tag:_
```
{
     "biomeId": "",
     "biomeTag": "minecraft:is_overworld",
     "mobId": "minecraft:pig",
     "spawnGroup": "CREATURE",
     "weight": 10,
     "minCount": 4,
     "maxCount": 4
}
```