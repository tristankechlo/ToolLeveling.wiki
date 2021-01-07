## Config options explained

| Option| Datatype | Default | Description |
| --- | --- | --- | --- |
| `upgradeCostMultiplier` | float | 1.0 | description |
| `minUpgradeCost` | integer | 10 | description |
| `allowIncompatibleEnchantments` | boolean | true | description |
| `allowWrongEnchantments` | boolean | false | description |
| `enchantmentBlacklist` | array | see below | description |
| `enchantmentCaps` | object | see below | description |
| `itemValues` | object | see below | description |

## Default Config
```jsoniq
{
	"upgradeCostMultiplier" : 1.0,
	"minUpgradeCost" : 10,
	"allowIncompatibleEnchantments" : true,
	"allowWrongEnchantments" : false,
	"enchantmentBlacklist" : [
		"minecraft:mending",
		"minecraft:aqua_affinity",
		"minecraft:channeling",
		"minecraft:binding_curse",
		"minecraft:vanishing_curse",
		"minecraft:flame",
		"minecraft:infinity",
		"minecraft:multishot",
		"minecraft:silk_touch"
	],
	"enchantmentCaps" : {
		"minecraft:fire_protection" : 1000
	},
	"itemValues" : {
		"minecraft:nether_star" : 1000,
		"minecraft:netherite_ingot" : 50
	}
}
```