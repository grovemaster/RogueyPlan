# Progression & Essence

> **Status:** v0.1 — high-level design
> **Related docs:** 03 Systems Overview, 06 Player Character & Party, race profiles,
> 08 Enemies & Encounters, 09 Loot & Equipment, 11 Command Profiles & Overrides

## Purpose

This document defines the high-level character-growth model and the role of monster essences.
Level curves, experience values, individual tree nodes, essence effects, and item handling belong
in later detailed specifications.

## Two complementary growth systems

Character growth has two complementary parts:

1. **Race- or class-based development:** A character advances through a development system tied
   to their identity. The system may take a different form for each race, and for humans it
   depends on the single class the character chooses.
2. **Monster essences:** A character may consume essences obtained from monsters to gain
   additional capabilities or modifications.

These are separate, complementary systems. Essences do not replace the character's race- or
class-based development system.

Every character's advancement is tracked individually. Characters who share a development tree
may make different choices and grow differently.

## Character levels and development

Characters gain experience and level up. Each race has a distinct progression identity; humans
follow the tree associated with their chosen class. Race profiles establish each system's
high-level identity, while the detailed development paths are defined separately.

Current examples include:

- Humans choose one class, such as Mage, Priest, or Knight, and follow that class's tree.
- Barbarians develop their Spirit Imprint through one committed path.
- Elves develop through their elemental spirit bonds.
- Other race-specific progression systems are not yet defined.

The experience required to level, maximum level, number of choices per level, and the degree of
player control over advancement remain open.

## First-kill experience

Experience is awarded for discovering and defeating monster species:

- A character receives experience when they kill a monster species for the first time.
- Killing more monsters of that same species does not grant that character the same first-kill
  experience again.
- Each character's first-kill history is tracked individually.
- A qualifying kill grants experience to party members who have not yet killed that species.
- Therefore, one kill may grant experience to some party members but not others.

This makes new species meaningful progression opportunities and gives each party member a
personal experience history.

The exact experience amounts, history persistence rules, level thresholds, and any additional
eligibility conditions are deferred to detailed progression design.

## Monster essences

Most monsters have a chance to drop an essence associated with their species. Each monster
species has its own essence.

A party member with available essence capacity may consume an essence. The essence grants that
character modifications, which may include:

- Stat changes.
- Passive abilities.
- Active abilities.
- New capabilities or restrictions.
- Other substantial changes to how the character plays.

Essences are intended to provide distinctive, monster-derived character changes. Their effects
may be powerful or alter a character's options, so the player should understand the consequences
before assigning one.

Once consumed, an essence remains bound to that character. The only currently defined way to
remove it is through a Temple in the city, and removal is expensive. This makes essence
consumption a consequential long-term decision rather than a freely reversible loadout choice.
Removing an essence frees its slot for the character to consume another essence. The exact cost
and process remain to be defined.

## Essence capacity

- A character can have at most as many bound essences as their current level.
- A level 1 character can have at most one essence; a level 2 character can have at most two,
  and so on.
- A character may have any number of essences from zero up to their current capacity.
- The maximum character level, and therefore the maximum essence capacity, remains undecided.
- A character may consume an essence only when they have available capacity.
- Removing an essence at a Temple frees that slot for another essence.

Capacity is individual to each party member. This makes party development choices distinct even
when multiple characters encounter the same monsters.

An essence occupies capacity while bound to a character. A character can consume any essence,
regardless of its power or the character's level, if the character has an available slot. There
are no level-based restrictions on essence selection.

## Relationship to race identity

Essences add a shared, monster-derived layer of character development alongside each race's own
progression system. They should expand or transform a character without erasing the identity of
their race or class.

The race profiles identify distinctive progression concepts, including Human class trees,
Barbarian Spirit Imprints, and Elf elemental spirit bonds. How those systems interact with
essences at the detailed rules level remains for later design.

## Design intent

- Reward exploration and discovery of new monster species.
- Let characters progress individually, even when they travel together.
- Keep each race's or class's development identity distinct.
- Let essences create unusual builds and meaningful character transformation.
- Make essence assignment an informed decision with visible consequences.
- Ensure essence power does not make the race- or class-based development system irrelevant.

## Questions for later detail

- Does a character's first-kill record persist across all dungeon runs within a save?
- Does every monster species have an essence, or are there exceptions?
- How likely is a monster to drop its essence, and can the player predict that chance?
- Are essences physical inventory items before consumption, and how are they carried or stored?
- Can a removed essence be recovered, or is it lost?
- What is the removal cost, and can it vary by essence or character?
- Can a character consume multiple copies of the same species' essence?
- Are any essences restricted by race, class, or other conditions?
- How many levels can a character gain, and how much experience is needed per level?
- Which development choices are available at each level, and can choices be respecialized?
- How do essence effects and race/class development interact mechanically?
