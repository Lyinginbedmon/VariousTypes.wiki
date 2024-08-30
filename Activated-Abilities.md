> See also: [Toggled Abilities](https://github.com/Lyinginbedmon/VariousTypes/wiki/Toggled-Abilities)

Activated [abilities](https://github.com/Lyinginbedmon/VariousTypes/wiki/Abilities) produce effects when triggered, either via the ability menu or through the use of a favourited ability keybinding. They typically only produce effects when triggered, but some effects may be long-lasting. All activated abilities have a cooldown that determines how frequently they can be activated, which can also be customised per-instance. Players also have a general ability cooldown to reduce incidence of spamming which may otherwise result in unintended interactions, which is hard-coded at 1/2 second.

### Bad Breath
When activated, this ability creates a lingering status effect cloud of Poison at the user's feet. This ability does not confer the user with immunity to the Poison, but there is a brief window for them to escape.
### Berserk
When activated, this ability becomes active for a period of 12 seconds. During that time, the player is given Strength II and Absorption IX, granting them +6 attack damage and 36 Absorption hearts (as normal for Absorption, these hearts are reduced first when taking damage and cannot be restored with healing). However, after 12 seconds, the player is afflicted with Weakness and Slowness for 15 seconds, and the ability then goes on cooldown for 5 minutes. The duration of the buff period and debuff period can be altered by changing the BuffTime and DebuffTime integers in its memory.
### Fireball
When triggered, this ability shoots either a Blaze or Ghast fireball (configurable).
### Fleeced
This ability trades 3 hunger for 1 White Wool. It can be configured to offer different costs for different items, and is remappable.
### Quake
This ability can only be activated whilst the user is actively falling. Once activated, it then produces a shockwave when they land proportional to their falling distance.
### Ribshot
When triggered, this ability fires an arrow in the direction you are looking, similar to the attack of a Skeleton.
### Run Command
When triggered, runs a command stored as a string in its memory (as the Command string). If one is not specified, instead plays the zombie curing sound effect. This ability is not intended to be used verbatim, but to be given bespoke commands and display information by datapack authors to create custom activated abilities. Identically to the Dummy ability, it can also be given a custom MapName to further facilitate this usage.
### Swim
When swimming, triggering this ability gives the player 3 seconds of the Dolphin's Grace status effect, providing them with a burst of speed. By default, this ability has a 5 second cooldown. Assuming normal movement speeds and without any Depth Strider enchantments, this improves swimming speed to 9.8 m/s versus the standard max swimming speed of 2.2 m/s. In practical terms, this means a player with this ability could swim 100 blocks in 15 seconds (assuming optimal usage) compared to a player without it swimming the same distance in 46 seconds. It has no effect on the breathability of water, however.
### Teleport
This ability provides the player with a 16-block line-of-sight capacity for self-teleportation. Additionally, the ability will endeavour to ensure that the player does not arrive partially or wholly embedded inside blocks, though its range for finding a safe landing position is limited to only a 3x3x3 area from the target position. The ability cannot teleport the player into midair unless aiming at a block above the ground.
### Thunderstep
When it is storming, this ability allows the owner to teleport between their current position on the surface to another visible surface position between 32 and 128 blocks away. When doing so, a lightning bolt is spawned at the origin and destination points. This ability also makes the owner implicitly immune to lightning damage and grants them 5 seconds of Fire Resistance upon teleporting.