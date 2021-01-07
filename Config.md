## Config options explained

| Option| Description | Datatype | Default |
| --- | --- | --- | --- |
| `upgradeCostMultiplier` | description | float | 1.0 |
| `minUpgradeCost` | description | integer | 10 |
| `allowIncompatibleEnchantments` | description | boolean | true |
| `allowWrongEnchantments` | description | boolean | false |
| `enchantmentBlacklist` | description | array | see below |
| `enchantmentCaps` | description | object | see below |
| `itemValues` | description | object | see below |

## Default Config
```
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