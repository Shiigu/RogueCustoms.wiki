# SpawnNPC

**Description**:

`Source` attempts to spawn an NPC on a target Tile. The NPC will be of the same Faction as `Source`.

**Required Parameters**:
- `Id`: The Id of the NPC that would be spawned.
- `Level`: Indicates the level of the spawned NPC.
- `InheritsSpawnerColour`: If `true`, the spawned NPC's `ConsoleRepresentation` will have the same `ForegroundColor` as the Character that spawned them. Console Representations are explained [Here][consolerepresentation].
- `Accuracy`: The odds (0 to 100) for `Source` to spawn an NPC. It multiplies User's Accuracy if it's a Character.
- `BypassesAccuracyCheck`: If `false`, the Action's final Accuracy will be calculated as Accuracy * (`Source`'s Accuracy - `Target`'s Evasion) / 100. If `true`, the final Accuracy will be the same value as in `Accuracy`.
- `CustomName`: The name the spawned NPC will have.

**Optional Parameters**: None

**Result**:

An NPC of type `Id` will be spawned on the target Tile with the indicated `Level`.

Returns `true` (Success) if the NPC was spawned. Returns `false` (Failure) if it misses, there's already someone on the Tile or the Tile isn't walkable.

[consolerepresentation]: https://github.com/Shiigu/RogueCustoms/wiki/ConsoleRepresentation