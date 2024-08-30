Passive abilities are always active and cannot be interacted with by the player. They represent the majority of [abilities](https://github.com/Lyinginbedmon/VariousTypes/wiki/Abilities) and are listed on the character sheet screen, but not the ability menu.

### Amphibious
If the ability to breathe air was denied by any other ability, re-enables it. This is primarily used to allow otherwise water-breathing players to breathe on dry land.
### Breathe in [fluid]
If the player can breathe, adds the assigned fluid to their list of breathable fluids. Usually only applied by creature types and not displayed in lists, as its effect is aggregated in the breathing action display instead.
### Deep Breath
Doubles the capacity of the player's air meter. Note that this does not change how many bubbles are displayed, so it may be difficult to notice in isolation, but the bubbles do take twice as long to recede compared to those without this ability.
### Dummy
This ability does nothing, but can be given a custom map name (in their memory as the MapName string value) as well as custom display information as normal. It is therefore very similar to the dummy subtype and is intended to be used for much the same purpose, namely flavour and decoration.
### Flameproof
This ability reduces incoming damage with the `#minecraft:is_fire` tag by 50%. The amount and what damage tags are affected is configurable.
### Fly
Players with this ability do not need an Elytra to glide as long as they have at least 6 points of hunger (3 drumsticks). Additionally, whilst flying they can hold the forward movement key to propel themselves at the cost of hunger.
### Gelatinous
This ability makes players translucent and tinted slightly green (configurable), with the added benefit of 15% damage reduction from `#vartypes:physical` sources.
### Goldheart
Piglins treat any player with this ability as though they were constantly wearing full gold armour, regardless of their actual equipment.
### Health Bonus/Penalty
This ability affects the player's maximum health, increasing or decreasing it accordingly. By default, it provides +3 max health (1-1/2 hearts)
### Herbivore
This ability has an internal allow and deny list of item tags, preventing players from eating items if they do not properly meet the conditions of those lists. By default, it enables players to eat any `#vartypes:vegetarian` food but prevents them from eating any `#minecraft:fishes` or `#minecraft:meats` items. When configuring, one of the two lists can be left blank if necessary.
### Indomitable
Players with this ability have a solid hitbox and cannot be nudged around by others trying to move through them (they are still subject to knockback from attacks). This also applies to any entities that stand on top of the player, making them somewhat similar to walking shulkers.
### Intangible
This ability renders the player able to pass through almost any block, without taking suffocation damage whilst inside of one, as well as descending through blocks if they sneak. Additionally, instead of their vision being completely obscured whilst inside a wall, they instead see through the world to a limited short distance as though they had the Blindness status effect. Players with this ability cannot pass through any block with the `#minecraft:wither_immune` tag or the `#vartypes:unphaseable` tag.
### Invisibility
Causes the player to be invisible, as the status effect, at all times. Does not actually apply the status effect, so it does not register with the status effect list in the inventory screen. This only spoofs having the status effect, it does not cause armour or held items to also be invisible.
### Mending
Similar to Amphibious, provides the player with the ability to regenerate health naturally, in the event that any other ability denied it.
### Mindless
Experience orbs are not attracted to nor can they be picked up by Mindless players. Mindless players also cannot open any menu with the `#vartypes:crafting_menu` tag. This essentially prevents such a player from conducting any form of crafting or enchanting by themselves, necessitating either outside assistance or substantial exploration for loot. Of note is that despite these limitations, they are still able to trade with piglins and villagers as normal, as the former does not use a menu and the latter is not included in the tag by default.
### Mithraditic
Prevents the player from being affected by any status effect with the `#vartypes:poison` status effect tag, which by default includes Poison and Nausea (which also eliminates portal swirl when using a Nether Portal). Named after Mithridates IV Eupator of Pontus (135-63 BC), who is famously said to have accrued immunity to all poisons by ingesting small doses of them over long periods of time. Whilst it only affects status effects with the native poison tag by default, it can be configured with NBT to affect one or more other status effect tags.
### Natural Armour
This ability grants the player a certain amount of armour in addition to that provided by their equipment state. By default, it provides +3 armour.
### Omniscient
Very similar to Mindless, players with Omniscient cannot accrue experience from orbs. In exchange however, they are treated as having 9999 levels at all times.
### Pariah
This ability causes certain types of entity to automatically be hostile to the player on sight. The exact type or types of entity affected are listed in its description.
### Regeneration
This ability functions very similarly to Fast Healing, but additionally converts any incoming damage not within the `#minecraft:is_fire` tag into [nonlethal damage](https://github.com/Lyinginbedmon/VariousTypes/wiki/Nonlethal-Damage). This effectively renders the owner largely unkillable otherwise, though certainly far from invulnerable.
### Suffocate in [fluid]
If the player can breathe, denies breathing in the assigned fluid. Usually only applied by creature types and not displayed in lists, as its effect is aggregated in the breathing action display instead.
### Sunburn
Causes the player to burst into flame whenever they are exposed to direct sunlight, identically to zombies and skeletons.
### Waterstrider
This ability allows the player to treat the top-most fluid source block as solid for the purpose of collision (whilst they are not sneaking or swimming), allowing them to walk over it without impediment. By default this affects any fluid with the `#minecraft:water` tag but can be made to apply to one or more other fluid tags by reconfiguring its NBT data. As a reminder: any block that does not contain a fluid of any kind is treated as containing `#vartypes:air`, potentially allowing this ability to enable a player to walk on the top of the world.
### Webweaver
This ability prevents the player from being slowed down by contact with blocks in the `#vartypes:webs` tag.