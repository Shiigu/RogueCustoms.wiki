# Special Tiles

This contains all the custom, special Tile Types in the Dungeon.

Its fields are:
- `Id`: The Tile Type's Id. Used internally for identification.
- `Name`: The Tile Type's name. Can be the name of a Key in the `Locales` Key-Pair section.
- `Description`: What will be shown when inspected by the Player in-game. Can be the name of a Key in the `Locales` Key-Pair section.
- `IsWalkable`: If `true`, Characters can stand on top of it.
- `IsSolid`: If `true`, it will stop Line of Sight calculations, and will prevent Ranged Actions from going through it.
- `IsVisible`: If `true`, Characters can see it.
- `AcceptsItems`: If `true`, Characters can stand on top of it.
- `CanBeTransformed`: If `true`, the Tile is an acceptable target of a `TransformTile` Action.
- `CanVisiblyConnectWithOtherTiles`: If `true`, the Tile Type will have a set of Console Representations to allow visible horizontal, vertical or corner connections between Tiles of this Type. Console Representations are explained [Here][consolerepresentation].
- `CanHaveMultilineConnections`: **Only apples if `CanVisiblyConnectWithOtherTiles` is `true`**. If `true`, an extra set of Console Representations will appear to allow visible connections between multiple rows of the same Tile Type.
- `CausesPartialInvisibility`: If `true`, Characters standing on a Tile of this Type will be invisible to Characters not standing on a Tile of this Type.
- `OnStood`: Indicates an Action that can be autonomously performed if a Character steps into the Tile. Actions are explained [Here][actionsandeffects].

[consolerepresentation]: https://github.com/Shiigu/RogueCustoms/wiki/ConsoleRepresentation
[actionsandeffects]: https://github.com/Shiigu/RogueCustoms/wiki/Actions-and-Effects