# Effect

The Effect represents the function itself. Once the Character or the NPC picks an Action, the list of Effects in the `Effect` field will be called.

Its fields are:
- `EffectName`: This is the name of the function that will be executed when the Effect is called. The current list of functions will be shown later.
- `Params`: A set of arrays of `ParamName` and `Value` that the function needs to execute. `Value` can use fields from the `This`, `Source` and `Target` objects from the Action. It's case-insensitive. Mathematical formulas can be used in `Value`.
- `Then`: The Effect that will be called regardless of the outcome of the current Effect.
- `OnSuccess`: The Effect that will be called if the current Effect reports a success by returning `true` (e.g. if an attack hits).
- `OnFailure`: The Effect that will be called if the current Effect reports a failure by returning `false` (e.g. if an attack misses or deals no damage).

You can chain as many Effects as you want thanks to the `Then`, `OnSuccess` and `OnFailure` fields. If you want the chain to end in either of them, set the value to `null`.

**NOTE:** `OnSuccess` and `OnFailure` must be together. You can't have one without the other.
**NOTE:** If there's both a `Then` and an `OnSuccess`/`OnFailure` in the same Effect, the latter will be ignored, and `Then` will be called instead.

The dynamic parameters that can be used for an Effect are as follows:
- `{this}`, `{source}` and `{target}` return the object's Name.
- `{this.[FIELD]}`, `{source.[FIELD]}` and `{target.[FIELD]}` can return fields from any of the objects the Action is tied to:
    - For Characters:
        - `{[CHARACTER].Weapon}`: Returns the Character's Weapon.
        - `{[CHARACTER].Armor}`: Returns the Character's Armor.
        - `{[CHARACTER].HP}`: Returns the Character's HP.
        - `{[CHARACTER].MaxHP}`: Returns the Character's Max HP.
        - `{[CHARACTER].Attack}`: Returns the Character's Atack.
        - `{[CHARACTER].Damage}`: Returns the Character's Damage.
        - `{[CHARACTER].Defense}`: Returns the Character's Defense.
        - `{[CHARACTER].Mitigation}`: Returns the Character's Mitigation.
        - `{[CHARACTER].Movement}`: Returns the Character's Movement.
        - `{[CHARACTER].HPRegeneration}`: Returns the Character's HPRegeneration.
        - `{[CHARACTER].ExperiencePayout}`: Returns the Character's Experience Payout (after formula calculation).
    - For Items and Traps:
        - `{[ITEM].Owner}`: Returns the Name of the Item's current owner. Can be used to obtain the name of who's currently using an Item they have in the inventory, for example.
        - `{[ITEM].Power}`: Returns the Item's Power.
    - For Altered Statuses:
        - `{[ITEM].TurnLength}`: Returns how many turns the Altered Status lasts.
        - `{[ITEM].Power}`: Returns the Altered Status's Power.

These parameters can be used in any `Value` for any Effect, as long as it's of a compatible type.