# Summary
The _RaidersDropLootConfig.cfg_ file contains entries for each raider type, which define drop chances for a list of implemented items, each expressed in percent.
So if you want to have a certain raider type always drop a given item, set the value for that item to 100.
If you want them to never drop that item, set it to 0.

# Example Entry
A typical entry looks like this:

```TOML
[RaidersDropLoot.Brawler]
RaiderType = "Brawler"
[RaidersDropLoot.Brawler.Drops]
crudeWeapon = 50
weapon = 5
heavyWeapon = 0
shield = 5
leatherCoat = 30
hauberk = 0
plateMail = 0
bow = 0
crossbow = 0
arrows = 0
bread = 5
smokedMeat = 5
gold = 0
```
You can see that the entry gives the name of the raider,
followed by a list of all possible drops currently implemented in the mod.

ℹ️ Each value is interpreted as the drop chance of the given item in % ℹ️ 


***

# A look behind the curtain (useful for other modders)
The entries in the .cfg file are parsed by Melon Loader using the [Tomlet](https://github.com/SamboyCoding/Tomlet) TOML library and the processed within the [ConfigManager.cs](https://github.com/dm-develop/RaidersDropLoot/blob/main/ConfigManager.cs) class of the mod.
To do this, we need to create a MelonPreferences_Category and within that create a MelonPreferences_Entry<SerialisiableLootTable> for each raider type.

When the game is loaded, Melon Loader reads the config file and we parse the results back to our internal LootTable type (via SerialisiableLootTable, due to the parsing limitations of TOML).
We can then use our own data format internally to modify drop rates for each raider.