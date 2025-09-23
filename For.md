# For

**Description**:

Sets `CounterFlagKey` to `InitialValue` at first. If `CounterFlagKey` <= `EndValue`, it enters a Control Block. When the current Control Block runs out of Actions, it will modify `CounterFlagKey` by `Increment`, return to this Action and evaluate again.

**Required Parameters**: 
- `CounterFlagKey`: The Flag where the For counter will be stored.
- `InitialValue`: The initial counter value for `CounterFlagKey`.
- `EndValue`: The value for `CounterFlagKey` that makes the For loop end.
- `Increment`: The value for which `CounterFlagKey` is modified at the end of the Control Block.

**Optional Parameters**: None

**Result**:

Returns `true` (Success) if `CounterFlagKey` < `EndValue`, and it will begin a Control Block. Returns `false`, and ends the existing Control Block (if there's any), otherwise.