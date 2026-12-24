# Player Character & Party

> **Status:** v0.1 — high-level design
> **Related docs:** 01 Pillars & Vision, 02 Core Concept, 03 Systems Overview,
> 04 Turn & Combat, 07 Progression & Essence, 11 Command Profiles & Overrides

## Purpose

This document describes the main character, companions, party composition, and the player's
high-level role as expedition leader. It establishes character and party concepts without
defining race-specific development trees, recruitment procedures, or detailed combat rules.

## The player character

The player directly controls the main character. The main character is the player's anchor in
the world and the center of the save.

The main character:

- Is part of every expedition.
- Acts before companions in the normal combat round.
- Is the character the player directly controls.
- Is not replaceable if lost.
- Has death consequences that extend beyond the current run: main-character death deletes the
  save.

This permanent loss is a defining part of the game's risk.

## Companions

Companions are adventurers who join the main character's party. They can differ in:

- Race.
- Combat specialty.
- Utility.
- Equipment and abilities.
- Potentially, later personal quests or plot points.

Companions act according to command profiles and may receive player-issued overrides. Their
specialties and utility should make party selection meaningful without requiring the player to
control each companion directly.

Companions can grow in level and receive better equipment while they are in the party, at the
player's discretion. The exact character-management and equipment procedures are defined in
later documents.

## Party size

The party includes the main character and may include companions:

- Early in the story, party size ranges from 1 to 5 total characters.
- Later in the story, party size can increase to 6 total characters.
- A party of 1 consists of the main character without companions.

The point in the story when the sixth party member becomes available, and whether that capacity
increase applies to every party, remain to be decided.

## Party composition and recruitment access

Companions are recruited through the Adventurer's Guild. The player's Adventurer Rank determines
the breadth of the adventurers available to recruit: higher rank opens a wider recruitment pool.

Some companions become available through plot points. These story-unlocked companions may
augment the Guild's available selection.

The player chooses which available companions to include in the party, subject to current party
capacity and recruitment availability. The exact recruitment, dismissal, and replacement
process is deferred to a dedicated Adventurer's Guild document.

## Races

The planned races are:

- Human.
- Barbarian.
- Elf.
- Beastman / Beastwoman.
- Dwarf.
- Tiefling.
- Draconian.

Barbarian is a race in this setting, not a culture or class.

Each race has its own strengths, weaknesses, and progression identity. These are being defined
in race-specific profiles. See the [Human Race Profile](races/human.md),
[Barbarian Race Profile](races/barbarian.md), [Elf Race Profile](races/elf.md),
[Beastman / Beastwoman Race Profile](races/beastman_beastwoman.md),
[Dwarf Race Profile](races/dwarf.md), [Draconian Race Profile](races/draconian.md), and
[Tiefling Race Profile](races/tiefling.md).

Humans have no inherent racial limitations or innate predispositions; their development tree
instead depends on the one class they choose. Barbarians share the Spirit Imprint development
system, with individual characters committing to one of its paths. Elves can form elemental
spirit bonds whose effects vary. Beastmen and Beastwomen have a close relationship with animals
and distinct clan identities. Dwarves are associated with advanced manufacturing and ancestral
insight that can affect item cooldowns. Draconians are nobles with a historic tax exemption and
powerful draconic magic. Tieflings have limited political influence, informal community
leadership, and access to magical body replacements.

## Character progression

Each character's progression is tracked and selected individually. For humans, class determines
the development tree; characters following the same class share its tree structure. Other
race-specific progression structures will be defined in their respective profiles.

Experience is shared when a party member is eligible. Defeating a monster species for the first
time awards experience to each party member who has not previously killed that species. Defeating
additional monsters of the same species does not award that first-kill experience again to that
character.

Monster essences provide a separate but complementary avenue of character development. One
monster kill may grant experience to some party members but not others; any essence it drops is
acquired separately and may be consumed by an eligible character.

The exact experience amounts, level curve, tree choices, and eligibility state beyond
first-kill history belong in progression detail documents.

## Character death

If a character reaches 0 HP, that character is dead.

Main-character death deletes the entire save, including persistent town and party progress.
Companion death removes that companion from the active party; the consequences for the companion's
equipment, recruitment availability, and possible return are not yet specified.

Any item, ability, or other mechanic that prevents or reverses death at 0 HP has not been
confirmed. If such a countermeasure is designed, its interaction with the 0-HP death rule and
main-character permadeath must be made explicit.

## Player as party leader

The player leads an expedition through preparation and tactical direction:

- Choose which available companions join the party.
- Decide how to develop each character.
- Choose equipment for party members.
- Configure companion command profiles.
- Directly control the main character.
- Issue overrides to companions when needed.

Companions perform their actions autonomously according to their command profiles unless the
player intervenes. This leadership model is a current high-level direction and may be revised as
the design develops.

## Party design goals

- The main character remains the player's direct point of control and the save's irreplaceable
  anchor.
- Companions have distinct specialties and useful contributions.
- Choosing a party is a meaningful preparation decision.
- Character advancement is individualized, even when characters share a race and tree.
- Player control of companions is expressive without requiring constant micromanagement.
- Party growth and unlocks support the story without obscuring the permadeath stakes.

## Questions for later detail

- At what point and through what story event does party capacity increase from five to six?
- Can all races appear among both the main character and recruitable companions?
- How does Adventurer Rank increase, and what specifically does each rank unlock?
- Are plot-unlocked companions recruited through the Guild or by a separate story process?
- Can companions level or receive equipment while away from the party?
- What happens to a dead companion's equipment, essence modifications, and Guild availability?
- Are there other death-prevention or recovery mechanics? If so, how do they interact with
  permadeath?
- What are the strengths, weaknesses, and progression identity of each remaining race?
- How are companion quests and personal plot points introduced and progressed?
