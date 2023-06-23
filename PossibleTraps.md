# PossibleTraps

This contains the list of traps that can be generated in the current Floor Configuration. Traps can only be generated when the Floor is created.

Its fields are:
- `ClassId`: The Id of a trap.
- `SimultaneousMaxForKindInFloor`: Indicates how many traps of this Id can be on the Floor at the same time.
- `ChanceToPick`: Indicates the odds (1 to 100) to pick a trap from the entire pool. **The sum of all `ChanceToPick` from PossibleTraps must equal 100!**