# CallScript

**Description**:

The Script whose Id is indicated will be executed, with the same `This`, `Source` and `Target` fields as this call.

**Required Parameters**: 
- `ScriptId`: The Id of the Script that will be executed.

**Optional Parameters**: None

**Result**:

Always returns `true` (Success), regardless of the Script's actual result.

Throws an error if there's no Script of this Id.