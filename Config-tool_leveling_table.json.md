**THIS PAGE ONLY APPLIES TO MODVERSIONS >= 1.4.0**  
  
//TODO short description

# Details to the config options

## General Options

### minimum_upgrade_cost
minimum payment cost for all enchantments  
&#45; type: Long  
&#45; default: 1000  
&#45; minimum-value: 1  
&#45; maximum-value: 9.223.372.036.854.775.807  

### allow_leveling_of_useless_enchantments
Wether or not it is allowed to level enchantments whose default maximum level is 1.  
For example: `minecraft:silk_touch`  
Leveling those enchantments will normaly not have any effect.  
&#45; type: boolean  
&#45; default: true  
&#45; values; *true* or *false*  

### allow_leveling_of_breaking_enchantments
Wether or not it is allowed to level enchantments beyond the point level where the enchantment will break.  
For example: `minecraft:quick_charge` will make the cross-bow unusable after level 5  
&#45; type: boolean  
&#45; default: true  
&#45; values: either *true* or *false*  

### free_upgrades_for_creative_players
Whether or not players in creative mode can use the tool_leveling_table without paying for the upgrade.  
&#45; type: boolean  
&#45; default: true  
&#45; values: either *true* or *false*  

## Enchantment Options

### enchantment_whitelist
If there are enchantments listed in here, all enchantments that are not in the list will be allowed to be upgraded.  
To deactivate the whitelist leave this list empty.  
&#45; type: list of enchantments  
&#45; default: empty list  

### enchantment_blacklist
All enchantments listed in the blacklist are not allowed to be upgraded in the tool_leveling_table.  
The blacklist is only active when the [enchantment_whitelist](https://gist.github.com/tristankechlo/3818a20804ba69809422de42bf51ee81#enchantment_whitelist) is empty.  
&#45; type: list of enchantments  
&#45; default: see in the [default config](https://gist.github.com/tristankechlo/3818a20804ba69809422de42bf51ee81#Default-configuration) below

### global_enchantment_cap
If this option is higher than 0, all enchantments can not be upgraded higher than this value.  
&#45; type: Short  
&#45; default: 0
&#45; minimum-value: 0  
&#45; maximum-value: 32.767

### enchantment_caps
The enchantments listed in here can't be leveled higher, when they reached the value set in here.  
&#45; type: Key-Value-Pair of Enchantment-Short  
&#45; key: registry name of the enchantment as a string (the name that is displayed when advanced tooltips are activated `F3 + H`)  
&#45; minimum-value: 1  
&#45; maximum-value: 32.767  
&#45; default: see in the [default config](https://gist.github.com/tristankechlo/3818a20804ba69809422de42bf51ee81#Default-configuration) below

### global_upgrade_cost_multiplier
Adjust the payment cost, for all enchantments, with this modifier.  
Will be applied after the payment cost is calculated.  
&#45; type: Double  
&#45; default: 1.0  
&#45; minimum-value: 0.0  
&#45; maximum-value: 100.0  

### enchantment_upgrade_cost_modifier
Adjust the payment cost, for specific enchantments, with this modifier.  
Will be applied after the payment cost is calculated.  
&#45; default: Key-Value-Pairs of Enchantmant-Double  
&#45; key: registry name of the enchantment as a string (the name that is displayed when advanced tooltips are activated `F3 + H`)  
&#45; minimum-value: 0.0  
&#45; maximum-value: ~1.7 * 10^308  
&#45; default: see in the [default config](https://gist.github.com/tristankechlo/3818a20804ba69809422de42bf51ee81#Default-configuration) below

### global_minimum_enchantment_level
Can be used to set a minimum level, for all enchantments, that is required before an enchantment can be upgraded in the tool_leveling_table.  
To deactivate this option, set it to 0.  
&#45; type: Short  
&#45; default: 0  
&#45; minimum-value: 0  
&#45; maximum-value: 32.767  

### minimum_enchantment_levels
Can be used to set minimum levels, for specific enchantments, that are required before an enchantment can be upgraded in the tool_leveling_table.  
&#45; type: Key-Value-Pairs of Enchantment-Short  
&#45; key: registry name of the enchantment as a string (the name that is displayed when advanced tooltips are activated `F3 + H`)  
&#45; minimum-value: 0  
&#45; maximum-value: 32.767  
&#45; default: empty json oject


# Default configuration
When the config is generated for the first time, it will look like this:
```json
{
    "general_options": {
        "minimum_upgrade_cost": 1000,
        "allow_leveling_of_useless_enchantments": true,
        "allow_leveling_of_breaking_enchantments": true,
        "free_upgrades_for_creative_players": true
    },
    "enchantment_options": {
        "enchantment_whitelist": [],
        "enchantment_blacklist": [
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
        "global_enchantment_cap": 0,
        "enchantment_caps": {
            "minecraft:fire_protection": 100
        },
        "global_upgrade_cost_multiplier": 1.0,
        "enchantment_upgrade_cost_modifier": {
            "minecraft:looting": 1.5
        },
        "global_minimum_enchantment_level": 0,
        "minimum_enchantment_levels": {}
    }
}
```