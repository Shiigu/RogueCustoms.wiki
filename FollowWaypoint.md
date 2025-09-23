# FollowWaypoint

**Description**:

`Source` try to pursue a Tile whose `WaypointId` is the same as `Id`.

**Required Parameters**:
- `Id`: The Id of the Waypoint to folow.

**Optional Parameters**: None

**Result**:

`Source` will pursue a Tile whose `WaypointId` is the same as `Id`. If there are multiple Tiles with the same `WaypointId`, it will pursue one at random.

`Source` will ignore anyone that might be targetable by any of their Actions, and will pursue the Waypoint until it's standing on top of it, or is told to stop.

Does nothing if `Source` is not an NPC.

Always returns `true` (Success).