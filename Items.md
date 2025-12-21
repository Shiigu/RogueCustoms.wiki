# Items

This contains all the items in the Dungeon - in more technical descriptions, anything that can be put in the inventory. Even enemy-only weapons and armor have to be defined here.

Its fields are:
- `Id`: The Item's Id.
- `Name`: The Item's name. Can be the name of a Key in the `Locales` Key-Pair section.
- `Description`: Indicates the Item's description in the Console Client's Inventory Screen. Can be used to explain what it does. Can be the name of a Key in the `Locales` Key-Pair section.
- `ConsoleRepresentation`: Indicates how it will be shown in the Console Client. Console Representations are explained [Here][consolerepresentation].
- `ItemType`: Indicates the corresponding Type of the item, applying for situations such as Identification or Slots to occupy.
- `RequiredPlayerLevel`: Indicates the minimum `Level` the Player needs to either equip the Item, or to make use of its effects (if it's not Equippable).
- `CanDrop`: If `false`, the Item will never be rolled from `RollAnItem` or a `Loot Table` drop.
- `CanBeUnequipped`: If `false`, the Item will never be removable from a Character's Equipment.
- `StartsVisible`: If `false`, the Item will be invisible until an action involving them is performed.
- `Power`: Indicates the Item's "strength". Can be used as a parameter in an action, and can be written using Dungeons & Dragon's Dice Notation, or in an `[X;Y]` interval. Whether this affects Damage, Mitigation or Use Power depends on the `ItemType`.
- `StatModifiers`: It's a list of Key-Value pairs, where the Key is a `Character`'s Stat and the `Value` is how much it gets modified. If the `ItemType` is Equippable, the `Character`'s respective Stats will be modified when it's Equipped. If `ItemType` is **NOT** Equippable, it will apply as long as the `Item` is in the Inventory. These effects are passive, and cannot be removed by a `CleanseStatAlteration` or `CleanseStatAlterations` Effect. Stats are explaned [here][statinfos].
- `OnTurnStart`: Indicates an Action that the Item can autonomously perform, if equipped by a Character, at the start of a turn. Actions are explained [Here][actionsandeffects].
- `OnAttack`: Indicates a set of actions that can be performed when targeting. If it's an Equippable item, they will be available for the Character that has it Equipped. If `ItemType` is **NOT** Equippable, they will be available for the Character that has it in the Inventory. Actions are explained [Here][actionsandeffects].
- `OnAttacked`: Indicates an Action that can be autonomously performed if a Character Equipping it is attacked. Actions are explained [Here][actionsandeffects].
- `OnUse`: Indicates an Action that can be performed by a Character when using the Item. Actions are explained [Here][actionsandeffects]. The Dungeon Editor only allows adding, editing and removing this Action if the Item is a `Consumable`.
- `OnDeath`: Indicates an Action that can be performed when a Character owning the Item dies. Actions are explained [Here][actionsandeffects].
- `MinimumQualityLevel`: Indicates the Item's lowest possible Quality Level. If it attemps to roll an inferior Quality Level, it will be changed to this. Quality Levels are explained [Here][qualitylevelinfos].
- `MaximumQualityLevel`: Indicates the Item's highest possible Quality Level. If it attemps to roll a superior Quality Level, it will be changed to this. Quality Levels are explained [Here][qualitylevelinfos].
- `QualityLevelOdds`: Indicates the weighted odds for the Item to roll each Quality Level. This gets ignored by a Loot Table with `OverridesQualityLevelOddsOfItems` set to `true`.

[consolerepresentation]: https://github.com/Shiigu/RogueCustoms/wiki/ConsoleRepresentation
[actionsandeffects]: https://github.com/Shiigu/RogueCustoms/wiki/Actions-and-Effects
[qualitylevelinfos]: https://github.com/Shiigu/RogueCustoms/wiki/QualityLevelInfos
[statinfos]: https://github.com/Shiigu/RogueCustoms/wiki/StatInfos