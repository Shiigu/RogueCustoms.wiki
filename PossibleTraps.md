# PossibleTraps

This contains the list of traps that can be generated in the current Floor Configuration. Traps can only be generated when the Floor is created.

Its fields are:
- `ClassId`: The Id of a trap.
- `SimultaneousMaxForKindInFloor`: Indicates how many traps of this Id can be on the Floor at the same time.
- `ChanceToPick`: Indicates the odds (a number higher than 0) to pick a trap from the entire pool. The game uses a Weighted Randomization system to calculate odds.
- `SpawnCondition`: If there's a Condition, it will be evaluated before considering if this object can be spawned. It will only be spawned if it returns `true` or there's no condition at all.