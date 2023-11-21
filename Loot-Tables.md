The _RaidersDropLootConfig.cfg_ file contains entries for each raider type, which define drop chances for a list of implemented items, each expressed in percent.
So if you want to have a certain raider type always drop a given item, set the value for that item to 100.
If you want them to never drop that item, set it to 0.

Each entry also defines how much of the given item to spawn in the dropped resource container, so you can define, for example, that an Archer should have a 80% chance to drop 10 arrows and a 70% chance to drop their bow, the entry for that would look like this:
```TOML
[RaidersDropLoot.Archer]
RaiderType = "Archer"

[[RaidersDropLoot.Archer.Table]]
AmountInBundle = 10
BaseDropChanceInPercent = 80
ID = "arrow"
IsDynamic = true

[[RaidersDropLoot.Archer.Table]]
AmountInBundle = 1
BaseDropChanceInPercent = 70
ID = "bow"
IsDynamic = true
```

Starting with version 2.0.0 of the mod, we can also toggle, whether the drop chance should be adjusted based on the player's stockpile of the resource in question.
This is toggled on a per-item basis using the "IsDynamic flag".

We can modify the way drop chances are adjusted using these parameters in the config:
```TOML
dropChanceAdjustmentIntervalInSeconds = 15

lostItemsBonusInPercentPoints = 30
lostItemsThreshold = 10
producedItemsPenaltyInPercentPoints = -20
producedItemsThreshold = 10
unusedItemsPenaltyInPercentPoints = -80
unusedItemsThreshold = 50
```
Here, _Bonus_ and _Penalty_ settings are used to modify the final drop chance like so:
```
finalDropChance = baseDropChanceInpercent + lostItemsBonus + producedItemsPenalty + unusedItemsPenalty
```
The final drop chance is set to 0 if this operation would result in a negative value.

The _threshold_ parameters define above which value the adjust goes into effect.
Each threshold is based on yearly changes.
So in the example above, if the player has produced more than 10 units of a given resource in the current year, the drop chance of that item would be adjusted downwards by 20% percent points.

Finally, the AdjustmentInterval parameter defines how often the player's stockpiles will be checked for loot chance adjustments.
***

# A look behind the curtain (useful for other modders)
The entries in the .cfg file are parsed by Melon Loader using the [Tomlet](https://github.com/SamboyCoding/Tomlet) TOML library and the processed within the [ConfigManager.cs](https://github.com/dm-develop/RaidersDropLoot/blob/main/ConfigManager.cs) class of the mod.
To do this, we need to create a MelonPreferences_Category and within that create a MelonPreferences_Entry<SerialisiableLootTable> for each raider type.

When the game is loaded, Melon Loader reads the config file and we parse the results back to our internal LootTable type (via SerialisiableLootTable, due to the parsing limitations of TOML).
We can then use our own data format internally to modify drop rates for each raider.

# Note
The TOML parser seems to switch between a long-form format, where each table entry is listed separately, and the compact table format illustrated above, when writing to the config file. I have now idea why...
But, either format can be read back into the game, so it seems to be **mostly** irrelevant, in which format the data is saved in the config.