# FloorInfos

This contains all the information used to procedurally generate a floor. This field is an array, so you can have as many Floor Configurations as you want, but make sure no two Floor Configurations overlap in any level.

Its fields are:
- `MinFloorLevel`: The lowest Floor level in which this configuration applies.
- `MaxFloorLevel`: The highest Floor level in which this configuration applies. Both `MinFloorLevel` and `MaxFloorLevel` can be the same (meaning the Configuration only lasts for a single Floor), but `MaxFloorLevel` cannot be lower than `MinFloorLevel`. At least every Floor Level in the Dungeon must be part of a Floor Type.
- `Width`: The Floor's Width in tiles. The packaged console application can show up to 64x32 tiles at the same time, but it supports more.
- `Height`: The Floor's Height in tiles. The packaged console application can show up to 64x32 tiles at the same time, but it supports more.
- `TileSetId`: The Id of the TileSet that will be used to display the Floor's visuals in-game. More information on how to compose them is present at [TilesetInfos][tilesetinfos].
- `GenerateStairsOnStart`: If `true`, the stairs will be present on the Floor as soon as it's generated. Otherwise, you must set something or someone to `GenerateStairs` in some Action for the Stairs to spawn (otherwise you softlock).
- `PossibleMonsters`: The list of `NPC`s, both allied and enemy, that can be spawned in the current floor. More information on how to compose them is present at [PossibleMonsters][possiblemonsters].
- `SimultaneousMinMonstersAtStart`: Indicates the minimum amount of `NPC`s that the Floor will generate when it's created.
- `SimultaneousMaxMonstersAtStart`: Indicates the maximum amount of `NPC`s that the Floor will generate when it's created. Both `SimultaneousMinMonstersAtStart` and `SimultaneousMaxMonstersAtStart` can be the same (meaning the Floor will always have the same amount of monsters at start), but `SimultaneousMaxMonstersAtStart` cannot be lower than `SimultaneousMinMonstersAtStart`.
- `TurnsPerMonsterGeneration`: Indicates how many turns will pass between each attempt from the Floor to generate a monster. Say, if `TurnsPerMonsterGeneration` is 25, the Floor will attempt to generate a monster at turns 25, 50, 75, 100...
- `PossibleItems`: The list of `Item`s that can be spawned when the current floor is generated. More information on how to compose them is present at [PossibleItems][possibleitems].
- `MinItemsInFloor`: Indicates the minimum amount of items that the Floor will generate when it's created.
- `MaxItemsInFloor`: Indicates the maximum amount of items that the Floor will generate when it's created. Both `MinItemsInFloor` and `MaxItemsInFloor` can be the same (meaning the Floor will always have the same amount of items at start), but `MaxItemsInFloor` cannot be lower than `MinItemsInFloor`.
- `PossibleTraps`: The list of `Trap`s that can be spawned when the current floor is generated. More information on how to compose them is present at [PossibleTraps][possibletraps].
- `PossibleKeys`: The list of Key and Door sets that can be spawned when the current floor is generated. More information on how to compose them is present at [Keys and Doors][keysanddoors].
- `PossibleSpecialTiles`: The list of Special Tiles and algorithms that can be spawned when the current floor is generated. More information on how to compose them is present at [PossibleSpecialTiles][possiblespecialtiles].
- `MinTrapsInFloor`: Indicates the minimum amount of traps that the Floor will generate when it's created.
- `MaxTrapsInFloor`: Indicates the maximum amount of traps that the Floor will generate when it's created. Both `MinTrapsInFloor` and `MaxTrapsInFloor` can be the same (meaning the Floor will always have the same amount of traps at start), but `MaxTrapsInFloor` cannot be lower than `MinTrapsInFloor`.
- `MaxConnectionsBetweenRooms`: Indicates the maximum amount of hallways the Floor can have between the two same rooms. **Unless you are only using a Layout with exactly one Room, this must be 1 or higher.**
- `OddsForExtraConnections`: Indicates the odds (1 to 100) in which the game will try to generate an extra hallway between two rooms. Does nothing if `MaxConnectionsBetweenRooms` is lower than 2.
- `RoomFusionOdds`: Indicates the odds (1 to 100) in which the game will try to fuse two rooms. Does nothing if the generation algorithm prevents generating more than one non-Dummy room. A given Room can't be fused more than once, and Rooms can't be fused if there are no more than two non-Dummy Rooms.
- `MonsterHouseOdds`: Indicates the odds (1 to 100) in which the game will try to flag a non-Dummy Room as a Monster House. In a Monster House, lots of Items and Traps are spawned and, once the Player steps into the room, a lot of enemy NPCs will spawn at once.
- `PossibleLayouts`: The list of Floor Generation Algorithms that can be used to generate the current floor. More information on how to compose them is present at [PossibleGeneratorAlgorithms][possiblelayouts].
- `OnFloorStartActions`: Indicates an Action that will be performed when the Floor is generated. Actions are explained [Here][actionsandeffects].

[tilesetinfos]: https://github.com/Shiigu/RogueCustoms/wiki/TilesetInfos
[possiblemonsters]: https://github.com/Shiigu/RogueCustoms/wiki/PossibleMonsters
[possibleitems]: https://github.com/Shiigu/RogueCustoms/wiki/PossibleItems
[possibletraps]: https://github.com/Shiigu/RogueCustoms/wiki/PossibleTraps
[possiblespecialtiles]: https://github.com/Shiigu/RogueCustoms/wiki/PossibleSpecialTiles
[keysanddoors]: https://github.com/Shiigu/RogueCustoms/wiki/Keys-and-Doors
[possiblelayouts]: https://github.com/Shiigu/RogueCustoms/wiki/PossibleLayouts
[actionsandeffects]: https://github.com/Shiigu/RogueCustoms/wiki/Actions-and-Effects