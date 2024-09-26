# PossibleLayouts

This contains the list of algorithms that can be used to generate a Floor in the current Floor Configuration.

The Generator Algorithms work by splitting the map into `Rows`x`Columns` cells of identical (if possible), size. Every Room, before fusing, cannot get past their respective cell's boundaries.

Its fields are:
- `Name`: The Algorithm's name. Only one Algorithm per Floor Group can have this name.
- `Rows`: Indicates the amount of Rows the Floor will be split into.
- `Columns`: Indicates the amount of Columns the Floor will be split into.
- `MinRoomSize`: Indicates the minimum `Width`x`Height` for any given non-Dummy Room in the Floor. Can be customized, but cannot be any smaller than 5x5.
- `MaxRoomSize`: Indicates the maximum `Width`x`Height` for any given non-Dummy Room in the Floor. Can be customized, but the maximum possible size will depend on how many `Rows` and `Columns` are present.
- `RoomDisposition`: Indicates the sequence of Rooms and Connections in the Algorithm. Split it into as many `Rows` and `Columns` and columns this Layout has, and you get an estimate of the Room and Connection configuration. Every one of them is identified by a single Char:
    - `R`: Indicates a Guaranteed non-Dummy Room.
    - `D`: Indicates a Guaranteed Dummy Room.
    - `?`: In a Room slot, indicates it can be a normal Room, a Dummy Room, or nothing. In a Hallway slot, it indicates a normal Hallway, a fusion beween Rooms, or nothing.
    - `-`: In a Room slot, indicates there won't be any Room. In a Hallway slot, it indicates there won't be any Connection.
    - `+`: Indicates a Guaranteed Hallway between Rooms.
    - `=`: Indicates a Guaranteed Fusion between Rooms.
    - ` `: Exclusive for slots where there are no Rooms to connect. Indicates nothing will be present here. Cannot be changed.

The Dungeon Editor has four Room Disposition Templates that can be used to easily add algorithms to the Floor Group:
    1. **Standard**: Every Room and Connection will be random.
    2. **OuterDummyRing**: There will be "rings" in the Disposition. From the outer one to the inner one, they will be alternating between a ring of Guaranteed non-Dummy Rooms and a ring of Guaranteed Dummy Rooms. All Connections are Random.
    3. **InnerDummyRing**: There will be "rings" in the Disposition. From the outer one to the inner one, they will be alternating between a ring of Guaranteed Dummy Rooms and a ring of Guaranteed non-Dummy Rooms. All Connections are Random.
    4. **OneBigRoom**: Generates a single guaranteed non-Dummy Room.

**NOTE**: A Layout will be valid if it allows the game to generate a Room with a size of at least 5x5 in every row and column.