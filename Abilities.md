Abilities are the primary means by which gameplay is altered by Various Types. They can originate from creature types, species, templates, or custom abilities. They are then organised inside of the abilities and actionables character sheet elements, where they are then applied appropriately to the player.

# Structure
Each instance of an ability can be given customised lore information, such as a name or description, but each contains the following information as part of its structure:
## Category
Every ability is contained within one of three categories: Offense, Defense, or Utility. This controls what page of the displays they are listed under and what icon they display when stored in a favourite ability slot. Offense is represented by a sword, Defense by a shield, and Utility by a potion bottle.
## Type
Abilities can be either passive, activated, or toggled. Passive abilities represent the greatest majority of all abilities and are active at all times without any involvement from the owner, whereas activated or toggled abilities must be triggered via the ability menu or favourite ability slots. Activated abilities usually provide an instantaneous effect, such as a status effect, whereas toggled abilities are turned on or off when triggered for longer-lasting functionality.
## ID name
Abilities are registered in the code with a specific unique registry ID name, which identifies what ability they are when stored in JSON or NBT data regardless their map name or the contents of their memory. In most contexts, entire abilities can be specified solely by their ID name, without having to specify any other information, though this leaves them only with their stock values.
## Map name
In order to prevent duplicates of the same ability (such as two copies of Mending in the same character sheet), all abilities in a given entity are stored in a map (essentially a bunch of labelled drawers wherein each label is unique and each drawer holds only one instance of an ability) according to their map name. For most abilities, their map name is identical to their ID name, but for some abilities this name can be changed based on the contents of their memory.
## Memory
Each instance of an ability has an NBT compound that stores information for its function long-term. This is usually only relevant for non-passive abilities, which use it to store whether they are active and other operating variables, but is also used by some abilities to control their map name and function (such as damage resistance abilities).
# Available abilities
Note that as this mod is still very much in alpha, abilities may exist ingame that are not listed here. The abilities listed here are however the ones that have been fully implemented.
## Passive abilities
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
### Mithraditic
Prevents the player from being affected by any status effect with the vartypes:poison status effect tag, which by default includes Poison and Nausea (which also eliminates portal swirl when using a Nether Portal). Named after Mithridates IV Eupator of Pontus (135-63 BC), who is famously said to have accrued immunity to all poisons by ingesting small doses of them over long periods of time.
### Suffocate in [fluid]
If the player can breathe, denies breathing in the assigned fluid. Usually only applied by creature types and not displayed in lists, as its effect is aggregated in the breathing action display instead.
### Sunburn
Causes the player to burst into flame whenever they are exposed to direct sunlight, identically to zombies and skeletons.
## Toggled abilities
All toggled abilities have the IsActive boolean value in their memory which determines if they are currently turned on or off. By default, they are turned off.
### Climb
When active, this ability allows the player to treat any solid vertical surface as though it had a ladder on it, enabling them to easily scale almost any wall. It also enables them to stay in place in such conditions by sneaking, as normal for ladders.
### Night Vision
When active, the player is treated as though they always have one minute of the Night Vision status effect. This effect is not actually applied and so does not register in the player's status effect display, but does appropriately affect client-side light rendering, enabling them to see clearly in the dark.
## Activated abilities
### Run Command
When triggered, runs a command stored as a string in its memory (as the Command string). If one is not specified, instead plays the zombie curing sound effect. This ability is not intended to be used verbatim, but to be given bespoke commands and display information by datapack authors to create custom activated abilities. Identically to the Dummy ability, it can also be given a custom MapName to further facilitate this usage.
### Swim
When swimming, triggering this ability gives the player 3 seconds of the Dolphin's Grace status effect, providing them with a burst of speed. By default, this ability has a 5 second cooldown. Assuming normal movement speeds and without any Depth Strider enchantments, this improves swimming speed to 9.8 m/s versus the standard max swimming speed of 2.2 m/s. In practical terms, this means a player with this ability could swim 100 blocks in 15 seconds (assuming optimal usage) compared to a player without it swimming the same distance in 46 seconds. It has no effect on the breathability of water, however.