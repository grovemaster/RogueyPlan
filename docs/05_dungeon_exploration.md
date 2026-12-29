# Dungeon & Exploration

> **Status:** v0.1 — high-level design
> **Related docs:** 01 Pillars & Vision, 02 Core Concept, 03 Systems Overview,
> 04 Turn & Combat, 13 World & Narrative

## Purpose

This document defines the high-level structure and exploration experience of the dungeon.
Detailed floor layouts, branch rules, portal behavior, vault selection, and rift encounters
belong in later specifications.

## Dungeon at a glance

The game has one primary dungeon made up of 15 numbered floors. Floors and branches become
progressively more dangerous, but the nature of that danger can vary. Floors and branches may
have distinct themes, enemies, hazards, and narrative roles.

The floor layouts are authored and static rather than randomly generated. This supports
deliberate art direction, atmosphere, and planned story events. Selected DCSS-style vaults may
be added to a floor in some dungeon instances and omitted in others. Whether any other
layout-level variation is used remains open for later design.

## Run structure and persistence

- Every dungeon run begins on floor 1.
- A run may end on any floor when its turn budget expires.
- The party's strength and decisions determine how far it can explore within that budget.
- Current expedition design says the dungeon resets between runs.
- The world setting says the Dungeon opens once a month at nine Dimension Squares and resets
  monthly. This resets the Dungeon, not the adventurers. The relationship between this monthly
  reset and the between-run reset is unresolved.
- All adventurers enter the same Dungeon, including those who enter through different Dimension
  Squares, and may encounter one another there.
- The timer-expiry extraction returns surviving party members to town and preserves the save.
- Main-character death remains true permadeath and deletes the save.

The reset applies to dungeon state, not adventurers. Whether the monthly reset is the same reset
as the between-run reset, and whether each randomly selected vault is re-selected on every run,
remain to be defined. See 13 World & Narrative for the setting premise.

The Dungeon is shared by adventurers rather than being a separate instance for each party.
Parties may encounter one another socially, cooperate, form temporary alliances, obstruct one
another, fight, or rescue adventurers in danger. Most encounters use fixed positions or simple
authored routes; events, quests, and plot points may use timed appearances or responsive
placement. Selected special events may use full independent behavior for other parties. Which
interactions occur varies by party and situation. Detailed behavior and consequences, as well as
how shared changes to the Dungeon are handled, remain to be defined. See 13 World & Narrative.

Most normal encounters should present a short interaction menu appropriate to the situation.
Special named parties or plot encounters may use a unique interaction model, such as a dialogue
scene that introduces a quest.

Other-party combat should use a mixed model. Named or special parties should receive individual
combat setups, including encounter-specific goals and behavior. Minor or changing parties may
use simpler faction behavior, with an **unaffiliated** profile serving as a reusable baseline.
The unaffiliated profile observes and responds; it does not assume the player party is hostile
or automatically initiate combat.

Other parties normally maintain a friendly, neutral, or hostile attitude toward the player.
Fame and player choices can alter that attitude. Town law prohibits attacking or stealing from
other parties, except that lawful self-defense against groups that plunder adventurers is
permitted. Witnessless Dungeon crimes may have no immediate legal consequence, but repeated
patterns or identifiable loot can create evidence and trigger an investigation or punishment
after the party returns to town.

## Floors and portals

The dungeon has 15 floors. Floor 15 is the deepest floor.

- Every floor except floor 15 has at least one portal leading to the next floor.
- Every floor except floor 1 has one or more portals leading to the previous floor.
- Portals between adjacent floors correspond to one another.
- For example, if four portals lead from floor 1 to floor 2, floor 2 has four corresponding
  portals leading back to floor 1.
- Players can normally travel through portals in either direction.
- A dungeon event may prevent travel in a particular circumstance.

The exact portal placement, discovery, activation, and event-blocking rules are not defined here.

## Branches

Some floors have branching paths. A branch may function as:

- An optional detour.
- An alternate route forward.
- A route with its own combination of rewards, risks, and progression.

Branch behavior is specific to the branch. Depending on its design, the party may or may not be
able to return after leaving it. Branches can differ in theme, enemies, hazards, exploration,
treasure, and narrative purpose.

## Floor design and variation

The overall floor layout is static and authored. This allows floors to support:

- Intentional visual and environmental storytelling.
- Reliable art direction.
- Planned encounters and plot events.
- Recognizable landmarks and routes.

Some elements vary between dungeon instances. In particular, DCSS-style vaults may or may not
appear. The floors themselves are not randomly generated. Other layout variation is not yet
decided.

Authored structure and random variation should work together: the dungeon should remain
recognizable and purposeful while allowing runs to differ.

## Exploration

Exploration can offer:

- Secrets.
- Story events.
- Treasure.
- Shortcuts.
- Environmental challenges.
- Other discoveries and opportunities.

The party has a vision range. The player sees only what the party can currently see; areas
outside vision are obscured by fog of war, similar to Dungeon Crawl Stone Soup.

Exploration and navigation details—including how explored areas remain represented, how
visibility interacts with party members, and how map information is communicated—will be
specified later.

## Difficulty and progression through the dungeon

Floors and branches grow more dangerous as the party advances. Difficulty may increase in
different ways, rather than only through larger enemy statistics. Possible sources include
enemy abilities, hazards, environmental pressures, encounter composition, and more demanding
routes.

The challenge should support the central run decision: spend more of the limited turn budget to
explore deeper and pursue rewards, or return to town with what the party has secured.

## Floor 15 and the dungeon's ending

Floor 15 is the deepest floor, and reaching its end is part of the narrative. The narrative
resolution is not yet defined. A special branch near the end of Floor 15 is a possibility, not
a committed feature.

## Rifts

Rifts are optional, high-risk, high-reward special dungeons accessible from a dungeon floor.
Whether a rift appears varies by run and floor: a particular floor may have no rift on a given
run even if a rift appears elsewhere.

Rift areas:

- Contain special monsters and treasures.
- Are primarily hand-authored.
- May include DCSS-style vaults that are randomly included or omitted.
- End in a rift boss.
- Open an exit portal when the rift boss is defeated.
- Can be completed at most once during a dungeon run.

Entering a rift commits the party to the encounter: the dungeon timer does not teleport the party
out of the rift. The party must complete the rift to exit it and return to the dungeon. The
intended stakes are that the party completes the rift or dies trying.

The relationship between rift completion and the wider dungeon run's timer is not fully
specified. In particular, whether the timer pauses or continues during a rift, and what happens
if it expires before the party enters or exits one, remain for a later detailed decision.

## High-level design principles

- **Authored first:** Preserve intentional floor identity, art direction, and story placement.
- **Variation with purpose:** Random vaults and other variation should create different
  opportunities without making the dungeon feel arbitrary.
- **Readable navigation:** Players should understand their current floor, available routes,
  portal connections, and return options.
- **Risk is a choice:** Deeper exploration and rifts offer greater opportunity alongside greater
  danger.
- **Exploration is meaningful:** Floors reward looking beyond the most direct route through
  secrets, events, treasure, shortcuts, and challenges.
- **The run has an endpoint:** The budget bounds ordinary dungeon exploration; a rift is a
  deliberate commitment that must be resolved.

## Questions for later detail

- Which floors contain branches, and what is each branch's purpose?
- How are branch entrances and return paths represented?
- Which events can block travel through a portal?
- How are vaults selected, and can the same vault recur across runs?
- What other floor elements may vary between runs?
- How do discovered areas and map knowledge behave after leaving or resetting the dungeon?
- Does the dungeon timer pause or continue inside a rift?
- What happens if the timer expires while the party is in the dungeon but has not entered a
  discovered rift?
- What is the narrative objective at the end of Floor 15, and is there a final branch?
- How is a rift's high-risk, high-reward nature communicated before entry?
