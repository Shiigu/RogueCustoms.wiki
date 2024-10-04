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
- `StatModifiers`: It's a list of Key-Value pairs, where the Key is a `Character`'s Stat. If it's a `Weapon` or `Armor`, the `Character`'s respective Stats will be modified when it's Equipped. If it's a `Consumable`, it will apply as long as the `Item` is in the Inventory. These effects are passive, and cannot be removed by a `CleanseStatAlteration` or `CleanseStatAlterations` Effect.
- `OnTurnStart`: Indicates an Action that the Item can autonomously perform, if equipped by a Character, at the start of a turn. Actions are explained [Here][actionsandeffects].
- `OnAttack`: Indicates a set of actions that can be performed when targeting. If it's a `Weapon` or `Armor`, they will be available for the Character that has it Equipped. If it's a `Consumable`, they will be available for the Character that has it in the Inventory. Actions are explained [Here][actionsandeffects].
- `OnAttacked`: Indicates an Action that can be autonomously performed, if a Character Equipping it is attacked. Actions are explained [Here][actionsandeffects].
- `OnUse`: Indicates an Action that can be performed by a Character when using the Item. Actions are explained [Here][actionsandeffects]. The Dungeon Editor only allows adding, editing and removing this Action if the Item is a `Consumable`.
- `OnDeath`: Indicates an Action that can be performed when a Character owning the Item dies. Actions are explained [Here][actionsandeffects].

[consolerepresentation]: https://github.com/Shiigu/RogueCustoms/wiki/ConsoleRepresentation
[actionsandeffects]: https://github.com/Shiigu/RogueCustoms/wiki/Actions-and-Effects