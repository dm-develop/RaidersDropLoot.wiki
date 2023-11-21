# Summary
The mod interacts with the core game in 3 places and with the user in one place.
The user interaction is mediated by the config file, go [here](Loot-Tables) to learn more about editing the loot tables.
In this article we will go over the three interactions with the main game:
1. detecting raider deaths
2. spawning resources
3. checking resource stockpiles to update drop rates

***

# 1. Detecting raider deaths
This one is very easy, thanks to the event-based architecture used by Crate Entertainment and the inclusion of [Harmony](https://github.com/pardeike/Harmony) within Melon Loader.

All we have to do is [hook into](https://harmony.pardeike.net/articles/patching.html) the **OnDeath** method of the _Raider_ class of the main game and inject our loot spawning code there.
This is done within the [RaiderPatch](https://github.com/dm-develop/RaidersDropLoot/blob/main/Patches/RaiderPatch.cs) class.

# 2. Spawning loot
Whenever a raider dies, we check query their loot table and roll for loot.
This is done within the [LootManager](https://github.com/dm-develop/RaidersDropLoot/blob/main/LootSystem/LootManager.cs) class.

The list of items to spawn determined this way is then fed to the [ItemManager](https://github.com/dm-develop/RaidersDropLoot/blob/main/LootSystem/ItemManager.cs).
The ItemManager then adds the requested resources to the raider isntance's stolen item inventory, so the items will be dropped on their death.

# 3. Updating drop rates
The mod periodically checks the stockpiles of different items to adjust the drop rates accordingly. See the [Loot-Tables](Loot-Tables) page for more info on this system.