The majority of content in this mod is accessible and modifiable via the **/vartypes** command.

# Usage

## Information
> /vartypes list [home/species/templates]

Returns a list of all available dimensions, species, or templates in the current datapack. Each listed species or template includes a tooltip showing its display name, any description, as well as its ID name. This is useful for interrogating datapacks during development.

> /vartypes @p get [species/templates]

Returns the target entity's current species or a list of templates currently applied to it.

> /vartypes @p get home

Returns the target's current home dimension, as well as whether it is a custom value.

> /vartypes @p get power

Returns the target entity's current total power according to species and applied templates.

## Modification
> /vartypes @p apply home [dimension ID name]

Changes the target entity's custom home dimension, overruling any home dimension from species and/or applied templates.

> /vartypes @p remove home [optional: dimension ID name]

Clears the target entity's custom home dimension. If a dimension is specified, this only occurs if the target actually has a matching custom home dimension.

> /vartypes @p apply species [species ID name]

Changes the target entity's species to the given species.

> /vartypes @p remove species [optional: ID name]

If the target entity has a species, it will be removed. If an ID name was specified, this will only occur IF the target entity was that species. The ID name does not need to refer to a species that actually exists in the datapack.

> /vartypes @p apply template [template ID name] [optional: force]

Applies the given template to the target entity. If force is not set to true the template must be valid to applied to the target or the command will fail.

> /vartypes @p remove template [optional: ID name or all]

Removes the given template from the target entity, if it has been applied to it. If 'all' was specified instead, removes every template from the target. The ID name does not need to refer to a template that actually exists in the datapack.

## Utility
> /vartypes @p reset

Reverts all changes to the target entity's character sheet, including the loss of all species and template settings. Under most circumstances, this leaves them as Human with no abilities.

> /vartypes @p randomize [optional: power]

Resets the target's character sheet and applies a random combination of available species and valid templates within the power level specified. If no power level is provided, the command uses the server config setting by default.