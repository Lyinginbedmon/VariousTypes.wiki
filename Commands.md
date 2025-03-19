The majority of content in this mod is accessible and modifiable via the **/vartypes** command.

# Usage

The /vartypes command is broken down into three primary sub-commands:
> /vartypes list

This sub-command is used for gathering information about the current datapack and game environment

> /vartypes [player]

This sub-command is used for retrieving or modifying information in the player's character sheet

> /vartypes test

This sub-command is used for determining if character sheet properties in one or more players meet certain criteria

## list
> /vartypes list [home/species/templates]

Returns a list of all available dimensions, species, or templates in the current datapack. Each listed species or template includes a tooltip showing its display name, any description, as well as its ID name. This is useful for interrogating datapacks during development.

> /vartypes @p get [species/templates/abilities/types/custom_abilities/custom_types/custom_home/custom_cosmetics/power/home/nonlethal]

Returns the current values of the player's character sheet in the given entry

## player

The player sub-command is further broken down into five main branches:

> /vartypes @p create

Opens the character creation menu for the target player

> /vartypes @p reset

Reverts all changes to the target entity's character sheet, including the loss of all species and template settings. Under most circumstances, this leaves them as Human with no abilities.

> /vartypes @p randomize [optional: power]

Resets the target's character sheet and applies a random combination of available species and valid templates within the power level specified. If no power level is provided, the command uses the server config setting by default.

> /vartypes @p get [species/templates/abilities etc.]

Returns the current values of the player's character sheet in the given entry

> /vartypes @p edit [species/templates/abilities etc.] [apply/remove] [...]

Alters the information in the given section of the player's character sheet, effecting an immediate change where necessary. For example, to give the player a Fly custom ability with light blue angel wings, the command would be `/vartypes @p edit custom_abilities apply vartypes:fly {Memory:{Style:"angel",Color:3109067}}`

## test

> /vartypes test [mode] [player(s)] [property] [...]

This sub-command performs a test of the given players to see if any/all/none (depending on mode) meet the given criteria. If the test fails, the command produces an error, which enables command blocks to be used to automate redstone and other effects based on the result. What follows are just a few examples of this sub-command's potential usage:

> /vartypes test any @p abilities has_any map_name vartypes:orkin_appearance

This test will succeed if the closest player has an ability named "vartypes:orkin_appearance". This ability in particular is provided by the Orkin species by default.

> /vartypes test none @a cosmetics has vartypes:divine_crown

This test will fail if any player in the current world has the Divine Crown cosmetic.

> /vartypes test all @a species is vartypes:merrow

This test will only succeed if all players in the current world are of the Merrow species.

> /vartypes test any @r nonlethal greater_than 5

This test will succeed if a random player has more than 5 points of nonlethal damage

> /vartypes test any @p home is minecraft:the_end

This test will only succeed if the closest player's home dimension is set to The End.