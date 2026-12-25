# Command Profiles & Overrides

> **Status:** v0.1 — high-level design
> **Related docs:** 03 Systems Overview, 04 Turn & Combat,
> 06 Player Character & Party, 08 Enemies & Encounters,
> 12 Player Experience & Interface

## Purpose

Command Profiles define how companions act autonomously in combat and other applicable
situations. Overrides let the player intervene directly when a companion's current behavior is
not what the player wants.

The system should make the player feel like an expedition leader: able to shape party behavior
without having to manually direct every companion action.

## Default behavior

Companions join the party with a reasonable default profile based on their build and role. For
example, a tank-oriented companion may begin with a profile that favors the front line and
blocking enemies.

The player should be able to bring a companion into a dungeon without first building a detailed
rule set. The default profile provides competent baseline behavior; player customization allows
companions to better fit a particular party or strategy.

## Profiles: presets and customization

Profiles combine quick presets with customizable rules.

- **Quick presets** provide an easy way to select a broad behavior or role.
- **Customizable rules** let the player tune how a companion responds to tactical situations.

Potential profile dimensions include:

- **Role and posture:** front-line, ranged, protective, aggressive, cautious, supportive, or
  flexible behavior.
- **Positioning:** remain near the main character, maintain range, protect an ally, hold a
  location, or pursue a target.
- **Target priorities:** choose among nearby enemies, dangerous enemies, weakened enemies,
  marked targets, or enemies threatening an ally.
- **Ability and item use:** set broad preferences for using abilities, consumables, or limited
  resources.
- **Fallback behavior:** decide what to do when a preferred action is unavailable, such as
  reposition, defend, choose another action, or wait.

These are candidate behavior dimensions, not a finalized profile menu or rule schema.

## Personality

Companions have personality quirks that affect how their profiles behave. A profile therefore
guides a companion but does not necessarily make all companions behave identically.

The specific quirks, their effects, and how clearly they are communicated will be designed
later. The player should be able to understand that a companion's personality can affect
execution of an order.

## Party formation

The player can create a party formation using a 3-by-3 grid, assigning party members preferred
positions within the formation.

Formation expresses the player's intended arrangement; it is not a guarantee that every
character will remain in the assigned tile or relative position. Actual positioning can be
affected by:

- Terrain, obstacles, and the current battle situation.
- The companion's profile.
- The companion's personality quirks.
- An active override.
- The companion's ability to physically reach or occupy the requested position.

For example, an archer may leave their assigned formation position to obtain a valid bow-and-
arrow attack against an enemy. Formation and behavior should work together, but a profile's
tactical priorities can take precedence over holding an exact position.

## Overrides

Overrides are always available to the player. They are not restricted by a command-use resource
or cooldown. However, issuing an override does not guarantee the companion can physically
perform it.

An override may express:

- **One action:** perform a particular action now.
- **A temporary instruction:** focus a target, protect an ally, retreat, or hold position.
- **A profile change:** use different behavior for a limited situation.
- **A turn-priority exception:** under defined circumstances, allow a companion to act before
  the main character.

The player can configure an override's duration. It may last for a single action or a chosen
number of turns, but it cannot last beyond the end of the current combat. The exact duration
options and how an override ends early remain to be specified.

An override may be impossible to fulfill because of distance, terrain, incapacitation, lack of
resources, or another physical or tactical constraint. How the game presents and resolves an
unfulfillable command will be defined in the detailed command rules.

## Turn order interaction

The normal round begins with the main character, followed by companions and then enemies.
Certain overrides may, under specific circumstances, cause a selected companion to act before
the main character.

The existence of this exception is part of the design. Its trigger conditions, permitted
actions, interaction with other overrides, and effect on the round structure remain to be
defined in 04 Turn & Combat and this document's later detailed specification.

## Design principles

- **Useful defaults:** Newly recruited companions have a reasonable build-appropriate profile.
- **Fast and expressive:** Presets enable quick setup; customizable rules support deeper control.
- **Intervention without punishment:** Overrides are available whenever the player wants to
  issue them, without a command resource or cooldown.
- **Autonomy with character:** Profiles guide behavior while personality quirks preserve
  companion individuality.
- **Formation as intent:** A 3-by-3 formation communicates preferred positions without
  guaranteeing rigid placement.
- **Physical feasibility:** An order cannot make a companion perform an action they are unable
  to perform.
- **Predictable turn structure:** Any override that changes action priority must be clearly
  governed by later rules.

## Questions for later detail

- What quick presets are available, and are they shared across companions?
- How many customizable rules can a profile contain?
- How are rules ordered when more than one applies?
- What are the exact target, positioning, resource-use, and fallback options?
- Which personality quirks can influence profile behavior, and can the player anticipate them?
- Can the player edit profiles during a dungeon run, or only in town?
- How does the 3-by-3 formation interact with a party smaller than five or later expanded to six?
- How does formation adapt to terrain and narrow passages?
- Which overrides can change turn priority, and under what circumstances?
- How does the interface explain an override that cannot be physically fulfilled?
- Can an override be cancelled or replaced before its configured duration expires?
