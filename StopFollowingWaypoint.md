# StopFollowingWaypoint

**Description**:

`Source` try to top pursuing a Waypoint Tile.

**Required Parameters**: None

**Optional Parameters**: None

**Result**:

`Source` will stop pursuing a Tile with the `WaypointId` they were pursuing.

Does nothing if `Source` is not an NPC, or if they were not pursuing a Waypoint Tile to begin with.

Always returns `true` (Success).