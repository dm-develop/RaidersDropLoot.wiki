The _RaidersDropLootConfig.cfg_ file contains entries for each raider type, which define drop chances for a list of implemented items, each expressed in percent.
So if you want to have a certain raider type always drop a given item, set the value for that item to 100.
If you want them to never drop that item, set it to 0.

Each entry also defines how much of the given item to spawn in the dropped resource container, so you can define, for example, that a thief should have a 50% chance to drop 100 gold pieces, the entry for that would look like this:
```TOML
[RaidersDropLoot.Thief]
RaiderType = "Thief"
Table = [
	{ AmountInBundle = 100, DropRateInPercent = 50, ID = "gold" },
]
```
You can see that the entry gives the name of the raider,

ℹ️ Each value is interpreted as the drop chance of the given item in % ℹ️ 


***

# A look behind the curtain (useful for other modders)
The entries in the .cfg file are parsed by Melon Loader using the [Tomlet](https://github.com/SamboyCoding/Tomlet) TOML library and the processed within the [ConfigManager.cs](https://github.com/dm-develop/RaidersDropLoot/blob/main/ConfigManager.cs) class of the mod.
To do this, we need to create a MelonPreferences_Category and within that create a MelonPreferences_Entry<SerialisiableLootTable> for each raider type.

When the game is loaded, Melon Loader reads the config file and we parse the results back to our internal LootTable type (via SerialisiableLootTable, due to the parsing limitations of TOML).
We can then use our own data format internally to modify drop rates for each raider.

# Note
The TOML parser seems to switch between a long-form format, where each table entry is listed separately, and the compact table format illustrated above, when writing to the config file. I have now idea why...
But, either format can be read back into the game, so it seems to be irrelevant, in which format the data is saved in the config.