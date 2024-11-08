# TilesetInfos

Tilesets represent how the components of a Floor will be displayed in Clients. Console Representations are explained [Here][consolerepresentation].

It's composed of a group of Console Representations, one per Tile Type:
- `Connector`: Only used to indicate the portions of a `Wall` that connect to a `Hallway`.

- `Central`: Either indicates the only, default Representation (if the Tile Type has `CanVisiblyConnectWithOtherTiles` set to `false`) or, if it has `CanHaveMultilineConnections` set to `true`, indicates the Representation when a Tile is surrounded in all four sides by a Tile of the same Type.

The following Representations only apply if `CanVisiblyConnectWithOtherTiles` is set to `true`:

- `TopLeft`: Indicates the Representation of a top left corner.
- `TopRight`: Indicates the Representation of a top right corner.
- `BottomLeft`: Indicates the Representation of a bottom left corner.
- `BottomRight`: Indicates the Representation of a bottom right corner.
- `Horizontal`: Indicates the Representation when a Tile is surrounded by the left and right sides by a Tile of the same Type.
- `Vertical`: Indicates the Representation when a Tile is surrounded by the upper and lower sides by a Tile of the same Type.

The following Representations only apply if `CanVisiblyConnectWithOtherTiles` and `CanHaveMultilineConnections` are both set to `true`:

- `HorizontalBottom`: Indicates the Representation when a Tile is surrounded by the left, right and upper sides by a Tile of the same Type.
- `HorizontalTop`: Indicates the Representation when a Tile is surrounded by the left, right and lower sides by a Tile of the same Type.
- `VerticalLeft`: Indicates the Representation when a Tile is surrounded by the upper, lower and right sides by a Tile of the same Type.
- `VerticalRight`: Indicates the Representation when a Tile is surrounded by the upper, lower and left sides by a Tile of the same Type.

It is possible to have multiple components of a Tileset to be represented the same way (this is more common with Hallways).

All Floor Groups **MUST** have a Tileset, but multiple Floor Groups can have the same Tileset.

For example, the following Tileset will be displayed this way:

![Tileset as seen in the Dungeon Editor](https://i.imgur.com/CfgGWvK.png)
![A Floor generated with this Tileset](https://i.imgur.com/TEYRcPu.png)

[consolerepresentation]: https://github.com/Shiigu/RogueCustoms/wiki/ConsoleRepresentation