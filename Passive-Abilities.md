Passive abilities are always active and cannot be interacted with by the player. They represent the majority of abilities and are listed on the character sheet screen, but not the ability menu.

### Amphibious
If the ability to breathe air was denied by any other ability, re-enables it. This is primarily used to allow otherwise water-breathing players to breathe on dry land.
### Breathe in [fluid]
If the player can breathe, adds the assigned fluid to their list of breathable fluids. Usually only applied by creature types and not displayed in lists, as its effect is aggregated in the breathing action display instead.
### Deep Breath
Doubles the capacity of the player's air meter. Note that this does not change how many bubbles are displayed, so it may be difficult to notice in isolation, but the bubbles do take twice as long to recede compared to those without this ability.
### Dummy
This ability does nothing, but can be given a custom map name (in their memory as the MapName string value) as well as custom display information as normal. It is therefore very similar to the dummy subtype and is intended to be used for much the same purpose, namely flavour and decoration.
### Invisibility
Causes the player to be invisible, as the status effect, at all times. Does not actually apply the status effect, so it does not register with the status effect list in the inventory screen. This only spoofs having the status effect, it does not cause armour or held items to also be invisible.
### Mending
Similar to Amphibious, provides the player with the ability to regenerate health naturally, in the event that any other ability denied it.
### Mindless
Experience orbs are not attracted to nor can they be picked up by Mindless players. Mindless players also cannot open any menu with the `#vartypes:crafting_menu` tag. This essentially prevents such a player from conducting any form of crafting or enchanting by themselves, necessitating either outside assistance or substantial exploration for loot. Of note is that despite these limitations, they are still able to trade with piglins and villagers as normal, as the former does not use a menu and the latter is not included in the tag by default.
### Mithraditic
Prevents the player from being affected by any status effect with the vartypes:poison status effect tag, which by default includes Poison and Nausea (which also eliminates portal swirl when using a Nether Portal). Named after Mithridates IV Eupator of Pontus (135-63 BC), who is famously said to have accrued immunity to all poisons by ingesting small doses of them over long periods of time.
### Suffocate in [fluid]
If the player can breathe, denies breathing in the assigned fluid. Usually only applied by creature types and not displayed in lists, as its effect is aggregated in the breathing action display instead.
### Sunburn
Causes the player to burst into flame whenever they are exposed to direct sunlight, identically to zombies and skeletons.