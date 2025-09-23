# While

**Description**:

A condition will be evaluated, akin to an "if" function. If it's true, it will start a control block. When the current Control Block runs out of Actions, it will return to this Action and evaluate again.

**Required Parameters**: 
- `Condition`: The Boolean Expression that will be evaluated.

**Optional Parameters**: None

**Result**:

Returns `true` (Success) if the condition returned `true`, and it will begin a Control Block. Returns `false`, and ends the existing Control Block (if there's any), otherwise.