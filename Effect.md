# Effect

The Effect represents the function itself. Once the Character or the NPC picks an Action, the list of Effects in the `Effect` field will be called.

Its fields are:
- `EffectName`: This is the name of the function that will be executed when the Effect is called. The current list of functions can be found on the sidebar.
- `Params`: A set of arrays of `ParamName` and `Value` that the function needs to execute. `Value` can use fields from the `This`, `Source` and `Target` objects from the Action. It's case-insensitive. Mathematical formulas can be used in `Value`.
- `Then`: The Effect that will be called regardless of the outcome of the current Effect.
- `OnSuccess`: The Effect that will be called if the current Effect reports a success by returning `true` (e.g. if an attack hits).
- `OnFailure`: The Effect that will be called if the current Effect reports a failure by returning `false` (e.g. if an attack misses or deals no damage).

You can chain as many Effects as you want thanks to the `Then`, `OnSuccess` and `OnFailure` fields. If you want the chain to end in either of them, set the value to `null`.

**NOTE:** If there's both a `Then` and an `OnSuccess`/`OnFailure` in the same Effect, the latter will be ignored, and `Then` will be called instead.