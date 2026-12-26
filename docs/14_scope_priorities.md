# Scope & Priorities

> **Status:** v0.1 — draft
> **Related docs:** 01 Pillars & Vision, 02 Core Concept, 03 Systems Overview,
> 05 Dungeon & Exploration, 06 Player Character & Party, 07 Progression & Essence,
> 09 Loot & Equipment, 10 Town & Between-Run Progression

## Purpose

This document separates the game's eventual design from the order in which it may be
delivered. A feature can be part of the intended game without being required for the first
playable version.

The stages below are a proposed delivery structure. Only the initial playable scope reflects
choices confirmed so far; later-stage allocations are candidates for review, not a final
commitment to content or schedule.

## Scope principles

- Preserve the intended game as a whole; staging work must not silently remove established
  requirements.
- Build a small, playable proof of the defining party combat before producing all dungeon and
  story content.
- Keep gameplay-complete content distinct from story-complete content.
- Treat expansions as optional until their value and scope are established.
- Defer detailed balancing, exact content counts, and implementation scheduling to later work.

## Stage 1 — Core / Playable Foundation

**Goal:** Deliver the first playable version as a compact combat slice. It should demonstrate
the main tactical idea without needing to represent a complete dungeon run.

### Confirmed boundaries

- Use one compact, authored area. This is a combat slice, not an early version of all 15 floors.
- The party consists of the main character and one companion.
- Include one representative playable race.
- Demonstrate a small character-growth path and a minimal essence loop.
- Include basic drops, rather than the full item taxonomy and equipment progression.
- Give the companion a default profile and a small set of player-adjustable behavior options.
- Include no narrative framing; focus the slice on demonstrating the gameplay systems.

### Candidate contents to prove the slice

- Tile-based movement and the normal turn sequence, including a basic enemy encounter.
- A default companion command profile with basic player customization.
- One race's representative development path, plus acquiring, binding, and using an essence.
- A small set of basic drops. Any enemies included still follow established drop rules, including
  dropping a mana stone matching their tier.
- A clear, playable beginning and end for the combat slice.

The full town-to-dungeon-to-town loop, all dungeon floors, all races, the complete equipment
catalog, and story delivery are not required to prove this stage. The exact interface, override
behavior, and how the slice starts and ends remain to be specified.

## Stage 2 — Gameplay-Complete Game

**Goal:** Complete the planned 15-floor dungeon game loop, without requiring the full story to
be present.

### Candidate contents

- The authored floors, intended branches, portals, run timer, extraction, reset between runs,
  and the planned use of optional vaults and rifts.
- The town services needed to prepare for runs, recruit and equip the party, handle loot, and
  support between-run progression.
- The party, combat, enemy, loot, equipment, progression, essence, and interface systems
  implemented broadly enough to support the intended run loop.
- The planned playable races and their distinct progression approaches.
- Functional failure and death consequences consistent with the save-persistence rules.

The order and exact completeness of optional branches, vaults, rifts, races, town services, and
item categories within this stage remain open.

## Stage 3 — Story-Complete Game

**Goal:** Deliver the intended story experience across the dungeon and town, building on the
gameplay-complete systems.

### Candidate contents

- Main plot and plot events, including substantial town-based story content.
- Story-driven unlocks and changes to town access or services.
- The planned race and political boundaries, invitations to the noble district, and restricted
  Holy Lands.
- The abandoned Holy Land plot point and its associated events.
- Story resolution and any ending requirements, once those are defined.

The story outline, chapter structure, and which plotlines are essential to completion have not
yet been defined.

## Stage 4 — Optional Expansion

This is a placeholder, not a promise of additional content. Possible candidates might include
new dungeons, floors, races, companions, items, or post-story challenges. Do not assign these
features to a committed scope until the gameplay-complete and story-complete targets are clearer.

## Decisions recorded

- “Core” means the first playable version, not completion of all 15 floors.
- The first playable version is a compact combat slice.
- Its initial party is the main character plus one companion.
- It uses one representative race, a small growth path, and a minimal essence loop.
- It includes basic drops rather than the full item and equipment breadth.
- It includes a default companion profile and basic customization, not the full command system.
- It has no narrative framing.
- Later stages are expected to complete the 15-floor game; story delivery can be a separate,
  later stage.

## Open scope decisions

- How much of the command and override system beyond basic profile customization belongs in the
  slice.
- Whether the gameplay-complete stage must contain every planned race and optional dungeon
  feature, or whether some belong with story completion.
- The exact boundary between gameplay-complete town services and story-dependent town content.
- What, if anything, would justify an expansion stage.
