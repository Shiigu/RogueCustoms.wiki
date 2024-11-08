# Elements

This contains all the Attack Elements in the Dungeon. Every `DealDamage` Action call will feature an Element.

Its fields are:
- `Id`: The Element's Id. Used internally for identification.
- `Name`: The Element's name. Can be the name of a Key in the `Locales` Key-Pair section.
- `Color`: Indicates the Color in which the messages of damage taken by this Element will be displayed.
- `ResistanceStatId`: The Damage dealt in a `DealDamage` Action with this element will be reduced by a percentage by the value of the stat. Can be left empty, in which case the Element will be unresisted. The stat must be of the `Percentage` type.
- `ExcessResistanceCausesHealDamage`: If `true`, if the Resistance to the Element is higher than 100, it will cause the `DealDamage` action to turn into a `HealDamage` Action. If `false`, it will instead cause no damage.
- `OnAfterAttack`: Indicates an Action that can be autonomously performed after a Character tries to `DealDamage` with this Element. It applies even if `HealDamage` is called instead. Actions are explained [Here][actionsandeffects].

[consolerepresentation]: https://github.com/Shiigu/RogueCustoms/wiki/ConsoleRepresentation
[actionsandeffects]: https://github.com/Shiigu/RogueCustoms/wiki/Actions-and-Effects