# PossibleItems

This contains the list of items that can be generated in the current Floor Configuration. Items can only be generated when the Floor is created.

Its fields are:
- `ClassId`: The Id of an item.
- `SimultaneousMaxForKindInFloor`: Indicates how many items of this Id can be on the Floor at the same time.
- `ChanceToPick`: Indicates the odds (1 to 100) to pick an item from the entire pool. **The sum of all `ChanceToPick` from PossibleItems must equal 100!**