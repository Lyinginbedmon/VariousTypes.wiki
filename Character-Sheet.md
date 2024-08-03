The character sheet is the full dataset that describes a character. It displays their [creature types](https://github.com/Lyinginbedmon/VariousTypes/wiki/Creature-Types), [species](https://github.com/Lyinginbedmon/VariousTypes/wiki/Species), applied [templates](https://github.com/Lyinginbedmon/VariousTypes/wiki/Templates), and a full description of all of their abilities.

A character's creature types and abilities are determined as the aggregate of the following sequence.
* First, all creature types are applied from their species and the abilities resulting from them are collected together.
* Then, their species determines any additional abilities, overriding any duplicates they may have as a result.
* Next, any templates they have are applied in chronological order, altering creature types and abilities in the same manner.
* Lastly, any custom creature types or abilities set by commands overrule all preceding factors (which is to say, if a command sets you to be a Fey, you are always a Fey regardless of your other properties).

If a creature has an ability from one source that is also provided by a later source, only the later source is kept, excepting if both abilities have distinct map names. For example, two instances of Fire Resistance do not stack and only the latest one is used, but both an instance of Fire Resistance and Magic Resistance are retained because they have different map names despite being the same root ability (damage resistance).

# Structure

Character sheets consist of a set of Elements and Modules. Elements describe discrete values of the entity, such as their available abilities, their creature types, and their home dimension. Modules are the things that affect one or more of those values, such a templates, a custom home dimension, or a set of custom abilities. During character sheet rebuilding, elements are calculated in an exacting sequence, so that one element whose contents might affect another (such as types to abilities) is always calculated before it.

Both are registry objects and can therefore be greatly expanded by other mods beyond what is natively provided with the mod, but described below are the base examples.

## Elements
* Home dimension, indicating where the entity is ostensibly from and which affects whether they have the Native or Othakin type
* [Types](https://github.com/Lyinginbedmon/VariousTypes/wiki/Creature-Types), which affect their abilities to some extent as well as what actions are available to them
* [Abilities](https://github.com/Lyinginbedmon/VariousTypes/wiki/Abilities), the special mechanical properties that they possess
* [Actionables](https://github.com/Lyinginbedmon/VariousTypes/wiki/Activated-Abilities), a subset of their abilities that consists entirely of activatable abilities like teleportation or seeing in the dark. These can be accessed via the ability menu or triggered via a favourited ability keybinding. This element also handles ability-usage cooldowns.
* Actions, basic foundational properties like whether the entity can breathe, eat, sleep, or recover health naturally
* * An entity that does not eat cannot take starvation damage, but still needs food to continue sprinting.
* * An entity that does not sleep cannot use a bed to skip the night, but does not cause phantoms to spawn and is implicitly considered to be sleeping when determining server sleep gamerules.
* * An entity that does not regenerate health naturally must instead find sources of Instant Health, Regeneration, and the like to recover health.
* * Lastly, an entity that does not breathe cannot drown (but can suffocate as normal if stuck inside solid blocks), whereas an entity that does breathe can only do so in specific fluids ("air" is treated as a fluid for this purpose). For convenience, Water Breathing allows a breathing creature to breathe in any fluid, making Turtle Shells precious commodities.

## Modules
* [Species](https://github.com/Lyinginbedmon/VariousTypes/wiki/Species), a singular datapack object chosen during character creation
* [Templates](https://github.com/Lyinginbedmon/VariousTypes/wiki/Templates), some quantity of datapack objects with specific preconditions and effects, most often chosen during character creation
* Custom Types, which are applied via commands and overrule whatever creature types the entity would otherwise have
* Custom Abilities, which are applied via commands
* Custom Home dimension, which is applied via commands and overrules whatever else the entity's home dimension would be