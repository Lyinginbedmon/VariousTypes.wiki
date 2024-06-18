The character sheet is the full dataset that describes a character. It displays their [creature types](https://github.com/Lyinginbedmon/VariousTypes/wiki/Creature-Types), [species](https://github.com/Lyinginbedmon/VariousTypes/wiki/Species), applied [templates](https://github.com/Lyinginbedmon/VariousTypes/wiki/Templates), and a full description of all of their abilities.

A character's creature types and abilities are determined as the aggregate of the following sequence.
* First, all creature types are applied from their species and the abilities resulting from them are collected together.
* Then, their species determines any additional abilities, overriding any duplicates they may have as a result.
* Next, any templates they have are applied in chronological order, altering creature types and abilities in the same manner.
* Lastly, any custom creature types or abilities set by commands overrule all preceding factors (which is to say, if a command sets you to be a Fey, you are always a Fey regardless of your other properties).

If a creature has an ability from one source that is also provided by a later source, only the later source is kept, excepting if both abilities have distinct map names. For example, two instances of Fire Resistance do not stack and only the latest one is used, but both an instance of Fire Resistance and Magic Resistance are retained because they have different map names despite being the same root ability (damage resistance).