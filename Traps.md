# Traps

This contains all the traps in the Dungeon - in more technical descriptions, anything that can't die or be put in the inventory.

Its fields are:
- `Id`: The Trap's Id. Used internally for identification.
- `Name`: The Trap's name. Can be the name of a Key in the `Locales` Key-Pair section.
- `Description`: What will be shown when inspected by the Player in-game. Can be the name of a Key in the `Locales` Key-Pair section.
- `ConsoleRepresentation`: Indicates how it will be shown in the Console Client. Console Representations are explained [Here][consolerepresentation].
- `StartsVisible`: If `false`, the Trap will be invisible until an action involving them is performed.
- `Power`: Indicates the Trap's "strength". Can be used as a parameter in an action, and can be written using Dungeons & Dragon's Dice Notation.
- `OnStepped`: Indicates a set of actions that can be autonomously performed if a Trap is stepped on by a Character. Actions are explained [Here][actionsandeffects].

[consolerepresentation]: https://github.com/Shiigu/RogueCustoms/wiki/ConsoleRepresentation
[actionsandeffects]: https://github.com/Shiigu/RogueCustoms/wiki/Actions-and-Effects