**THIS PAGE ONLY APPLIES TO MODVERSIONS >= 1.4.0**  
  
This config-file contains all options to control the commands added by this mod.

# Options for the command /superenchant
This category explains the options that used by the command `/superenchant`

### allow_wrong_enchantments
This options controls wether or not it is allowed to combine enchantments which are usually not compatible.  
Example: the normally it is not possible to combine `minecraft:mending` and `minecraft:infinity` on a single bow  
&#45; type: boolean  
&#45; default: true  
&#45; values: *true* or *false*  

### allow_incompatible_enchantments
This option controls wether or not it is allowed to put enchantments on tools which are normaly not compatible.  
Example: this allows to put `minecraft:infinity` on all items  
The enchantments might still be useless on most items  
&#45; type: boolean  
&#45; default: true  
&#45; values: *true* or *false*  

# Default configuration
When the config is generated for the first time, it will look like this:
```json
{
    "superenchant": {
        "allow_wrong_enchantments": false,
        "allow_incompatible_enchantments": false
    }
}
```