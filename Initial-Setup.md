## Getting the plugin up and running
Ok, so you've downloaded the plugin jar from [spigot](https://www.spigotmc.org/resources/uhccore-automated-uhc-for-minecraft-1-8-8-1-15.47572/) or the [releases page](https://github.com/Mezy/UhcCore/releases), and now you want to install the plugin. It's pretty simple, and the instructions are the same for every version of Minecraft (1.8.8 - 1.15.x): 

1. Place the UhcCore jar file in your ``plugins/`` folder and start your server.
2. A folder named UhcCore should automatically generate at the path `plugins/UhcCore`. In this folder you will find the following files:
* `config.yml`: General server configuration, please read the entire file to get an understanding of what the plugin is capable of.
* `crafts.yml`: Allows creation of custom crafts. (Can be disabled)
* `kits.yml`: Allows creation of kits. (Can be disabled)
* `scenarios.yml`: Configures extra options for certain scenarios.
* `lang.yml`: Configures in-game messages and alerts.
* `scoreboard.yml`: Configures what the scoreboard shows.
* `storage.yml`: Stores plugin data, **don't make changes in this file!**

4. When making changes to any of these documents, it's important to use the correct YAML syntax. You can check this with the [YAML checker here](https://yamlchecker.com/). Common config-breaking mistakes include aligning with the `TAB` key (use only spaces) or typing in invalid scenario names.

## Ways to improve server performance
UHC is a resource intensive gamemode as whole worlds need to be loaded. Ways to improve preformance are:
* If you don't need the nether in your UHC turn it off, this is one world less that needs to be kept in memory.
* Make your world smaller.
* Lower your server loading distance.
* Turn off your default nether / end worlds. The plugin loads their own nether / end worlds so the default once are not needed. You can turn off the default nether in your `server.properties` and the end in your `bukkit.yml`.
* While the plugin works fine on Bukkit / Spigot servers, switching to Paper might improve preformance.