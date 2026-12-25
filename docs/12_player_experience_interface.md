# Player Experience & Interface

> **Status:** v0.1 — high-level design
> **Related docs:** 03 Systems Overview, 04 Turn & Combat, 05 Dungeon & Exploration,
> 06 Player Character & Party, 07 Progression & Essence, 09 Loot & Equipment,
> 10 Town & Between-Run Progression, 11 Command Profiles & Overrides

## Purpose

This document describes the intended player experience and high-level interface principles.
It does not specify screen layouts, interaction flows, input bindings, or visual assets; those
belong in later UI design.

The interface must support a game with many item types, multiple party members, distinct
race- and class-based progression systems, character-bound essences, turn-based tactical combat,
and exploration under a limited turn budget.

## Experience goals

The player should be able to:

- Understand the immediate tactical situation without inspecting every actor or item.
- Learn the distinct capabilities and development of each party member.
- Compare equipment and item effects in the context of the selected character.
- Direct companions without having to manage every action.
- Understand why companions act or move in ways that differ from the preferred formation.
- Make informed choices about combat, consumables, essences, exploration, and extraction.
- Access deeper details when desired without forcing those details into the main combat view.

## Two layers of information

The interface should present information at two broad levels.

### At-a-glance tactical layer

During active play, the interface should prioritize information needed for immediate decisions,
including:

- Party members' health and important status effects.
- The current actor, turn phase, and who acts next.
- Enemy intent and immediate threats.
- Relevant ranges, line of sight, area coverage, and affected tiles.
- Remaining dungeon turn budget.
- Important ability, item, and other limited-resource states.

This layer should stay focused on the current situation rather than showing every character
build, inventory item, and progression option at once.

### Inspection and planning layer

When inspecting a character, item, or system, the player should be able to reach fuller detail,
including:

- Race and class identity.
- Level and individual progression choices.
- Essences and their effects.
- Equipment and inventory.
- Abilities, resources, and status details.
- Command-profile rules, personality quirks, and active overrides.

Town and other non-combat planning moments can provide room for more detailed comparison and
configuration than the active combat interface.

## Character identity and build comparison

A character view should bring together the information needed to understand that individual:
race, class or race-specific progression, level, progression choices, essences, equipment,
abilities, and relevant personality quirks.

When comparing items, builds, or party members, the interface should explain the effect for the
selected character rather than rely only on a generic item score. Race- and class-specific
systems may have different structures and terminology.

## Item and inventory discoverability

The interface should make a broad and growing range of item categories discoverable and
manageable. Potential organizational methods include:

- Grouping and filtering by item category.
- Filtering by equipment slot, character, or usability.
- Clear actions for equipping, using, consuming, selling, or storing an item.
- Direct comparison against the selected character's current equipment.
- Clear distinction between economic resources such as mana stones and character-changing
  essences.
- Accurate presentation of properties that are not yet identified.

The exact inventory layout and filtering system remain to be designed. The goal is to support
planning without making routine item handling overwhelm the tactical game.

## Race- and class-specific progression presentation

Each character's development view should reflect that character's race and class system. The
visual structure need not be identical for every race.

Different progression systems should still share useful interface conventions for:

- Current level and available progression.
- Current choices and acquired capabilities.
- Possible next choices.
- Effects and consequences of a choice.

For example, a Barbarian Spirit Imprint and Elf elemental spirit bonds can have distinct
presentations while remaining understandable and navigable.

## Party formation and companion behavior

The player can establish a preferred formation using a 3-by-3 grid. The interface should
distinguish the requested formation from companions' actual positions.

Profiles, personality quirks, and active overrides should be inspectable enough for the player to
understand why a companion acted, selected a target, or moved away from their preferred position.
Formation is guidance, not a guarantee of exact behavior or placement.

## Action previews and command feedback

Before confirming a tactical action, the interface should preview relevant information where
possible, such as:

- Range and line of sight.
- Affected tiles and targets.
- Expected resource use.
- Relevant foreseeable consequences.

For an override, show its configured duration and whether the companion can currently fulfill
it. If an order cannot be followed because of physical or tactical constraints, communicate that
clearly rather than presenting it as successfully executed.

## Accessibility and cognitive load

The interface should provide ways to make dense information easier to navigate, including:

- Searchable glossary or tooltips for items, abilities, statuses, and systems.
- Consistent category labels and icon conventions.
- Adjustable text size.
- Information that does not rely on color alone.
- Concise summaries that can be expanded for more detail.

These are high-level goals; specific accessibility features and settings will be defined later.

## Design principles

- **Show what matters now:** Prioritize tactical decisions during combat.
- **Reveal detail on demand:** Keep complete builds, inventories, and rules accessible without
  crowding the immediate play view.
- **Explain consequences:** Preview meaningful effects and distinguish known information from
  unknown properties.
- **Compare in context:** Show how items and choices affect the selected character.
- **Respect character identity:** Allow different race-specific progression systems to look and
  feel distinct while preserving shared usability conventions.
- **Make automation legible:** Help players understand companion profiles, quirks, overrides,
  and formation deviations.
- **Reduce cognitive overhead:** Use grouping, summaries, search, and consistent terminology for
  the large number of game systems.

## Questions for later UI design

- Which exact information appears continuously during combat?
- How are character, item, and progression inspections opened and navigated?
- How are unidentified properties communicated before they are known?
- What comparison information is most useful for equipment and essence choices?
- How are six-character parties represented in the formation and tactical layer?
- How are party intent, current positions, and companion behavior deviations visualized?
- Which accessibility settings are needed for text, color, motion, and information density?
- Which interface conventions are shared across race-specific progression views?
