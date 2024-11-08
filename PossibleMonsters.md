# PossibleMonsters

This contains the list of monsters (allied, neutral or enemy) that can be generated in the current Floor Configuration.

Its fields are:
- `ClassId`: The Id of a monster.
- `MinLevel`: The lowest level the monster can have in this configuration.
- `MaxLevel`: The highest level the monster can have in this configuration. Both `MinLevel` and `MaxLevel` can be the same (meaning the monster can only be at one level), but `MaxLevel` cannot be lower than `MinLevel`.
- `SimultaneousMaxForKindInFloor`: Indicates how many monsters of this Id can be on the Floor at the same time.
- `OverallMaxForKindInFloor`: Indicates how many monsters of this Id can be generated in the same Floor (even if they aren't all present at the same time).
- `ChanceToPick`: Indicates the odds (a number higher than 0) to pick a monster from the entire pool. The game uses a Weighted Randomization system to calculate odds.
- `CanSpawnOnFirstTurn`: If `true`, the monster can be generated when the Floor is generated.
- `CanSpawnAfterFirstTurn`: If `true`, the monster can be generated every `TurnsPerMonsterGeneration` turns.
- `SpawnCondition`: If there's a Condition, it will be evaluated before considering if this object can be spawned. It will only be spawned if it returns `true` or there's no condition at all.