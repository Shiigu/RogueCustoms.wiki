# Keys and Doors

It is possible to have some rooms locked by Doors that require Keys to open.

## How it works

Every Floor Group can have any amount of Key Types. Key Types are associated by a Type (which works as a partial name), and two objects - the Key and the Door.

Before locking a Room, the game first checks which Rooms are Candidates for having locked Doors on its entrances.

A Room is a Candidate if it fulfills any of these three conditions:
1. It is the Room with the Stairs.
2. It contains Items.
3. There's an exit from this Room that connects to a Room that has Locked Doors.

For every locked Room, all its entrances will be locked by the same Door Type. In each Floor, up to only one of each Door Type will be present at a given time, which sets a limit on how many locked Rooms can be at a given time (e.g. if a Floor Group has three defined Key Types, only up to three Rooms will be locked, regardless of settings).

Once locked Doors are generated, the corresponding Key will be spawned, either on the Floor, or in the inventory of a visible Enemy NPC.

To unlock a Door, aim at it and then go to the Attack Actions list. You will find a usable Action with the same name as the Key. If used on the right Door, the Door will disappear and become a Hallway Connector Tile.

The game will try to make sure there's a way for the Player to unlock all the Doors in the Floor. If it somehow fails to do so after enough attempts, it will remove all the Doors and Keys in the Floor, regardless of settins.

Keys don't occupy Inventory space, can be picked up even if the Inventory is full, and cannot be dropped by the Player.

Keys are destroyed, either when all the corresponding Doors in the Floor are unlocked, or when the Player moves to another Floor.

In the Dungeon JSON File, the Keys and Doors generation data is present in the `PossibleKeys` field in the Floor Group element. More information on how to compose them is present at [Floor Types][floorinfos].

## Fields

The fields in `PossibleKeys` are:
- `LockedRoomOdds`: A number between 0 and 100, that indicates the chances for a Candidate Room to be Locked.
- `MaxPercentageOfLockedCandidateRooms`: A number between 0 and 100, that indicates the percentage of non-Dummy Rooms that can be locked at a maximum. This value only has an impact if (non-Dummy Rooms / `MaxPercentageOfLockedCandidateRooms`) is lower than the amount of `KeyTypes`.
- `KeySpawnInEnemyInventoryOdds`: A number between 0 and 100, that indicates the chances for a Key to be spawned in the Inventory of a visible Enemy, rather than on the Floor.
- `KeyTypes`: Has all the Key/Door type pairings, alongside their information. You can find more information below.

The fields in `KeyTypes` are:
- `KeyTypeName`: The identifier for both the Key and the Door. It will produce two `Locales`, `KeyTypeX` and `DoorTypeX` (where `X` is `KeyTypeName`) for display names.
- `CanLockItems`: Indicates whether these Doors can be placed on a Candidate Room that has Items. Even if this is `false`, Doors can be placed on a Room with Items if `CanLockStairs` is true and the Room has the Stairs.
- `CanLockStairs`: Indicates whether these Doors can be placed on a Candidate Room that has the Stairs. Even if this is `false`, Doors can be placed on a Room with Stairs if `CanLockItems` is true an the Room has items.
- `DoorConsoleRepresentation`: Indicates how the Door will be shown in the Console Client. Console Representations are explained [Here][consolerepresentation].
- `KeyConsoleRepresentation`: Indicates how the Key will be shown in the Console Client. Console Representations are explained [Here][consolerepresentation].

[consolerepresentation]: https://github.com/Shiigu/RogueCustoms/wiki/ConsoleRepresentation
[floorinfos]: https://github.com/Shiigu/RogueCustoms/wiki/FloorInfos