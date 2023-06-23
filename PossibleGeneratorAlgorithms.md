# PossibleGeneratorAlgorithms

This contains the list of algorithms that can be used to generate a Floor in the current Floor Configuration.

The Generator Algorithms work by splitting the map into `Rows`x`Columns` cells of identical (if possible), size. Every Room, before fusing, cannot get past their respective cell's boundaries.

Its fields are:
- `Name`: The Algorithm's name. They are as follows:
    1. **Standard**: It has no particular bias towards room generation. Any possible room can be Dummy[^1] or not, but at least one will not be Dummy.
    2. **OuterDummyRing**: All the rooms at the borders of the map will be Dummies[^1]. All other rooms will be non-Dummies.
    3. **InnerDummyRing**: Opposite to the previous one. All the rooms at the borders of the map will be non-Dummies[^1]. All other rooms will be Dummies.
    4. **OneBigRoom**: Generates a single room of a variable size.
- `Rows`: Indicates the amount of Rows the Floor will be split into.
- `Columns`: Indicates the amount of Columns the Floor will be split into.

It is possible to have multiple Algorithms with the same name.

**NOTE**: A Generator Algorithm will be valid if it allows the game to generate a Room with a size of at least 5x5 in every row and column.