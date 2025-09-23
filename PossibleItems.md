# PossibleItems

This contains the list of items that can be generated in the current Floor Configuration. Items can only be generated when the Floor is created.

Its fields are:
- `ClassId`: The Id of an item.
- `MinLevel`: The lowest level the Item can have in this configuration.
- `MaxLevel`: The highest level the Item can have in this configuration. Both `MinLevel` and `MaxLevel` can be the same (meaning the Item can only be at one level), but `MaxLevel` cannot be lower than `MinLevel`.
- `SimultaneousMaxForKindInFloor`: Indicates how many items of this Id can be on the Floor at the same time.
- `ChanceToPick`: Indicates the odds (a number higher than 0) to pick an item from the entire pool. The game uses a Weighted Randomization system to calculate odds.
- `SpawnCondition`: If there's a Condition, it will be evaluated before considering if this object can be spawned. It will only be spawned if it returns `true` or there's no condition at all.