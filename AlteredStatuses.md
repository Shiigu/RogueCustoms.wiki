# AlteredStatuses

This contains all the Altered Statuses in the Dungeon - in more technical descriptions, anything that can affect a Character for a period of time.

Its fields are:
- `Id`: The Status's Id. Two instances of an Altered Status, for considerations of `CanStack` and `CanOverwrite`, will be considered to be the same if they have the same Id.
- `Name`: The Status's name. Can be the name of a Key in the `Locales` Key-Pair section.
- `Description`: Indicates the Status's description in the Console Client's Player Info Screen. Can be used to explain what it does. Can be the name of a Key in the `Locales` Key-Pair section.
- `ConsoleRepresentation`: Indicates how it will be shown in the Console Client. Console Representations are explained [Here][consolerepresentation].
- `CanStack`: If `true`, it will be possible to have multiple copies of the same Altered Status on the same Character.
- `CanOverwrite`: If `true` and `CanStack` is `false`, attempting to apply a new instance of the Altered Status will remove the old one before applying the new one.
- `CleanseOnFloorChange`: If `true`, all instances of this Altered Status will be removed from the Player when they use the stairs.
- `CleansedByCleanseActions`: If `true`, an action with a `Cleanse` effect will remove the status.
- `OnTurnStartActions`: Indicates a set of actions that the Altered Status can autonomously perform, if applied on a Character, at the start of a turn. Actions are explained [Here][actionsandeffects]. Please note that these Actions are NOT executed in the very moment the status is Applied. For example, if you want an Altered Status that calls `ForceSkipTurn` on a Character to stop them from doing anything, not including a `ForceSkipTurn` will let them act in the turn the Altered Status is applied (but not in the following ones). The Dungeon Editor only allows adding and editing only one of these Actions for each Character.
- `OnStatusApplyActions`: Indicates a set of actions that the Altered Status will automatically perform the moment it's applied to a Character. Actions are explained [Here][actionsandeffects]. The Dungeon Editor only allows adding and editing only one of these Actions for each Character.

[consolerepresentation]: https://github.com/Shiigu/RogueCustoms/wiki/ConsoleRepresentation
[actionsandeffects]: https://github.com/Shiigu/RogueCustoms/wiki/Actions-and-Effects