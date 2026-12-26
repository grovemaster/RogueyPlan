# Core Concept

> **Status:** v0.1 — draft
> **Related docs:** 01 Pillars & Vision, 13 World & Narrative, 14 Scope, 15 Open Questions

## Working title

**[Insert Title]**

The working title may remain unassigned until the setting, tone, and player fantasy are confirmed.
This document describes the game concept without prescribing implementation details.

## One-line concept

A strict-turn, tile-based roguelike in which the player leads a small party through a timed
dungeon, directs one main character directly, delegates companions through command profiles,
and returns to town to convert dungeon rewards into preparation for the next run.

## High-level premise

The player is a named main character who enters a dangerous dungeon with a party of recruited
companions. The dungeon is not intended to support an unlimited expedition: a visible turn
budget limits every run.

Surviving companions and collected loot are brought back to town when the run ends. The town
remains persistent until the main character dies. The player may then sell loot, repair or
replace gear, recruit companions, modify party command profiles, and begin another expedition.

If the main character dies, the run ends and the entire save is deleted. Save-bound town, gear,
gold, recruits, story progress, and other persistent state are lost. Whether any account-level
unlock, such as a starting-character benefit, can persist outside the save remains undecided.

## Player fantasy

The player should feel like a capable expedition leader, not merely a lone adventurer.

The primary fantasy is to:

- Understand a dangerous situation quickly.
- Assign responsibilities to companions without micromanaging every action.
- Intervene at decisive moments when a profile is insufficient.
- Decide when to push for more loot and when to preserve the party.
- Feel the growing weight of an expedition that is producing success as well as risk.

The main character is the player's anchor and irreplaceable asset. Companions are valuable
actors, but the player must remain responsible for the identity and survival of the party.

## Core experience

### Preparation

Before entering the dungeon, the player chooses gear and recruits, assigns equipment, and
configures command profiles. Preparation should be fast enough to remain accessible, legible,
and meaningful.

The player should be able to understand:

- What the party can currently do.
- Which companions are likely to perform well in the planned expedition.
- What they stand to lose.
- Which tactics or profiles are relevant to the next run.

### Exploration

The dungeon presents connected rooms or map regions on a tile-based field. The player explores
by spending turns, discovering threats, loot, navigation information, and opportunities.

The strict turn budget creates a continuous opportunity cost. Every action should make the
player consider whether more information or loot is worth the remaining time.

### Tactical combat

Combat is turn-based and tactically legible. The player directly controls the main character.
Companions act according to their assigned command profiles unless the player gives an override.

The player should normally receive enough information to make decisions without hidden combat
rolls or invisible threat data. Range, line of sight, initiative, enemy intent, and area effects
must be readable through the interface.

### Extraction

A run may end because the player returns to town successfully, because the turn budget expires,
or because the main character dies.

When the budget expires, surviving party members and carried rewards return to town without
destroying the save. This extraction is the normal bounded end of a dungeon run.

## Core loop

```text
Prepare in town
  -> enter dungeon
  -> explore and fight
  -> collect rewards
  -> make risk-versus-budget decisions
  -> survive to extraction, or lose the main character
  -> sell loot and improve the party
  -> begin the next run
```

Town is therefore not a hub disconnected from gameplay. It is the place where the consequences
of the prior run are converted into future capability.

## Main character and party

### Main character

The main character is always controlled directly by the player.

The main character death rule is absolute:

- The save is deleted.
- Town state is lost.
- Gold and gear are lost.
- Recruits and progression are lost.
- There is no soft-recovery, backup save, or later continuation.
- Whether any account-level unlocks exist outside the save remains undecided.

This rule applies to all game modes unless a separate explicit mode is formally approved.

### Companions

Companions are recruited in town and take part in dungeon runs. The player may:

- Configure a command profile for each companion.
- Replace or modify profiles between encounters or runs.
- Issue direct command overrides during play.
- Recover or re-recruit companions who survive a soft loss under defined rules.

Companion behavior must reduce mechanical overhead without making companions feel invisible.
Profiles are intended to express clear roles and priorities, not reproduce a full manual AI
editor.

## Command profiles

Command profiles are reusable behavior definitions for companions. A profile should let the player
set broad priorities quickly, such as how a companion chooses targets, when to use abilities,
whether to defend, or how far to pursue enemies.

An override should be:

- Available during active play.
- Fast to issue.
- Temporary or immediately actionable.
- A meaningful tactical tool rather than a test of profile setup.

The profile and override design is documented at a high level in
11 Command Profiles & Overrides; exact rules are reserved for later specification.

## Turn budget

Every dungeon run has a finite turn budget. The budget is spent as the party takes actions,
including movement and combat actions according to rules defined elsewhere.

The turn budget should communicate:

- How much time remains.
- How long the remaining route is likely to take.
- Whether a nearby reward is worth pursuing.
- When banking loot and escaping becomes the responsible choice.

When the budget reaches zero:

1. Surviving party members are transported back to town.
2. Collected loot and acquired equipment are preserved.
3. The town/save remains intact.
4. The run is considered complete rather than failed as a total save loss.

The timer is a pacing system, not an artificial speed penalty.

## Town

Town is the persistent meta-loop and the primary preparation surface.

Required town capabilities are:

- Sell loot.
- Purchase or obtain gear.
- Recruit and dismiss companions.
- Equip the party.
- Configure command profiles.
- Begin another dungeon run.

Town may include narrative, reputation, or unlock systems only if they support preparation and
reinforce the risk of entering the dungeon. They must not undermine the strictness of
permadeath.

Town state persists across successful, time-expired, and other soft-end runs until the main
character dies.

## Loot and recovery

Loot and gear acquired during a run are safe only according to the state rules of the current
save. While the main character lives, successful extraction carries rewards back to town.

If the main character dies before extraction:

- No carried loot is preserved.
- Town inventory is deleted with the save.
- There is no partial-recovery mechanic that overrides true permadeath.

Companions who die in the dungeon may be recoverable in town under separate rules. Those rules
must be decided before companion recruitment and death are implemented.

## Run structure

Every run is required to have a recognizable beginning, middle, and end:

1. **Beginning:** enter the Dungeon from town with the equipment and tactics prepared.
2. **Middle:** explore, engage threats, acquire choices, and spend turns toward a goal.
3. **End:** extract with rewards, exhaust the turn budget, or die.

The duration and depth of runs may vary, but the design must not rely on a player deciding to
"one more room" as the only source of satisfaction.

## Session and content boundaries

The initial game should support a complete run within a single sitting.

Design decisions that determine the initial scope include:

- The number of dungeon themes.
- The maximum practical party size.
- The balance and variety of companions.
- The amount and type of loot.
- Whether narrative progression exists.
- Whether the dungeon is procedurally assembled or presented as a fixed structure.

These boundaries must be resolved in 14 Scope and 15 Open Questions before detailed system
specification proceeds.

## What the concept includes

- Single-player play.
- Strict turn-based controls.
- Tile-based combat and movement.
- A main-character-centered party.
- Reusable companion command profiles.
- Tactical override commands.
- A finite turn budget per run.
- Town-based gear, sales, and recruitment.
- Persistent progression across runs within the life of the save.
- True permadeath for the main character.

## What the concept excludes

- Open-world exploration.
- Real-time or multiplayer combat.
- Infinite unrestricted dungeon runs.
- Cooperative or remote party control.
- Meta-currency that survives main-character death.
- New Game+ or save resurrection.
- A build-collection endgame.
- Hidden rolls that invalidate a legible tactical decision.

## Core requirement statements

1. The player shall be able to complete a full run, including town preparation and a dungeon
   expedition, in one sitting.
2. The player shall directly control only the main character as the default interaction model.
3. The player shall be able to configure and modify companion command profiles.
4. The player shall be able to issue direct tactical overrides to companions.
5. The dungeon shall have a finite, visible turn budget.
6. When the turn budget reaches zero, all surviving party members shall return to town.
7. Loot and gear carried on a successfully extracted run shall remain in town.
8. Main-character death shall permanently delete the save.
9. Town state shall persist across dungeon runs until the save is deleted.
10. Combat-relevant information shall be visible or determinable through the game interface.
