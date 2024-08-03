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
* ## [Passive abilities](https://github.com/Lyinginbedmon/VariousTypes/wiki/Passive-Abilities)
* ## [Toggled abilities](https://github.com/Lyinginbedmon/VariousTypes/wiki/Toggled-Abilities)
* ## [Activated abilities](https://github.com/Lyinginbedmon/VariousTypes/wiki/Activated-Abilities)