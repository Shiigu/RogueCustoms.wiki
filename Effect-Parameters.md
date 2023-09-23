Each function (here called `Effect`) has a group of parameters of various types.

Depending on their importance to the effect, parameters can be:
 - Required: These are marked with an `*` in the Dungeon Editor. The Effect cannot work without a value on them.
 - Part of a required group: These are marked with an `^` in the Dungeon Editor. Individually, these parameters are optional, but at least ONE of the parameters marked with an `A` needs a value for the Effect to work.
 - Optional: These don't have any markings in the Dungeon Editor. The Effect can work even if they don't have a value.

# Parameter Types

## Entity

Represents a possible entity that can be targeted. It shows up as a ComboBox in the Dungeon Editor.

It can have three values:
 - `This`: It represents the object the Effect is programmed to.
 - `Source`: It represents the object that is calling the Effect.
 - `Target`: It represents the object the Effect is being called towards.

For example, if `Player` uses an item called `Scroll of Destruction` on an `Enemy`, the Effect will have the following parameters:
- `This`: Scroll of Destruction
- `Source`: Player
- `Target`: Enemy

Depending on the Effect, one or more of these values might not be available to use in the Dungeon Editor. For example, the `Attacker` in a `DealDamage` Effect can never be `This`. Manually setting a normally-unavailable value can cause unexpected behaviours to happen.

## Formula

It represents an expression to calculate. It shows up as a TextBox in the Dungeon Editor.

There are two possible formulas:
- Dice Notation: Values can take the form of the Dice Notation used in the Dungeons&Dragons franchise. Rogue Customs uses the D20Tek library to evaluate these values. You can find more information [here][D20Tek].
- Mathematical Expression: Rogue Customs uses the MathEval library to evaluate mathematical expressions. You can find more information [here][MathEval].

For either case, formulas can include dynamic parameters, which are obtained directly from the objects involved in the current Effect Call:
- `{this.[FIELD]}`, `{source.[FIELD]}` and `{target.[FIELD]}` can return fields from any of the objects the Action is tied to:
    - For Characters:
        - `{[CHARACTER].Weapon}`: Returns the Character's Weapon.
        - `{[CHARACTER].Armor}`: Returns the Character's Armor.
        - `{[CHARACTER].HP}`: Returns the Character's HP.
        - `{[CHARACTER].MaxHP}`: Returns the Character's Max HP.
        - `{[CHARACTER].Attack}`: Returns the Character's Attack.
        - `{[CHARACTER].Damage}`: Returns the Character's Damage. This in itself can be a Dice Notation expression.
        - `{[CHARACTER].Defense}`: Returns the Character's Defense.
        - `{[CHARACTER].Mitigation}`: Returns the Character's Mitigation.
        - `{[CHARACTER].Movement}`: Returns the Character's Movement.
        - `{[CHARACTER].HPRegeneration}`: Returns the Character's HPRegeneration.
        - `{[CHARACTER].ExperiencePayout}`: Returns the Character's Experience Payout (after formula calculation).
    - For Items and Traps:
        - `{[ITEM].Owner}`: Returns the Name of the Item's current owner. Can be used to obtain the name of who's currently using an Item they have in the inventory, for example.
        - `{[ITEM].Power}`: Returns the Item's Power.
    - For Altered Statuses:
        - `{[ALTERED STATUS].TurnLength}`: Returns how many turns the Altered Status lasts.
        - `{[ALTERED STATUS].Power}`: Returns the Altered Status's Power.

For example, assuming a Character `Source` has an `Attack` stat of 3, an expression of `({source.Attack} * 2)d6` will be converted into `6d6`.

## Odds

It represents the chances for something to happen. It shows up as a NumericUpDown in the Dungeon Editor, with a possible value between 1 and 100.

## Boolean

It represents a TRUE/FALSE value. It shows up as a CheckBox in the Dungeon Editor.

## Character

It represents a single IBM437 character. It shows up as a combination of a Label and a Button (that opens a Character Map-esque form to pick a Character) in the Dungeon Editor.

## Color

It represents a color in the `Red,Green,Blue,Alpha` format. It shows up as a combination of a TextBox and a Button (that opens a Color Selection form) in the Dungeon Editor.

## Text

It represents a simple string. It shows up as a TextBox in the Dungeon Editor.

There are four special values a Text parameter can have:
 - The name of a Locale: If the entirety of the Text field matches with the Key of a Locale, the game will automatically replace the parameter value with the Value of said Locale. Said Locale can also make use of any of the following parameters.
 - `{this}`: The game replaces it with the name of the object that takes the role of `This` in this function call.
 - `{source}`: The game replaces it with the name of the object that takes the role of `Source` in this function call.
 - `{target}`: The game replaces it with the name of the object that takes the role of `Target` in this function call.

## Altered Status

It shows up as a ComboBox in the Dungeon Editor, and contains a list with the Ids of all Altered Statuses programmed in the Dungeon. If the currently-edited Action belongs to an Altered Status, its own Id will be absent from the list (to avoid infinite loops).

## Number

It represents any number, but it's generally used to represent the duration of an effect in terms of Turns. It shows up as a NumericUpDown in the Dungeon Editor.

When it represents durations, a negative value means the effect will not wear out on its own. A value of 0 would make the effect disappear as soon as it shows up.

[D20Tek]: https://dev.azure.com/d20Tek/Libraries/_git/dicenotation?path=/docs/DiceNotationExamples.md&_a=preview
[MathEval]: https://matheval.org/math-expression-eval-for-c-sharp/#op-constants-funcs