## **THIS PAGE ONLY APPLIES TO MODVERSIONS >= 2.0.0**  
  
all available commands:  
- `/toolleveling` [details](#toolleveling)  
- `/superenchant` [details](#superenchant)

## /toolleveling
This command is used to manage all mod specific requests, e.g. to reload a config.  
See all available subcommands below.  

#### `/toolleveling config info`
Displays the links to this wiki on how to use the configurations.  

#### `/toolleveling config show`
Displays an clickable link, thats opens the requested config file.  
Works only when executed in singleplayer, when on multiplayer clicking the link will not work.  

#### `/toolleveling config reset`
Will reset the all configs to it's default values.  
The config will be automatically synced to the clients when run on a server.  

#### `/toolleveling config reload`
Will reload all configs from the filesystem.  
When run on a server, the configs will be synced to the clients automatically.

## /superenchant

#### `/superenchant <target> <enchantment> [level]`
This command works similar like the vanilla `/enchant` command ([info](https://minecraft.fandom.com/wiki/Commands/enchant)),  
with the difference, there is **no limit for the enchantment level**.  
This way you can even decrease the level of the enchantment with this command.  
  
Arguments:   
&#45; `<target>`: required (a player name, a target selector or a UUID‌)  
&#45; `<enchantment>`: required (the enchantment to be applied to the target)  
&#45; `[level]`: optional (level of the enchantment, 1 when not provided)  