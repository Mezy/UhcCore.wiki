### Initial Setup

Ok, so you've downloaded the plugin jar from [spigot](https://www.spigotmc.org/resources/uhccore-automated-uhc-for-minecraft-1-8-8-1-15.47572/), and now you want to install the plugin. It's pretty simple, and the instructions are the same for every version of Minecraft ( versions 1.8.8-1.15): 

1. Navigate to the `/plugins` folder within your spigot server directory. Then, place the UhcCore jar in that folder. 
2. Start your server with `start.bat`, and a folder named UhcCore should automatically generate at the path `/plugins/UhcCore`. The contents should include all of these files: 

![](https://i.ibb.co/VHvmv4N/a.png)

3. Each of these `.YML` files allow you to change aspects of gameplay on the server. 
* `config.yml`: General server configuration, including world border size, active scenarios, ore generation
* `crafts.yml`: Allows creation of custom crafts. Custom crafts can have a custom name, a crafting limit, enchantments, and lore.
* `flowerpower.yml`: Configures flower drops for the FlowerPower scenario.
* `kits.yml`: Configures custom kits.
* `lang.yml`: Configures in-game messages and alerts (not recommended to change this document!)
* `scenarios.yml`: Configures extra options for certain scenarios (Cutclean, Timebomb, PestPvE, Noclean, SkyHigh, FastSmelting, WeakestLink, and LoveAtFirstSight).
* `scoreboard.yml`: Configures what the scoreboard shows on your server during gameplay.
* `storage.yml`: Stores which worlds are used for gameplay (not recommended to change this document!)

4. When making changes to any of these documents, make sure that each line is in correct YAML syntax. You can check this with the [YAML checker here](https://yamlchecker.com/). Common config-breaking mistakes include aligning with the `TAB` key (use only spaces) or typing in invalid scenario names.