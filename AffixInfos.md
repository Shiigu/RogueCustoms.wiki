# Affixes

Affixes are traits that get added to Items. For any Item, the amount of Affixes they can have depends on their Quality Level. Quality Levels are explained [Here][qualitylevelinfos].

It has the following fields:
- `Id`: The Affix's Id.
- `Name`: The Affix Name. Can be the name of a Key in the `Locales` Key-Pair section. If it includes `{baseName}` it will add the Item's name to its own when applying the Affix.
- `AffixType`: Either `Prefix` or `Suffix`. Treat an Affix as a Prefix or a Suffix from how it would modify the name if English. For example, an Affix whose name is `Grand {baseName}` is a Prefix, while one named `{baseName} of Alacrity` is a Suffix.
- `MinimumItemLevel`: Items whose `Level` is lower than this field value can never spawn with this Affix.
- `RequiredPlayerLevel`: Indicates the minimum `Level` the Player needs to either equip the Item with this Affix, or to make use of its effects (if it's not Equippable). If higher than Item's own `RequiredPlayerLevel`, the latter will be ignored.
- `ItemValueModifierPercentage`: Items with this Affix will have their `Value` increased via a percentage of them indicated by this field. Cannot be a negative number.
- `AffectedItemTypes`: Items whose `ItemType` is contained here can spawn with this Affix. Item Types are explaned [here][itemtypeinfos].
- `StatModifiers`: It's a list of Key-Value pairs, where the Key is a `Character`'s Stat and the `Value` is how much it gets modified. If the `ItemType` is Equippable, the `Character`'s respective Stats will be modified when it's Equipped. If `ItemType` is **NOT** Equippable, it will apply as long as the `Item` is in the Inventory. These effects are passive, and cannot be removed by a `CleanseStatAlteration` or `CleanseStatAlterations` Effect. Stats are explaned [here][statinfos].
- `OnTurnStart`: Indicates an Action that the Item with the Affix can autonomously perform, if equipped by a Character, at the start of a turn. Actions are explained [Here][actionsandeffects].
- `OnAttack`: Indicates an Action that can be performed when targeting with the Item with the Affix. If it's an Equippable item, they will be available for the Character that has it Equipped. If `ItemType` is **NOT** Equippable, they will be available for the Character that has it in the Inventory. Actions are explained [Here][actionsandeffects].
- `OnAttacked`: Indicates an Action that can be autonomously performed if a Character Equipping the Item with the Affix is attacked. Actions are explained [Here][actionsandeffects].
- `ExtraDamage`: When calling `DealDamage` and successfully dealing damage, Items with this Affix will include an extra attack. This attack never misses, can never critically hit, ignores `Target`'s `Defense` but does not ignore any possible Resistances. It has the following fields:
    - `Element`: The Extra Damage will be inflicted with the `Element` whose `ElementId` is equal to this value. Elements are explaned [here][elementsinfos].
    - `MinDamage`: The minimum Extra Damage dealt. Cannot be a negative number.
    - `MaxDamage`: The maximum Extra Damage dealt. Cannot be a negative number and cannot be lower than `MinDamage` - though they can be equal, and thus the Extra Damage would always be the same. Have both `MinDamage` and `MaxDamage` at 0 if you don't want any Extra Damage from the Affix.

[itemtypeinfos]: https://github.com/Shiigu/RogueCustoms/wiki/ItemTypeInfos
[qualitylevelinfos]: https://github.com/Shiigu/RogueCustoms/wiki/QualityLevelInfos
[elementinfos]: https://github.com/Shiigu/RogueCustoms/wiki/ElementInfos
[statinfos]: https://github.com/Shiigu/RogueCustoms/wiki/StatInfos