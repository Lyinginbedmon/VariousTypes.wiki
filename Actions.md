Actions are discrete components of standard gameplay that players are likely extremely familiar with already, but which can be modified by [types](https://github.com/Lyinginbedmon/VariousTypes/wiki/Creature-Types) and [abilities](https://github.com/Lyinginbedmon/VariousTypes/wiki/Abilities). These are distinct from general abilities in that they are present, either in an active or inactive form, in all characters.

## Eating

A player that does not have the eating action is immune to starvation damage, but must still eat food to enable health regeneration or sprinting.

## Sleeping

A player that does not have the sleeping action cannot sleep in a bed to skip the night. They can still use beds to set their respawn point and, in multiplayer gameplay, are considered to already be fully asleep for the sake of counting how many players are in bed. Additionally, they do not cause phantoms to spawn.

## Breathing

A player that does not have the breathing action cannot drown due to lack of air, though they can still "suffocate" when encased in solid blocks such as from falling sand. Additionally, players that *do* have the breathing action are given a specific set of gases/fluids (such as water) within which they can breathe. If somehow no options are provided, the character sheet will include air as an implicit default value.

## Natural health regeneration

A player that does not have the regenerate action cannot regain health passively due to food saturation, but may still restore their health using healing potions, golden apples, and other effects. This effect is otherwise identical to the naturalRegeneration gamerule, but is applied on a per-player basis.