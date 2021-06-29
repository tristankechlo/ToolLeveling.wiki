
| Option| Datatype | Default | Detail|
| --- | --- | --- | --- |
| `upgradeCostMultiplier` | float | 1.0 | [click me](https://github.com/tristankechlo/Tool-Leveling/wiki/Config#upgradecostmultiplier) |
| `minUpgradeCost` | integer | 1000 | [click me](https://github.com/tristankechlo/Tool-Leveling/wiki/Config#minUpgradeCost) |
| `allowIncompatibleEnchantments` | boolean | true | [click me](https://github.com/tristankechlo/Tool-Leveling/wiki/Config#allowIncompatibleEnchantments) |
| `allowWrongEnchantments` | boolean | true | [click me](https://github.com/tristankechlo/Tool-Leveling/wiki/Config#allowWrongEnchantments) |
| `defaultItemWorth` | integer | 10 | [click me](https://github.com/tristankechlo/Tool-Leveling/wiki/Config#defaultItemWorth) |
| `allowLevelingOfUselessEnchantments` | boolean | true | [click me](https://github.com/tristankechlo/Tool-Leveling/wiki/Config#allowLevelingOfUselessEnchantments) |
| `allowLevelingOfBreakingEnchanments` | boolean | true | [click me](https://github.com/tristankechlo/Tool-Leveling/wiki/Config#allowLevelingOfBreakingEnchanments) |
| `globalEnchantmentCap` | integer | 0 | [click me](https://github.com/tristankechlo/Tool-Leveling/wiki/Config#globalEnchantmentCap) |
| `enchantmentWhitelist` | array | empty array | [click me](https://github.com/tristankechlo/Tool-Leveling/wiki/Config#enchantmentWhitelist) |
| `enchantmentBlacklist` | array | see below | [click me](https://github.com/tristankechlo/Tool-Leveling/wiki/Config#enchantmentBlacklist) |
| `enchantmentCaps` | object | see below | [click me](https://github.com/tristankechlo/Tool-Leveling/wiki/Config#enchantmentCaps) |

## Default Config
to check if your config-file has the correct syntax, test your configuration on this website: [https://jsonlint.com/](https://jsonlint.com/)
```jsoniq
{
	"upgradeCostMultiplier" : 1.0,
	"minUpgradeCost" : 1000,
	"allowIncompatibleEnchantments" : true,
	"allowWrongEnchantments" : false,
	"defaultItemWorth" : 10,
	"allowLevelingOfUselessEnchantments" : false,
	"allowLevelingOfBreakingEnchanments" : false,
	"globalEnchantmentCap" : 0,
	"enchantmentWhitelist" : [],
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
 * adjust the payment cost with this multiplier


### minUpgradeCost
 * minimum payment cost for all enchantments


### allowIncompatibleEnchantments
 * wether or not it is allowed to combine enchantments which are usually not compatible


### allowWrongEnchantments
 * wether or not it is allowed to put enchantments on tools which are normaly not compatible
 * (for example _sharpness_ on armor)

### defaultItemWorth
 * the default item worth for all items which are not included in the *item_values.json*


### allowLevelingOfUselessEnchantments
 * wether or not it is allowed to level enchantments whose default maximum level is 1 (for example _silk_touch_)
 * leveling those enchantments will normaly not have any effect


### allowLevelingOfBreakingEnchanments
 * wether or not it is allowed to level enchantments below the point where the enchantment will be useless
 * for example _quick_charge_ will make the cross-bow unusable after level 5


### globalEnchantmentCap
 * if you want all enchantments to have a new maximum level, set this option to a value higher than 0
 * this option if not active when it is set to 0


### enchantmentWhitelist
 * if this list is not empty, every enchanment not listed in here, will be blacklisted
 * to deactivate the whitelist, leave it empty


### enchantmentBlacklist
 * a list of enchantments which are not allowed to be leveled in the tool leveling table
 * only effective when the *enchantmentWhitelist* is empty


### enchantmentCaps
 * if you want specific enchantments to have a new maximum level, insert them in this list
 * only effective when *globalEnchantmentCap* is 0