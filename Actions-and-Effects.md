# Actions and Effects

Most of the Dungeon's programmability comes from an object called an Action. Every Floor, Character, Item, Trap or Altered Status has a set of Actions that can be performed on certain circumnstances.

When an Action is performed, it always has the following parameters:
- `This`: Indicates the object the action is programmed to.
- `Source`: Indicates the object that called the action.
- `Target`: Indicates the object the action is directed to.

For example, if `Player` uses an item called `Scroll of Destruction` on an `Enemy`, the `OnAttackAction` will have the following parameters:
- `This`: Scroll of Destruction
- `Source`: Player
- `Target`: Enemy

Regardless of the name of the Action field, it has the following fields:
- `Id`: The Action's identifier. No two Actions on the same Entity should have the same Id. Used internally.
- `Name`: If it's part of an `OnAttackActions`, it is used to display the Action's name in the Console Client's Action screen. Used internally otherwise.
- `TargetTypes`: Indicates who can be targeted by the action. Currently supports `self` (the Character that calls the action), `Ally`, `Neutral` or `Enemy` (self-explanatory). It's an array, so it can target multiple types of Characters.
- `UseCondition`: Indicates the condition that will be checked before attempting to use the action. The Action can only be used if this returns `true`. An empty `UseCondition` means it can always be used. To know how it works, go [Here][effectConditions].
- `MinimumRange`: Indicates the minimum distance between the Action's `Source` and the `Target`. As a reference, Melee Range indicates a Range of 1.
- `MaximumRange`: Indicates the maximum distance between the Action's `Source` and the `Target`. As a reference, Melee Range indicates a Range of 1. Both `MinimumRange` and `MaximumRange` can be the same (indicating the Action can only be performed at only one distance), but `MaximumRange` cannot be lower than `MinimumRange`.
- `StartingCooldown`: When the Character/Item/Trap/Status is Generated, the Action will have an initial cooldown and cannot be used as soon as possible.
- `CooldownBetweenUses`: Minimum amount of turns between each time the Action is performed. If 0 or 1, the Action effectively has no cooldown whatsoever.
- `MaximumUses`: The maximum amount of uses until the Action becomes permanently unusable. If 0, the Action can be used as many times as possible.
- `MPCost`: The minimum `MP` the Character must have to be able to perform the Action. If `MPCost` is higher than 0, a Character whose `UsesMP` is `false` will NEVER be able to perform the Action.
- `FinishesTurnWhenUsed`: If `true`, the Character's turn will be finished when they perform this Action. Several types of Actions have this value fixed to `true` in the Dungeon Editor.
- `School`: Contains the `Id` of the Action School, AKA category, this Action belongs to. Action Schools are explained [Here][actionschoolinfos]
- `Effect`: Represents the first function that will be called when the Action is executed. Effects are explained [Here][effects].

[effects]: https://github.com/Shiigu/RogueCustoms/wiki/Effect
[effectConditions]: https://github.com/Shiigu/RogueCustoms/wiki/Effect-Parameters#boolean-expression
[actionschoolinfos]: https://github.com/Shiigu/RogueCustoms/wiki/ActionSchoolInfos