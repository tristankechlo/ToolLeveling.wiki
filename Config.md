## Config options explained
| Option| Datatype | Default | Description |
| --- | --- | --- | --- |
| `upgradeCostMultiplier` | float | 1.0 | description |
| `minUpgradeCost` | integer | 1000 | description |
| `allowIncompatibleEnchantments` | boolean | true | description |
| `allowWrongEnchantments` | boolean | true | description |
| `defaultItemWorth` | integer | 10 | description |
| `allowLevelingOfUselessEnchantments` | boolean | true | description |
| `allowLevelingOfBreakingEnchanments` | boolean | true | description |
| `enchantmentBlacklist` | array | see below | description |
| `enchantmentCaps` | object | see below | description |

## Default Config
```jsoniq
{
	"upgradeCostMultiplier" : 1.0,
	"minUpgradeCost" : 1000,
	"allowIncompatibleEnchantments" : true,
	"allowWrongEnchantments" : true,
	"defaultItemWorth" : 10,
	"allowLevelingOfUselessEnchantments" : true,
	"allowLevelingOfBreakingEnchanments" : true,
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

## Details
### upgradeCostMultiplier
> adjust the payment cost with this multiplier
### minUpgradeCost
> minimum payment cost for all enchantments
### allowIncompatibleEnchantments
> wether or not it is allowed to combine enchantments which are usually not compatible
### allowWrongEnchantments
> wether or not it is allowed to put enchantments on tools which are normaly not compatible

> for example sharpness on armor
### defaultItemWorth
> the default item worth for all items which are not included in the *item_values.json*
### allowLevelingOfUselessEnchantments
> wether or not it is allowed to level enchantments whose default maximum level is 1(for example _silk_touch_)

> leveling those enchantments will normaly not have any effect
### allowLevelingOfBreakingEnchanments
> wether or not it is allowed to level enchantments below the point where the enchantment will be useless

> for example _quick_charge_ will make the cross-bow unusable after level 5
### enchantmentBlacklist
> a list of enchantments which are not allowed to be leveled in the tool leveling table
### enchantmentCaps
> if you want for other enchantments to have a new maximum level, insert them in this list