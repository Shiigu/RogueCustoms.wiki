Each function (here called `Effect`) has a group of parameters of various types.

Depending on their importance to the effect, parameters can be:
 - Required: These are marked with an `*` in the Dungeon Editor. The Effect cannot work without a value on them.
 - Optional: These don't have any markings in the Dungeon Editor. The Effect can work even if they don't have a value.

# Parameter Types

## Entity

Represents a possible entity that can be targeted. It shows up as a ComboBox in the Dungeon Editor.

It can have three values:
 - `This`: It represents the object the Effect is programmed to.
 - `Source`: It represents the object that is calling the Effect.
 - `Target`: It represents the object the Effect is being called towards.

For example, if `Player` uses an item called `Scroll of Destruction` on an `Enemy`, the Effect will have the following entities:
- `This`: Scroll of Destruction
- `Source`: Player
- `Target`: Enemy

Depending on the Effect, one or more of these values might not be available to use in the Dungeon Editor. For example, the `Attacker` in a `DealDamage` Effect can never be `This`. Manually setting a normally-unavailable value can cause unexpected behaviours to happen.

## Formula

It represents an expression to calculate. It shows up as a TextBox in the Dungeon Editor.

There are two possible formulas:
- Dice Notation: Values can take the form of the Dice Notation used in the Dungeons&Dragons franchise. Rogue Customs uses the D20Tek library to evaluate these values. You can find more information [here][D20Tek].
- Ranges: A expression of the type `[X;Y]` will be read by the game as wanting a random number no lower than `X`, and no higher than `Y`.
- Expression: Rogue Customs uses a wide assortment of Functions to calculate expressions. You can find more information [here][functions].

For either case, formulas can include dynamic parameters, which are obtained directly from the objects involved in the current Effect Call:
- `{this.[FIELD]}`, `{source.[FIELD]}`, `{target.[FIELD]}`, `{originalTarget.[FIELD]}` and `{player.[FIELD]}` can return fields from any of the objects the Action is tied to:
    - For any Entity:
        - `{[ENTITY].Id}`: Returns the Entity's unique internal Id. Every individual entity has a different Id, so this should be reserved to use for Flags whose value is unique to every individual Entity, even compared to others of the same Class.
        - `{[ENTITY].ClassId}`: Returns the Entity's Class Id. Useful for Actions that can only be used or cannot be used against certain enemies (for example, an otherwise-powerful item not being usable against a boss).
        - `{[ENTITY].Name}`: Returns the Entity's Name. Works exactly the same as using `{[ENTITY]}`.
    - For Characters:
        - `{[CHARACTER].Level}`: Returns the Character's Level.
        - `{[CHARACTER].Weapon}`: Returns the Character's Weapon.
        - `{[CHARACTER].Armor}`: Returns the Character's Armor.
        - `{[CHARACTER].HP}`: Returns the Character's HP.
        - `{[CHARACTER].MaxHP}`: Returns the Character's Max HP.
        - `{[CHARACTER].MP}`: Returns the Character's MP.
        - `{[CHARACTER].MaxMP}`: Returns the Character's Max MP.
        - `{[CHARACTER].Hunger}`: Returns the Character's Hunger.
        - `{[CHARACTER].MaxHunger}`: Returns the Character's Max Hunger.
        - `{[CHARACTER].Attack}`: Returns the Character's Attack.
        - `{[CHARACTER].Damage}`: Returns the Character's Damage.
        - `{[CHARACTER].Defense}`: Returns the Character's Defense.
        - `{[CHARACTER].Mitigation}`: Returns the Character's Mitigation.
        - `{[CHARACTER].Movement}`: Returns the Character's Movement.
        - `{[CHARACTER].HPRegeneration}`: Returns the Character's HP Regeneration.
        - `{[CHARACTER].MPRegeneration}`: Returns the Character's MP Regeneration.
        - `{[CHARACTER].Stat:StatId}`: Returns the Character's current value for the Stat whose Id is `StatId`. It's the only way to access Custom Stats, but can be used for all the aforementioned stats as well.
        - `{[CHARACTER].MaxStat:StatId}`: Returns the Character's maximum value for the Stat whose Id is `StatId`. It's the only way to access Custom Stats, but can be used for all the aforementioned stats as well. If the Stat does not have a maximum value, it will return the current value.
        - `{[CHARACTER].ExperiencePayout}`: Returns the Character's Experience Payout (after formula calculation).
        - `{[CHARACTER].CurrencyCarried}`: Returns how much Currency the Character is carrying.
    - For Items and Traps:
        - `{[ITEM].Owner}`: Returns the Name of the Item's current owner. Can be used to obtain the name of who's currently using an Item they have in the inventory, for example.
        - `{[ITEM].Power}`: Returns the Item's Power.
    - For Altered Statuses:
        - `{[ALTERED STATUS].TurnLength}`: Returns how many turns the Altered Status lasts.
        - `{[ALTERED STATUS].Power}`: Returns the Altered Status's Power.
- Flags are accessed with the expression `[FlagName]`. FlagName can include any of the prior elements, so something like `[Trait{this.Id}]` will give you a Flag that is different for every single Entity (e.g. `[Trait1]`, `[Trait3]`...). Flags can be of any type. It's important to have previously Created the Flag with the Create or Update Flag function first, or it will throw an error. 

***

**WARNING**: While Rogue Customs implements short-circuiting boolean expressions, you must be wary when trying to evaluate if a Flag exists before checking its value, because the parser will throw an error.

For example, if wanting to evaluate the condition `FlagExists(FlagName) && [FlagName] == "Value"` will make the Dungeon crash if `[FlagName]` does not exist. In this case, _first_ check if `FlagExists(FlagName)` and, if that's true, _then_ check for `[FlagName] == "Value"`, in two separate action calls.

***

For example, assuming a Character `Source` has an `Attack` stat of 3, an expression of `({source.Attack} * 2)d6` will be converted into `6d6`.

## Odds

It represents the chances for something to happen. It shows up as a NumericUpDown in the Dungeon Editor, with a possible value between 1 and 100.

## Boolean

It represents a TRUE/FALSE value. It shows up as a CheckBox in the Dungeon Editor.

## Character

It represents a single Extended ASCII character. It shows up as a combination of a Label and a Button (that opens a Character Map-esque form to pick a Character) in the Dungeon Editor.

## Color

It represents a color in the `Red,Green,Blue,Alpha` format. It shows up as a combination of a TextBox and a Button (that opens a Color Selection form) in the Dungeon Editor.

## Text

It represents a simple string. It shows up as a TextBox in the Dungeon Editor. It can make use of any of the parameters explained in the Formula section.

There are four special values a Text parameter can have:
 - The name of a Locale: If the entirety of the Text field matches with the Key of a Locale, the game will automatically replace the parameter value with the Value of said Locale. Said Locale can also make use of any of the following parameters.
 - `{this}`: The game replaces it with the name of the object that takes the role of `This` in this function call.
 - `{source}`: The game replaces it with the name of the object that takes the role of `Source` in this function call.
 - `{target}`: The game replaces it with the name of the object that takes the role of `Target` in this function call.
 - `{originalTarget}`: The game replaces it with the name of the object that takes the role of `OriginalTarget` in this function call.
 - `{player}`: The game replaces it with the name of the Player in this function call.

## Objects

It shows up as a ComboBox in the Dungeon Editor, and contains a list with the Ids of all the objects of this type (Tile Types, Elements, NPCs, Altered Statuses, Items, Scripts, Loot Tables...) programmed in the Dungeon.

Exclusive to Altered Statuses, if the currently-edited Action belongs to an Altered Status, its own Id will be absent from the list (to avoid infinite loops).

## Number

It represents any number, but it's generally used to represent the duration of an effect in terms of Turns. It shows up as a NumericUpDown in the Dungeon Editor.

When it represents durations, a negative value means the effect will not wear out on its own. A value of 0 would make the effect disappear as soon as it shows up.

## Boolean Expression

It works just like a Formula and can accept the same types of parameters, but expects an expression that will return either `true` or `false`. It shows up as a TextBox in the Dungeon Editor.

Rogue Customs uses the MathEval library to evaluate boolean expressions. You can find more information [here][MathEval].

## Key

Exclusive to the Create or Update Flag function. It looks and works like the Text field, but values that look like LocaleEntry keys won't be localized, and kept as-is.

## Table

Table parameters are the only ones that can have multiple copies of itself in a function call. Every row in the Table is stored in a `Cell1|Cell2|...|CellN|` format. It shows up as a DataGridView in the Dungeon Editor.

[D20Tek]: https://dev.azure.com/d20Tek/Libraries/_git/dicenotation?path=/docs/DiceNotationExamples.md&_a=preview
[MathEval]: https://github.com/matheval/expression-evaluator-c-sharp?tab=readme-ov-file
[functions]: https://github.com/Shiigu/RogueCustoms/wiki/Functions