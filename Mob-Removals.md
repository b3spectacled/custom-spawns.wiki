Options specifying the rules for removing a mob from a biome or set of biomes via tags.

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

Specify the namespaced mob identifier.  See [here](https://minecraft.fandom.com/wiki/Java_Edition_data_values#Entities) for a list of vanilla entity ids.

**Format:** `namespace:id`

**Examples:** `minecraft:pig`, `minecraft:zombie`

## Config Examples

_If removing from a specific biome:_
```
{
     "biomeId": "minecraft:plains",
     "biomeTag": "",
     "mobId": "minecraft:pig"
}
```

_If removing from a set of biomes specified by tag:_
```
{
     "biomeId": "",
     "biomeTag": "minecraft:is_overworld",
     "mobId": "minecraft:pig"
}
```