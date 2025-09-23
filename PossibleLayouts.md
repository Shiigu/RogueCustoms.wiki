# PossibleLayouts

This contains the list of algorithms that can be used to generate a Floor in the current Floor Configuration.

There are two types of algorithms.

## ProceduralGenerator

The Procedural Generator Algorithms work by splitting the map into `Rows`x`Columns` cells of identical (if possible), size. Every Room, before fusing, cannot get past their respective cell's boundaries.

Its fields are:
- `Name`: The Algorithm's name. Only one Algorithm per Floor Group can have this name.
- `Rows`: Indicates the amount of Rows the Floor will be split into.
- `Columns`: Indicates the amount of Columns the Floor will be split into.
- `MinRoomSize`: Indicates the minimum `Width`x`Height` for any given non-Dummy Room in the Floor. Can be customized, but cannot be any smaller than 5x5.
- `MaxRoomSize`: Indicates the maximum `Width`x`Height` for any given non-Dummy Room in the Floor. Can be customized, but the maximum possible size will depend on how many `Rows` and `Columns` are present.
- `RoomDisposition`: Indicates the sequence of Rooms and Connections in the Algorithm. Split it into as many `Rows` and `Columns` and columns this Layout has, and you get an estimate of the Room and Connection configuration. Every one of them is identified by a single Char:
    - `R`: Indicates a Guaranteed non-Dummy Room.
    - `D`: Indicates a Guaranteed Dummy Room.
    - `?`: In a Room slot, indicates it can be a normal Room, a Dummy Room, or nothing. In a Hallway slot, it indicates a normal Hallway, a fusion beween Rooms, or nothing.
    - `-`: In a Room slot, indicates there won't be any Room. In a Hallway slot, it indicates there won't be any Connection.
    - `+`: Indicates a Guaranteed Hallway between Rooms.
    - `=`: Indicates a Guaranteed Fusion between Rooms.
    - ` `: Exclusive for slots where there are no Rooms to connect. Indicates nothing will be present here. Cannot be changed.

The Dungeon Editor has four Room Disposition Templates that can be used to easily add algorithms to the Floor Group:
    1. **Standard**: Every Room and Connection will be random.
    2. **OuterDummyRing**: There will be "rings" in the Disposition. From the outer one to the inner one, they will be alternating between a ring of Guaranteed non-Dummy Rooms and a ring of Guaranteed Dummy Rooms. All Connections are Random.
    3. **InnerDummyRing**: There will be "rings" in the Disposition. From the outer one to the inner one, they will be alternating between a ring of Guaranteed Dummy Rooms and a ring of Guaranteed non-Dummy Rooms. All Connections are Random.
    4. **OneBigRoom**: Generates a single guaranteed non-Dummy Room.

**NOTE**: A Layout will be valid if it allows the game to generate a Room with a size of at least 5x5 in every row and column.

## StaticGenerator

The Static Generator Algorithms work with a vast majority of constant data.

Its fields are:
- `Name`: The Algorithm's name. Only one Algorithm per Floor Group can have this name.
- `FloorGeometry`: Indicates the disposition of `Empty`, `Wall`, `Floor` and `Hallway` tiles in the Floor.Every one of them is identified by a single Char:
    - `-`: `Empty`.
    - `#`: `Wall`.
    - `.`: `Floor`.
    - `+`: `Hallway`.
- `SpecialSpawns`: Indicates all static interactable spawns in the Floor.

**NOTE**: A Layout will be valid if at least one Room can be detected, and if the Player can reach the Stairs from any possible Position. The layout will always be valid if at least one Room can be detected and either the Player or Stairs positions aren't predetermined. Unlike Procedural Generators, the requirements for solvability are a lot more lax and only expects the Player to be able to reach the Stairs under current conditions and existing keys.

## SpecialSpawns

Under a Special Spawn, there will always be a `Floor` tile underneath, unless it's a Special Tile.

Regardless of the type of Special Spawn, its fields are:
- `SpawnId`: Indicates the type of SpecialSpawn.
- `X`: Indicates the X position of the Tile this SpecialSpawn will be in.
- `Y`: Indicates the Y position of the Tile this SpecialSpawn will be in.

Depending on type of SpecialSpawn, the behaviour and extra fields will change.

- `Stairs`: Indicates a possible Stairs position. At Floor Generation, if there are multiple Stairs Spawns, one will be picked at random.
- A `SpecialTileTypeId`: The `Floor` Tile will be replaced by a Special Tile with the specified `SpecialTileId`.
- A Key: The `Floor` Tile will include a `Key` with the specified `KeyTypeName`.
- A Door: The `Floor` Tile will be replaced by a `Door` Tile with the specified `KeyTypeName`.
- A Character `ClassId`: The `Floor` Tile will include a Character with the specified `ClassId`. Requires an extra parameter, `Level`, to indicate the Character Level.
- `AnyCharacter`: The `Floor` Tile will include a random Character, potentially the Player Character. Requires an extra parameter, `Level`, to indicate the Character Level (this is ignored for the Player Character).
- `PlayerCharacter`: The `Floor` Tile will be a possible position for the Player Character. At Floor Generation, if there are multiple Player Character Spawns, one will be picked at random.
- `AnyAllyIncludingCharacter`: The `Floor` Tile will include a random Character Allied to the Player Character, potentially the Player Character itself. Requires an extra parameter, `Level`, to indicate the Character Level (this is ignored for the Player Character).
- `AnyAlly`: The `Floor` Tile will include a random Character Allied to the Player Character. Requires an extra parameter, `Level`, to indicate the Character Level.
- `AnyNeutral`: The `Floor` Tile will include a random Character Neutral to the Player Character. Requires an extra parameter, `Level`, to indicate the Character Level.
- `AnyEnemy`: The `Floor` Tile will include a random Character Enemy to the Player Character. Requires an extra parameter, `Level`, to indicate the Character Level.
- A Item `ClassId`: The `Floor` Tile will include an Item with the specified `ClassId`. Requires two extra parameters, `Level`, to indicate the Item Level, and `QualityLevel`, indicating the Item's Quality Level (will be changed if it's higher or lower than the Item's `MaximumQualityLevel` or `MinimumQualityLevel` respectively). Quality Levels are explained [Here][qualitylevelinfos].
- `AnyItem`: The `Floor` Tile will include a random Item. Requires two extra parameters, `Level`, to indicate the Item Level, and `QualityLevel`, indicating the Item's Quality Level (will be changed if it's higher or lower than the Item's `MaximumQualityLevel` or `MinimumQualityLevel` respectively). Quality Levels are explained [Here][qualitylevelinfos].
- A Trap `ClassId`: The `Floor` Tile will include a Trap with the specified `ClassId`.
- `AnyTrap`: The `Floor` Tile will include a random Trap.
- A Currency Pile: The `Floor` Tile will include a Currency pile with the specified `CurrencyPileId`.
- `Waypoint`: The `Floor` Tile will have a `WaypointId` equal to the extra required parameter, `WaypointId`.

[qualitylevelinfos]: https://github.com/Shiigu/RogueCustoms/wiki/QualityLevelInfos
