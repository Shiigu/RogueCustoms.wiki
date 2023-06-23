# FactionInfos

This indicates all the factions that are fighting in the dungeon. Every Character, has to belong to one faction.

Factions matter most when it comes to AI behaviour and action targeting.

Factions can interact with each other in the following way:
- **Allied**: Allied AIs will not attack each other. Attacking an Allied AI will not cause them to retaliate.
- **Neutral**: Neutral AIs will not attack anyone unless they are attacked, which will cause them to retaliate against their attacker.
- **Enemy**: Enemy AIs will chase after any enemy they can see.

Its fields are:
- `Id`: The faction's Id.
- `Name`: The faction's name. Currently unused in the Console Client. Can be the name of a Key in the `Locales` Key-Pair section.
- `Description`: Currently unused in the Console Client. Can be the name of a Key in the `Locales` Key-Pair section.
- `AlliedWith`: An array of Ids of the Factions this is allied with.
- `NeutralWith`: An array of Ids of the Factions this is neutral with.
- `EnemyWith`: An array of Ids of the Factions this is enemies with.