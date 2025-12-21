# GiveQuest

**Description**:

`Source` will try to give the Player a `Quest`.

**Required Parameters**:
- `QuestId`: The `Id` of the `Quest` to give.

**Optional Parameters**: None

**Result**:

The Player will receive an instance of the `Quest`, unless they had previously accepted a `Quest` with the same `Id` and is not set as repeatable.

Returns `true` (Success) if the `Quest` was successfully added to the Player's journal. Returns `false` (Failure) otherwise.