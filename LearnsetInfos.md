# LearnsetInfos

Learnsets indicate the set of `Scripts` Characters will be able to learn and forget as they level up. `Scripts` are a set of Actions that don't belong to an object, and can be called, learned and forgotten by demand. Actions are explained [Here][actionsandeffects].

Its fields are:
- `Id`: The Learnset's Id.
- `Entries`: This is an array of entries whose fields are:
    - `Level`: The Character's Level where this entry will apply. There can be multiple `Entries` for the same level.
    - `LearnedScriptId`: Indicates the `Id` of the `Script` that will be learned at this level. This field is mandatory.
    - `ForgotScriptId`: This field is optional. Indicates the `Id` of the `Script` that will be forgotten to learn the `Script` set in `LearnedScriptId`. If this `Script` isn't known, the other `Script` won't be learned.

[actionsandeffects]: https://github.com/Shiigu/RogueCustoms/wiki/Actions-and-Effects
