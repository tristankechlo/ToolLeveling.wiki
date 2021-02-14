## Config options explained

| Option| Datatype | Default | Description |
| --- | --- | --- | --- |
| `upgradeCostMultiplier` | float | 1.0 | description |
| `minUpgradeCost` | integer | 1000 | description |
| `allowIncompatibleEnchantments` | boolean | true | description |
| `allowWrongEnchantments` | boolean | false | description |
| `defaultItemWorth` | integer | 10 | description |
| `allowLevelingOfUselessEnchantments` | boolean | false | description |
| `allowLevelingOfBreakingEnchanments` | boolean | false | description |
| `enchantmentBlacklist` | array | see below | description |
| `enchantmentCaps` | object | see below | description |

## Default Config
```jsoniq
{
	"upgradeCostMultiplier" : 1.0,
	"minUpgradeCost" : 1000,
	"allowIncompatibleEnchantments" : true,
	"allowWrongEnchantments" : false,
	"defaultItemWorth" : 10,
	"allowLevelingOfUselessEnchantments" : false,
	"allowLevelingOfBreakingEnchanments" : false,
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
		"minecraft:fire_protection" : 100
	}
}
```