# ReviveNPC

**Description**:

`Source` attempts to revive an allied NPC on a target Tile. If there are multiple NPCs, it tries to revive one at random.

**Required Parameters**:
- `Accuracy`: The odds (1 to 100) for `Source` to spawn an NPC. It multiplies User's Accuracy if it's a Character.
- `BypassesAccuracyCheck`: If `false`, the Action's final Accuracy will be calculated as Accuracy * (`Source`'s Accuracy - `Target`'s Evasion) / 100. If `true`, the final Accuracy will be the same value as in `Accuracy`.

**Optional Parameters**: None

**Result**:

An NPC allied to `Source` that died on target Tile will be revived, with full HP and MP.

Returns `true` (Success) if the NPC was revived. Returns `false` (Failure) if it misses.