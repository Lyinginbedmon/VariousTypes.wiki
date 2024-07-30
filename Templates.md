Templates are modifications to a character applied on top of their species. These can reflect special properties of their birth, such as a regional variation on their species like being tree-dwellers or seafarers, or from events in their lifetime such as becoming a zombie.

These modifications frequently include changes to the character's [creature types](https://github.com/Lyinginbedmon/VariousTypes/wiki/Creature-Types) and the addition or removal of different abilities. Templates are applied in chronological order, so one template may become invalid based on the consequences of a template applied earlier.

Templates can be selected during character creation, depending on server config. Characters may only receive each template once and under most circumstances can only lose a template via commands.

# Preconditions
Virtually all templates have preconditions, which define whether a given character can receive them. The most common precondition is specific creature types, such as only Humanoid creatures being able to receive the Vampire template, or its absence, such as the Skeleton template not being applicable to Oozes.

Preconditions are only checked during character creation or survival gameplay, they can be bypassed entirely using commands.

# Operations
Templates have a variety of operations available to them when applying to a character.

Add/Remove creature type(s)

Add/Remove abilities

Remove all abilities of a given type or source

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