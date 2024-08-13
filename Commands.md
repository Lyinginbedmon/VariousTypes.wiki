The majority of content in this mod is accessible and modifiable via the **/vartypes** command.

# Usage

## Information
> /vartypes list [home/species/templates]

Returns a list of all available dimensions, species, or templates in the current datapack. Each listed species or template includes a tooltip showing its display name, any description, as well as its ID name. This is useful for interrogating datapacks during development.

> /vartypes @p get [species/templates/custom_abilities/custom_types/custom_home/power/home]

Returns the target entity's currently-applied module information, home dimension, or total power from its species and templates.

## Modification
> /vartypes @p apply nonlethal [amount]

Adds the given amount of [nonlethal damage](https://github.com/Lyinginbedmon/VariousTypes/wiki/Nonlethal-Damage) to the target, potentially afflicting them with fatigue.

> /vartypes @p apply custom_home [dimension ID name]

Changes the target entity's custom home dimension, overruling any home dimension from species and/or applied templates.

> /vartypes @p remove custom_home [optional: dimension ID name]

Clears the target entity's custom home dimension. If a dimension is specified, this only occurs if the target actually has a matching custom home dimension.

> /vartypes @p apply species [species ID name]

Changes the target entity's species to the given species.

> /vartypes @p remove species [optional: ID name]

If the target entity has a species, it will be removed. If an ID name was specified, this will only occur IF the target entity was that species. The ID name does not need to refer to a species that actually exists in the datapack.

> /vartypes @p apply template [template ID name] [optional: force]

Applies the given template to the target entity. If force is not set to true the template must be valid to applied to the target or the command will fail.

> /vartypes @p remove template [ID name or all]

Removes the given template from the target entity, if it has been applied to it. If 'all' was specified instead, removes every template from the target. The ID name does not need to refer to a template that actually exists in the datapack.

> /vartypes @p apply custom_types [type ID name or dummy type NBT]

Applies the given custom type to the target entity.

> /vartypes @p remove custom_types [type ID name or all]

Removes the given custom type from the target entity, or all custom types if 'all' was specified instead. Note that dummy types can be given unique IDs in their NBT data.

> /vartypes @p apply custom_abilities [ability ID name] [optional: ability NBT]

Adds the given custom ability to the target entity, with NBT data if specified. The NBT can contain one or both of the Display, or Memory sub-compounds as well as an optional Cooldown integer (measured in ticks, of which there are 20 per second).

For instance: specifying ability ID vartypes:night_vision with an NBT value of {Display:{Title:{text:"Darksight"}}, Memory:{IsActive:1b}, Cooldown:60} will provide an instance of the Night Vision ability named "Darksight", turned on, with a cooldown of 3 seconds between triggering.

> /vartypes @p remove custom_abilities [ability map name or all]

Removes any custom ability with the given map name, or all custom abilities if all was specified instead. Note that most abilities have the same map name as their ID name.

## Utility
> /vartypes @p create

Opens the character creation menu for the target player

> /vartypes @p reset

Reverts all changes to the target entity's character sheet, including the loss of all species and template settings. Under most circumstances, this leaves them as Human with no abilities.

> /vartypes @p randomize [optional: power]

Resets the target's character sheet and applies a random combination of available species and valid templates within the power level specified. If no power level is provided, the command uses the server config setting by default.