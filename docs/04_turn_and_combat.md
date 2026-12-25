# Turn & Combat

> **Status:** v0.1 — draft
> **Related docs:** 03 Systems Overview, 08 Enemies & Encounters,
> 11 Command Profiles & Overrides, 12 Player Experience & Interface

## Purpose

This document defines the turn structure and combat presentation. Exact damage formulas,
status effects, abilities, initiative modifiers, and reaction rules may be defined later.

## Core turn model

The game is a strict turn-based tactical game.

One normal round follows this order:

1. The main character acts.
2. The companions act in party order.
3. The enemies act.
4. The next round begins.

Early in the story, the party has a maximum of five actors: the main character and four
companions. Later, party size may increase to six total characters.

The normal order is visible to the player and must not change without clear notification.

## Main character phase

The main character acts before every companion in the normal round.

The main character:

- Is always controlled directly.
- May move and perform actions according to the turn rules.
- Sets the tactical context for companion actions.
- May issue valid override commands to companions.

The exact amount of movement and available actions per turn is reserved for detailed combat
rules.

## Companion phase

After the main character acts, each companion takes its turn according to the companion phase
order.

Every companion uses its assigned command profile to select behavior unless an override:

- Replaces the profile behavior.
- Modifies one decision.
- Sets a temporary priority.
- Delays or suppresses an action.
- Makes the companion eligible for a priority exception.

The profile and override systems are documented in
11 Command Profiles & Overrides.

## Enemy phase

After all eligible party members finish acting, enemies act.

Enemy turns may occur in a deterministic order or use enemy-specific initiative. If initiative
varies:

- It must be visible or determinable.
- It must not select targets through hidden information.
- It must be communicated consistently on the combat interface.

## Override priority exceptions

Under certain circumstances, an override command may cause a particular party member to act
before the main character.

Such an exception is provisional and is subject to later definition. It must satisfy all of:

- A clear requirement that the override is eligible.
- A clear indication before the exception occurs.
- A limited and readable effect.
- No ability to bypass the entire round structure invisibly.
- No complete removal of the main-character-first default.

The profile document must define the circumstances, duration, and turn-order result of priority
overrides. Overrides are always available, but the commanded action may be physically impossible
for the companion.

## Turn actions

Every turn is intended to produce an observable tactical change.

Candidate actions include:

- Move.
- Attack.
- Use an ability.
- Use or throw an item.
- Defend or wait.
- Interact with an object.
- Perform an automatic profile action.
- Issue an override.
- Enter or exit a rift.

The action economy must remain simple enough to communicate at a glance.

## Action points and speed

The game may add action points, speed, reactions, interruptions, or status-based extra turns.
Those rules are not assigned in this document.

Until those rules exist, the assumed baseline is:

- One normal turn for the main character.
- One normal turn for each companion.
- One enemy turn per enemy or enemy actor.
- No hidden extra-turn mechanic.

## Movement

Movement is tile-based.

Movement decisions must communicate:

- Which tiles are occupied.
- Which tiles are reachable.
- Blocking terrain.
- Hazard tiles.
- Line of sight.
- Enemy threat zones.
- Effects that trigger when the player enters or leaves a tile.

Moving through or adjacent to enemies must have explicit, predictable rules.

## Combat areas

Combat uses a tile grid rather than continuous spatial movement.

Area effects must clearly show:

- Their shape.
- Their range.
- Their affected tiles.
- Friendly fire, if applicable.
- Turn duration.

No area effect should be presented with ambiguous coverage.

## Line of sight and range

Line of sight, attack range, and ability range must be visible or readily measurable.

Where terrain blocks sight or projectiles:

- The blocking result must be consistent.
- The player must be able to preview before confirming.
- The interface must indicate when an action is currently legal.

No hidden roll should invalidate a visible line-of-sight decision.

## Targeting

Targeting should distinguish:

- Friendly targets.
- Enemy targets.
- Neutral targets.
- Empty tiles.
- Hazard or environment targets.

An action preview should show:

- The selected target.
- Hit or effect probability if the system is numeric.
- Damage or defensive change when determinable.
- Area coverage.
- Relevant status changes.
- Remaining resources.

The player is not required to deduce a random result from hidden values.

## Threat

The combat interface should communicate threat without requiring the player to inspect every
actor individually.

Threat information may include:

- Which tile or party member an enemy is targeting.
- Enemy range.
- Active enemy intent.
- Immediate area danger.
- Projected movement.
- The ability an enemy appears prepared to use.

Detailed AI targeting can remain hidden, but the resulting intent should be legible.

## Status effects

Status effects need duration, source, and removal rules.

The interface should show:

- The affected actor.
- The effect name.
- Duration or remaining triggers.
- Whether it expires, cleanses, or damages over time.
- Any turn-order or action restrictions.

Candidate status categories include:

- Health over time.
- Movement restriction.
- Action restriction.
- Stat modification.
- Elemental or resistance changes.
- Stun, sleep, slow, haste, silence, blindness, fear, or confusion.
- Summoning or temporary actor changes.
- Essence-applied effects.

## Enemy intent

Enemies act after the party, so the interface must provide a fair warning of likely danger.

The enemy intent rules are intended to answer:

- Which target is threatened.
- Which tile is threatened.
- Whether the action is melee or ranged.
- Whether a support or control action is planned.
- Whether an ability may affect multiple party members.

If exact AI intent is not shown, a strong substitute is a clearly demonstrated pattern of
dangerous behavior.

## Death

### Main character

If the main character reaches zero HP:

- The main character dies.
- The current save is deleted.
- The run is lost.
- Dungeon loot and town state are lost.

### Companions

If a companion reaches zero HP:

- The companion dies by default.
- An active item, essence, ability, or other countermeasure may prevent or reverse death.
- The countermeasure must be visible and unambiguous.
- The exact recovery or re-recruitment behavior is reserved for 06 Party & Adventurer's Guild.

## Damage and defense

The final formulas for damage and defense are not specified.

Required design goals:

- Damage outcomes should be understandable.
- Armor, resistance, evasion, or mitigation should not act invisibly.
- Random variation should not dominate tactical choices.
- The same situation should produce predictable rules for the player.

## Turn budget

Every combat action and round takes place within the dungeon turn budget.

The turn budget rules must preserve the following:

- Remaining turns are always visible.
- Bank-and-extract decisions are possible.
- Combat can consume the same turn budget as movement.
- The timer can create meaningful risk without punishing a player for learning.
- The end result can be completed and legible.

The exact cost of movement, abilities, waiting, interactions, and rifts belongs in 05 Dungeon
Structure and the later balance document.

## Combat requirements

1. A normal round shall begin with the main character.
2. All companions shall act after the main character and before enemies.
3. All enemies shall act after the companion phase.
4. Override priority exceptions shall be explicit and limited.
5. Range, line of sight, and area coverage shall be readable before confirmation.
6. Enemy intent affecting the party shall be visible or determinable.
7. Main-character death shall delete the save.
8. Companion death shall require a zero-HP rule and any active countermeasure to be shown.
9. The turn budget shall remain visible throughout combat.
