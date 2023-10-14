# TilesetInfos

Tilesets represent how the components of a Floor will be displayed in Clients.

It's composed of a group of Console Representations:

- **Walls**: These are six Console Representations that belong to each of a Room's corners, horizontal walls and vertical walls. There's also a seventh Console Representation, the `Hallway Connector`, that indicates the tile that connects a room with a hallway (or another room), and is used for both horizontal and vertical walls.
- **Hallways**: These are eleven Console Representations that belong to corridors between Rooms.
- **Unoccupied Floor**: This is the Console Representation for a Tile in a room that has nothing visible placed on it.
- **Stairs**: This is the Console Representation of the Stairs, which are used to go from Floor to Floor.
- **Empty**: This is the Console Representation for inaccessible tiles.

It is possible to have multiple components of a Tileset to be represented the same way (this is more common with Hallways).

All Floor Groups **MUST** have a Tileset, but multiple Floor Groups can have the same Tileset.

For example, the following Tileset will be displayed this way:

![Tileset as seen in the Dungeon Editor](https://i.imgur.com/CfgGWvK.png)
![A Floor generated with this Tileset](https://i.imgur.com/TEYRcPu.png)