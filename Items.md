# Items

This contains all the items in the Dungeon - in more technical descriptions, anything that can be put in the inventory. Even enemy-only weapons and armor have to be defined here.

Its fields are:
- `Id`: The Item's Id.
- `Name`: The Item's name. Can be the name of a Key in the `Locales` Key-Pair section.
- `Description`: Indicates the Item's description in the Console Client's Inventory Screen. Can be used to explain what it does. Can be the name of a Key in the `Locales` Key-Pair section.
- `ConsoleRepresentation`: Indicates how it will be shown in the Console Client. Console Representations are explained [Here][consolerepresentation].
- `EntityType`: For an Item, it can be `Weapon`, `Armor`, or `Consumable`.
- `StartsVisible`: If `false`, the Item will be invisible until an action involving them is performed.
- `Power`: Indicates the Item's "strength". Can be used as a parameter in an action, and can be written using Dungeons & Dragon's Dice Notation. In a `Weapon`, it adds to a Character's Damage. In an `Armor`, it adds to a Character`s Mitigation.
- `OnTurnStartActions`: Indicates a set of actions that the Item can autonomously perform, if equipped by a Character, at the start of a turn. Actions are explained [Here][actionsandeffects]. The Dungeon Editor only allows adding and editing only one of these Actions for each Character.
- `OnAttackActions`: Indicates a set of actions that can be performed, if owned by a Character, when targeting. Actions are explained [Here][actionsandeffects].
- `OnAttackedActions`: Indicates a set of actions that can be autonomously performed, if a Character equipping it is attacked. Actions are explained [Here][actionsandeffects]. The Dungeon Editor only allows adding and editing only one of these Actions for each Character.
- `OnItemSteppedActions`: Indicates a set of actions that can be autonomously performed if an Item, when in the Floor, is stepped on by a Character. Actions are explained [Here][actionsandeffects]. The Dungeon Editor only allows adding and editing only one of these Actions for each Character.
- `OnItemUseActions`: Indicates a set of actions that can be performed by a Character when using the Item. Actions are explained [Here][actionsandeffects]. The Dungeon Editor only allows adding and editing only one of these Actions for each Character.

[consolerepresentation]: https://github.com/Shiigu/RogueCustoms/wiki/ConsoleRepresentation
[actionsandeffects]: https://github.com/Shiigu/RogueCustoms/wiki/Actions-and-Effects