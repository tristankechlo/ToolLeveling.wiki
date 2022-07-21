**THIS PAGE ONLY APPLIES TO MODVERSIONS >= 1.4.0**  
  
all available commands:  
- `/toolleveling` [details](#toolleveling)  
- `/superenchant` [details](#superenchant)

## /toolleveling
This command is used to manage all mod specific requests, e.g. to reload a config.  
See all available subcommands below.  

#### `/toolleveling config info <config>`
Displays the links to this wiki on how to use the configurations.  
**Arguments**:  
&#45; `<config>`: required, either *GENERAL*, *ITEM_VALUES* or *COMMANDS*

#### `/toolleveling config show <config>`
Displays an clickable link, thats opens the requested config file.  
Works only when executed in singleplayer, when on multiplayer clicking the link will not work.  
**Arguments**:  
&#45; `<config>`: required, either *GENERAL*, *ITEM_VALUES* or *COMMANDS*

#### `/toolleveling config reset <config>`
Will reset the provided config to it's default values.  
The config will be automatically synced to the clients when run on a server.  
**Arguments**:  
&#45; `<config>`: required, either *GENERAL*, *ITEM_VALUES* or *COMMANDS*

#### `/toolleveling config reload`
Will reload all configs from the filesystem.  
When run on a server, the configs will be synced to the clients automatically.

#### `/toolleveling openitemvalues`
This will show a list of all items and their value, that are specified in the config [item_values.json](https://gist.github.com/tristankechlo/31903eaca2c3f05cde7223cb2c19b416#item_values)

## /superenchant

#### `/superenchant <target> <enchantment> [level]`
This command works similar like the vanilla `/enchant` command ([info](https://minecraft.fandom.com/wiki/Commands/enchant)),  
with the difference, there is **no limit for the enchantment level**.  
This way you can even decrease the level of the enchantment with this command.  
  
Arguments:   
&#45; `<target>`: required (a player name, a target selector or a UUID‌)  
&#45; `<enchantment>`: required (the enchantment to be applied to the target)  
&#45; `[level]`: optional (level of the enchantment, 1 when not provided)  