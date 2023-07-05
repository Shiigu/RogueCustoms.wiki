# Teleport

**Description**:

`Source` attempts to teleport `Target` to another empty tile.

**Required Parameters**:
- `Chance`: The odds (1 to 100) for `Target` to be teleported. If 100 or higher, it will be guaranteed to be teleported.
- `Target`: The one who will be teleported. Normally the same object as in `Target`.

**Optional Parameters**: None

**Result**:

`Target` will be teleported to an empty Floor tile somewhere in the Floor, if it succeeds. It may fail, either because the `Chance` check failed, or because `Target` was in a Hallway tile.

Returns `true` (Success) if `Target` was teleported. Returns `false` (Failure) otherwise.