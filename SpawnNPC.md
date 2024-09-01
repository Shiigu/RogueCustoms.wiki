# SpawnNPC

**Description**:

`Source` attempts to spawn an NPC on a target Tile. The NPC will be of the same Faction as `Source`.

**Required Parameters**:
- `Id`: The Id of the NPC that would be spawned.
- `Accuracy`: The odds (1 to 100) for `Source` to spawn an NPC. It multiplies User's Accuracy if it's a Character.
- `BypassesAccuracyCheck`: If `false`, the Action's final Accuracy will be calculated as Accuracy * (`Source`'s Accuracy - `Target`'s Evasion) / 100. If `true`, the final Accuracy will be the same value as in `Accuracy`.

**Optional Parameters**: None

**Result**:

An NPC of type `Id` will be spawned on the target Tile.

Returns `true` (Success) if the NPC was spawned. Returns `false` (Failure) if it misses, there's already someone on the Tile or the Tile isn't walkable.