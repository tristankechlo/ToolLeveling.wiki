## Command Overview
* `/superenchant` [details](https://github.com/tristankechlo/ToolLeveling/wiki/Commands#superenchant)
* `/toolleveling` [details](https://github.com/tristankechlo/ToolLeveling/wiki/Commands#toolleveling)
* `/openitemvalues` [details](https://github.com/tristankechlo/ToolLeveling/wiki/Commands#openitemvalues)
<br />  

## /superenchant
Syntax: `/superenchant <target> <enchantment> [level]`  
  
this command works similar like the vanilla `/enchant` command [info](https://minecraft.fandom.com/wiki/Commands/enchant),  
with the difference is, there is **no limit for the enchantment level**  
this way you can even decrease the level of the enchantment with this command  
  
Argument explanation  
`<target>`: needed (a player name, a target selector or a UUID‌)  
`<enchantment>`: needed (the enchantment to be applied to the target)  
`[level]`: optional (level of the enchantment, 1 when not provided)

## /toolleveling
Syntax: `/toolleveling config <show|reload|reset> [identifier]`  
  
Specific syntax  
`/toolleveling config show [identifier]`: shows the path where the mentioned config is located  
`/toolleveling config reset [identifier]`: resets the mentioned config  
`/toolleveling config reload`: reload all configs from the file system and sync them to the clients  
  
the `[identifier]` for each config file can be found [here](https://github.com/tristankechlo/ToolLeveling/wiki/Configs#which-configs-are-there)

## /openitemvalues
Syntax: `/openitemvalues`  
introduced in mod-version `1.2.7`  
will show a list of all items and their value, that are specified in the config [itemvalues.json](https://github.com/tristankechlo/ToolLeveling/wiki/Default-Item-Values)