Templates are modifications to a character applied on top of their species. These can reflect special properties of their birth, such as a regional variation on their species like being tree-dwellers or seafarers, or from events in their lifetime such as becoming a zombie.

These modifications frequently include changes to the character's [creature types](https://github.com/Lyinginbedmon/VariousTypes/wiki/Creature-Types) and the addition or removal of different abilities. Templates are applied in chronological order, so one template may become invalid based on the consequences of a template applied earlier.

Templates can be selected during character creation, depending on server config. Characters may only receive each template once and under most circumstances can only lose a template via commands.

# Preconditions
Virtually all templates have preconditions (also called conditions or requirements), which define whether a given character can receive them. The most common precondition is specific creature types, such as only Human creatures being able to receive a Vampire template, or its absence, such as a Skeleton template not being applicable to Oozes.

Preconditions are only checked during character creation or survival gameplay, they can be bypassed entirely using commands. Since their checking is handled by the character creator in survival gameplay and then presumed irrelevant after their application, preconditions are generally not visible to the player, as the creator simply only displays valid template options. However, a creative player is able to directly observe the preconditions whilst in the editor.

* is_living - Requires that the character not have the Undead or Construct supertype
* is_physical - Requires that the character not have the Ghostly ability
* has_all_of_types - Requires that the character have all specified creature types
* has_any_of_types - Requires that the character have at least one of a set of specified creature types
* has_none_of_types - Requires that the character have none of the specified types

# Operations
Templates have a variety of operations available to them when applying to a character.

* lose_all_types - Completely clears the existing type set
* lose_supertypes - Removes all supertypes from the type set
* lose_subtypes - Removes all subtypes from the type set
* lose_dummy_subtypes - Removes any dummy subtypes (like Linn, Reptilian, Verdine, or Orkin)
* add_types - Adds specified creature types to the type set
* remove_types - Removes specified creature types from the type set
* replace_types - Adds specified creature types to the type set only if other specified types exist in part or in all in it already, removing those types
* remove_ability - Removes all abilities of a given map name from the ability set (like a specific variation of damage resistance)
* remove_all_ability - Removes all abilities of a given ID name from the ability set (like all forms of damage resistance)
* add_ability - Adds one or more specified abilities

# Defaults

## Aquatic
* Power 1
* Must be a living creature without the Aquatic subtype
* Applies the [Aquatic](https://github.com/Lyinginbedmon/VariousTypes/wiki/Subtypes#aquatic) subtype

## Gravekin
* Power 0
* Must be a living creature without either the Ooze or Aduain supertype
* Replaces all supertypes with [Undead](https://github.com/Lyinginbedmon/VariousTypes/wiki/Supertypes#undead)
* Applies the Mending ability, enabling them to regenerate health normally

## Insectile
* Power 2
* Must be a living creature with the Human supertype
* Replaces all supertypes with [Aduain](https://github.com/Lyinginbedmon/VariousTypes/wiki/Supertypes#aduain)
* Applies the Climb, Sculksight, and Natural Armour abilities

## Reptilian
* Power 2
* Must be a living creature with the Human supertype and not the Reptilian subtype
* Applies the Reptilian subtype
* Applies the Night Vision, Natural Armour, and Deep Breath abilities

## Winged
* Power 2
* Must have one or more of the Animal, Human, or Arthropod supertypes
* Applies the Fly ability