# NPC Modifiers

NPC Modifiers are traits that get added to NPCs. The amount of modifiers an NPC can have depends on their Level and their `ModifierData`. NPCs are explained [here][characters].

It has the following fields:
- `Id`: The NPC Modifier's Id.
- `Name`: The NPC Modifier Name. Can be the name of a Key in the `Locales` Key-Pair section.
- `NameColor`: The Color this NPC Modifier will be seen printed with in the Game Client. It's written in this order: `Red,Green,Blue,Alpha`.
- `MinimumItemLevel`: Items whose `Level` is lower than this field value can never spawn with this Affix.
- `StatModifiers`: It's a list of Key-Value pairs, where the Key is a `Character`'s Stat and the `Value` is how much it gets modified. These effects are passive, and cannot be removed by a `CleanseStatAlteration` or `CleanseStatAlterations` Effect. Stats are explaned [here][statinfos].
- `OnSpawn`: Indicates an Action that can be autonomously performed when the NPC with the Modifier is generated. Unlike other Actions, this does not turn an invisible NPC visible. Actions are explained [Here][actionsandeffects].
- `OnTurnStart`: Indicates an Action that the NPC with the Modifier can autonomously perform at the start of a turn. Actions are explained [Here][actionsandeffects].
- `OnAttack`: Indicates an Action that the NPC with the Modifier can perform when targeting. Actions are explained [Here][actionsandeffects].
- `OnAttacked`: Indicates an Action that can be autonomously performed if an NPC with the Modifier is attacked. Actions are explained [Here][actionsandeffects].
- `OnDeath`: Indicates an Action that will be autonomously performed once the NPC with the Modifier dies. Actions are explained [Here][actionsandeffects].
- `ExtraDamage`: When calling `DealDamage` and successfully dealing damage, the NPC with the Modifier will include an extra attack. This attack never misses, can never critically hit, ignores `Target`'s `Defense` but does not ignore any possible Resistances. It has the following fields:
    - `Element`: The Extra Damage will be inflicted with the `Element` whose `ElementId` is equal to this value. Elements are explaned [here][elementsinfos].
    - `MinDamage`: The minimum Extra Damage dealt. Cannot be a negative number.
    - `MaxDamage`: The maximum Extra Damage dealt. Cannot be a negative number and cannot be lower than `MinDamage` - though they can be equal, and thus the Extra Damage would always be the same. Have both `MinDamage` and `MaxDamage` at 0 if you don't want any Extra Damage from the NPC Modifier.

[characters]: https://github.com/Shiigu/RogueCustoms/wiki/Characters
[elementinfos]: https://github.com/Shiigu/RogueCustoms/wiki/ElementInfos
[statinfos]: https://github.com/Shiigu/RogueCustoms/wiki/StatInfos