# Parsing Functions

This contains all the functions that can be used in an Action or Effect to calculate your expressions. Actions are explained [Here][actionsandeffects].

Functions and parameters are case-insensitive. Calling `Rng(1,3)`, `RNG(1,3)` and `rng(1,3)` will have the exact same result.

- `Rng(X,Y)`: It returns an integer number no lower than `X` and no higher than `Y`. `X` and `Y` must both be integers.
- `FlagExists(FlagName)`: Returns `true` if there's a Flag whose name is `FlagName`.
- `HasStatus(EntityName, StatusId)`: Returns `true` if `EntityName` has an Altered Status of Id `StatusId`. `EntityName` must be one of `This`, `Source`, `Target`, `OriginalTarget` or `Player`.
- `DoesNotHaveStatus(EntityName, StatusId)`: Returns `true` if `EntityName` does not have an Altered Status of Id `StatusId`. `EntityName` must be one of `This`, `Source`, `Target`, `OriginalTarget` or `Player`.
- `Concat(m,n)`: Returns a string that concatenates the strings `m` and `n`. `m` and `n` must both be strings.
- `Replace(x,m,n)`: Returns string `x`, but replacing all ocurrences of `m` with `n`. `x`, `m` and `n` must all be strings.
- `Lower(m)`: Returns string `m`, but in lowercase. `m` must be a string.
- `Upper(m)`: Returns string `m`, but in uppercase. `m` must be a string.
- `Trim(m)`: Returns string `m`, but without surrounding white-spaces. `m` must be a string.
- `Floor(x, y)`: Returns decimal `x`, but truncated to `y` digits, rounded down. `x` must be a decimal, and `y` must be an integer.
- `Ceiling(x, y)`: Returns decimal `x`, but truncated to `y` digits, rounded up regardless of how far-away it is from the middle point. `x` must be a decimal, and `y` must be an integer.
- `UsesStat(EntityName, StatId)`: Returns `true` if `EntityName` has a Stat of Id `StatId`. `EntityName` must be one of `This`, `Source`, `Target`, `OriginalTarget` or `Player`.
- `TileIsOccupied()`: Returns `true` if the target Tile is occupied or is a Door.
- `TileHasDeadAllies(EntityName)`: Returns `true` if the target Tile has dead Characters that were allied to `EntityName`. `EntityName` must be one of `This`, `Source`, `Target`, `OriginalTarget` or `Player`.
- `CurrentItem(EntityName, ItemSlotId)`: Returns the Item `EntityName` has equipped on slot `ItemSlotId`. Returns empty if there's no Equipped Item in that `ItemSlotId`, or if `EntityName` lacks the `ItemSlotId`. `EntityName` must be one of `This`, `Source`, `Target`, `OriginalTarget` or `Player`.
- `DistanceBetween(EntityName1, EntityName2)`: Returns the distance between `EntityName1` and `EntityName2`. `EntityName1` and `EntityName2` must be one of `This`, `Source`, `Target`, `OriginalTarget` or `Player`.
- `AreInTheSameRoom(EntityName1, EntityName2)`: Returns `true` if the `EntityName1` and `EntityName2` are in the same Room, or, if they are in a Hallway, they are in adjacent Tiles. `EntityName1` and `EntityName2` must be one of `This`, `Source`, `Target`, `OriginalTarget` or `Player`.
- `RollAClass(ClassId1|Weight1, ClassId2|Weight2, ..., ClassIdN|WeightN)`: Returns a random `ClassId`, the randomization process being done alongside the Weights established for each `ClassId`. The Weights must be positive integers.
- `RollAnItem(ItemType)`: Returns a random `ClassId` on an Item with the specified `ItemType` with `CanDrop` set to `true`. If no `ItemType` is specified, it returns an Item of any Type.
- `CurrentFloorLevel()`: Returns the Current Floor Level of the Dungeon.
- `IsInventoryFull(EntityName)`: Returns `true` if `EntityName`'s Inventory is full. `EntityName` must be one of `This`, `Source`, `Target`, `OriginalTarget` or `Player`.
- `RollAnAction(EntityName)`: Returns a random `SelectionId` of an `OnAttack` action belonging to `EntityName`, that does not originate from an unequippable Item. `EntityName` must be one of `This`, `Source`, `Target`, `OriginalTarget` or `Player`.
- `HasAWaypoint(EntityName)`: Returns `true` if `EntityName` is pursuing a Waypoint. `EntityName` must be one of `This`, `Source`, `Target`, `OriginalTarget` or `Player`.
- `IsOnWaypoint(EntityName, WaypointId)`: Returns `true` if `EntityName` is standing on a Tile that is a Waypoint with Id `WaypointId`. `EntityName` must be one of `This`, `Source`, `Target`, `OriginalTarget` or `Player`.
- `IsHardcoreMode()`: Returns `true` if Hardcore Mode is enabled.

[actionsandeffects]: https://github.com/Shiigu/RogueCustoms/wiki/Actions-and-Effects