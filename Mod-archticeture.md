# Summary
The mod interacts with the core game in 3 places and with the user in one place.
The user interaction is mediated by the config file, go [here](Loot-Tables) to learn more about editing the loot tables.
In this article we will go over the three interactions with the main game:
1. fetching resource prefabs
2. detecting raider deaths
3. spawning resources

***

# 1. Fetching resource assets
To be able to spawn any resources, we must first fetch their [prefabs](https://docs.unity3d.com/Manual/Prefabs.html) from the running game.
Using [unity inspector](https://github.com/sinai-dev/UnityExplorer) we can figure out that all the resources available in the game have a prefab named
PREFIX_ITEMNAME_Resource or Resource_Villager_ITEMNAME, so we can look for these IDs in within the game.

Normally one would try to get these items from the active scene via tags. etc, however since the prefabs are not active in any of the main scenes, we have to fetch them using expensive calls to [FindResourcesOfTypeAll](https://docs.unity3d.com/ScriptReference/Resources.FindObjectsOfTypeAll.html).
This is done as soon as a game session is loaded, and the prefabs are then cached, so we do not slow down the game with search calls.

This is done within the [PrefabManager](https://github.com/dm-develop/RaidersDropLoot/blob/main/PrefabManager.cs) class.

# 2. Detecting raider deaths
This one is very easy, thanks to the event-based architecture used by Crate Entertainment and the inclusion of [Harmony](https://github.com/pardeike/Harmony) within Melon Loader.

All we have to do is [hook into](https://harmony.pardeike.net/articles/patching.html) the **OnDeath **method of the _Raider _ class of the main game and inject our loot spawning code there.
This is done within the [RaiderPatch](https://github.com/dm-develop/RaidersDropLoot/blob/main/RaiderPatch.cs) class.

# 3. Spawning loot
Whenever a raider dies, we check query their loot table and roll for loot.
This is done within the [LootManager](https://github.com/dm-develop/RaidersDropLoot/blob/main/LootManager.cs) class.

The list of items to spawn determined this way is then fed to the [SpawnManager](https://github.com/dm-develop/RaidersDropLoot/blob/main/LootItemSpawnManager.cs).
The SpawnManager then instantiates a new copy of the respective resource prefab and crucially also hooks up that new copy with the
_ResourceManager _and _WorkBucketManager _of the main game, so Villagers can pick up the new items etc.