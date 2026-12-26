# Systems Overview

> **Status:** v0.1 — draft
> **Related docs:** 01 Pillars & Vision, 02 Core Concept, 04 Turn & Combat, 05 Dungeon & Exploration,
> 07 Progression & Essence, 11 Command Profiles & Overrides, 13 World & Narrative,
> 14 Scope, 15 Open Questions

## Purpose

This document describes how the game’s major systems interact at a high level. It is not a
complete specification for combat, dungeon generation, equipment, profiles, or balance.

Detailed rules belong in the relevant systems documents.

## Core systems

The game consists of six connected systems:

1. **Turn and combat system**
2. **Dungeon expedition system**
3. **Party and companion system**
4. **Essence and experience system**
5. **Loot and inventory system**
6. **Town and save-persistence system**

These systems are evaluated against the five pillars in 01 Pillars & Vision.

## System loop

```text
Enter town
  -> obtain or unlock recruitment and town capabilities
  -> recruit and equip party
  -> set companion command profiles
  -> enter dungeon
  -> spend turns exploring and fighting
  -> collect loot and essences
  -> choose between continued exploration and extraction
  -> reach the turn limit or die
  -> extract or lose the save
  -> sell and prepare gear
  -> begin the next expedition
```

The main character is the persistent player anchor. The player directly controls that character
and delegates most companion actions through command profiles.

## Turn system

The game is strictly turn-based. A normal combat round follows this priority:

1. The main character acts.
2. Each companion acts.
3. Enemies act.

This is a round order for the party and enemies, not necessarily a declaration of exact
turn-order behavior for every ability.

Special override commands may, under certain circumstances, cause an eligible party member to act
before the main character. Override timing and conditions will be defined in 04 Turn & Combat
and 11 Command Profiles & Overrides.

The detailed initiative, action point, speed, reaction, and interrupt rules are not specified
yet. The selected implementation must preserve the main pillar of legibility:

- The next actor or phase must be visible.
- Threatening actions must be readable.
- Override commands must not hide unexpected turn changes.

## Main character and party

Early in the story, party size ranges from one to five total characters, including the main
character. Later in the story, party size can increase to six total characters. The event that
unlocks the larger party and whether it applies to every party remain to be defined.

### Main character

The main character:

- Is controlled directly by the player.
- Acts before companions in the normal round order.
- Is the anchor of the save.
- Permanently deletes the save upon death.

### Companions

Companions:

- Are recruited through the Adventurer's Guild.
- Are made available from a pool whose breadth is determined by Adventurer Rank; some companions
  may also be unlocked through plot points.
- Act under command profiles.
- May receive direct override commands.
- Die if they reach zero HP.
- Have independent experience and essence slots.
- Can retain equipment and inventory only under rules defined in a later system document.

The detailed recruitment, dismissal, replacement, and companion-return process is reserved for a
later Adventurer's Guild specification.

Each character's progression is tracked and selected individually. For humans, class determines
the development tree; characters following the same class share its tree structure. Other
race-specific progression structures will be defined in their respective profiles. A qualifying
first kill of a monster species grants experience to party members who have not previously
killed that species; additional kills of that species do not grant that first-kill experience
again to the same character.

## Companion command profiles

Companions join with a reasonable build-appropriate default profile. Profiles combine quick
presets with customizable rules for role, positioning, target choice, resource use, and fallback
behavior. Companion personality quirks affect how profile behavior is carried out.

The player can assign party members preferred positions in a 3-by-3 formation. It expresses
intent rather than guaranteeing exact positioning: terrain, tactical needs, profiles, personality,
and overrides may move a companion from their assigned position.

Overrides are always available and can be configured to last for one action or a chosen number
of turns, up to the end of combat. A companion may be unable to physically fulfill an override.

Under specific circumstances, an override may cause a companion to act before the main
character. The exact turn-priority rules and behavior schema belong in
11 Command Profiles & Overrides and 04 Turn & Combat.

## Dungeon structure

The dungeon has 15 floors with branching routes. Every run begins on floor 1, and current
expedition design says the dungeon resets between runs. The world setting also establishes a
monthly opening and reset at nine Dimension Squares; this resets the Dungeon, not its
adventurers. All adventurers enter the same Dungeon, including those who use different Dimension
Squares, and may encounter one another. How the monthly reset relates to the between-run reset
remains unresolved. Runs may end on any floor when the turn budget expires; a party's strength
and decisions affect how far it can progress.

Floors are primarily authored, with selected randomly included or omitted elements such as
DCSS-style vaults. Some floors have branches that can be optional detours or alternate routes
forward. Floors and branches become more dangerous in varied ways and may have distinct themes,
enemies, hazards, and narrative roles.

Adjacent floors are connected by corresponding portals. Players can normally travel through
them in either direction, though an event may prevent travel. The final floor is floor 15, whose
narrative ending remains undecided.

Exploration offers secrets, story events, treasure, shortcuts, environmental challenges, and
other discoveries. Vision is limited by the party's range, with fog of war obscuring areas the
party cannot currently see.

### Rifts

Rifts are optional, high-risk, high-reward special dungeons that may appear on some floors in a
run. They contain special monsters and treasures, are primarily hand-authored, and may include
randomly included or omitted vaults.

Each rift ends with a rift boss. Defeating it opens the exit portal. A rift can be completed only
once per run. The dungeon timer does not extract the party from a rift: the party must complete
the rift to leave, with the intended stakes being completion or death.

The detailed floor, portal, branch, exploration, and rift rules belong in
05 Dungeon & Exploration.

## Time and extraction

Each run has a turn budget. As the party spends turns, the remaining budget is visibly reduced.

At zero turns during ordinary dungeon exploration:

1. Surviving party members are teleported back to town.
2. Collected loot and essences are preserved according to extraction rules.
3. Town state remains intact.
4. The run ends.

This automatic extraction does not remove a party from an entered rift. Rift completion is
required to exit; how the timer behaves around rifts remains to be defined. The player may also
choose to leave or otherwise extract under rules established later. The interface should support
a clear "bank and leave" decision when a return is possible.

## Combat

Combat is tile-based and turn-based.

The normal round sequence is:

```text
Main Character Phase
  -> Companion 1 Phase
  -> Companion 2 Phase
  -> Companion 3 Phase
  -> Companion 4 Phase
  -> Enemy Phase
  -> next round
```

Not every actor necessarily performs exactly one action, and exceptions may be introduced later
by abilities, reactions, speed, or status effects.

Combat information should be publicly readable where it affects decisions:

- Distance.
- Ranges.
- Line of sight.
- Area coverage.
- Initiative or round phase.
- Health.
- Threatening enemy actions.
- Active status effects.

Hidden rolls may support internal calculation, but the result of a decision must be observable
and combat information must not be misleading.

## Enemy content direction

Enemies are currently limited to the dungeon; combat in town quests is a possible future
expansion. Enemy and encounter design takes inspiration from Dungeon Crawl Stone Soup while
accounting for this game's party controls and turn structure.

Floors are static and authored, not procedurally generated. Their layouts support art direction,
atmosphere, and planned events. DCSS-style vaults may be included in some dungeon instances and
omitted in others. Enemy populations should have floor, branch, and special-area identities.

Enemies should have distinct tactical roles and create situational threats rather than relying
only on increasing statistics. Enemies may be placed in authored content or vaults, or summoned
through purposeful or accidental mechanics. Whether encounters use noise, sleeping enemies, or
other awareness and escalation systems remains undecided.

The game's first-kill-per-species experience rule remains in effect, with eligibility tracked
individually for each party member. Most monsters may drop a species-specific essence.
Summoned-monster eligibility for experience and essence drops remains to be decided.

Detailed archetypes, species, abilities, spawning rules, awareness, and encounter composition
belong in 08 Enemies & Encounters.

## Essence system

Most monsters have a chance to drop an essence unique to that monster's species.

An essence is consumed by a party member, with the consuming member gaining modifications from
that essence. The modification may include:

- Stat changes.
- Passive abilities.
- Active abilities.
- Limited or expanded capabilities.
- Game-altering advantages.
- Restrictions or disadvantages.

Essences are therefore intended to be meaningful transformations rather than ordinary
incremental loot.

### Essence capacity

- A character can have at most one bound essence per character level.
- A character may have anywhere from zero to that level's maximum number of essences.
- The maximum level, and thus maximum essence capacity, remains undecided.
- An essence can be consumed only if the party member has an available essence slot.
- A character may consume any essence regardless of the essence's power or the character's
  level, provided a slot is available.
- Removing an essence at a Temple frees that slot for another essence.
- The player must not be allowed to consume an essence without a clear display of consequences.

The following rules remain to be defined:

- The exact cost and process for Temple-based essence removal.
- Whether a removed essence is lost or can be recovered.
- Whether a party member can consume duplicates of the same essence.
- How unconsumed essences are carried or stored, and whether they stack.
- Whether enemy essences use a fixed table or include variants.
- Whether any race, class, or other restrictions apply to specific essences.

Essences are a progression system complementary to, and not a replacement for, race- or
class-based character development. Once consumed, an essence remains bound to the character
unless removed at a Temple in the city; removal is expensive.

## Experience system

Experience is discovery-based rather than strictly kill-count-based.

Rules:

- Killing a monster species for the first time grants experience.
- Killing additional monsters of the exact same species does not grant experience.
- Experience from a qualifying first kill is awarded to all applicable party members.
- Experience is tracked independently for each party member.
- A qualifying monster kill may grant experience to some party members but not others.

The confirmed eligibility basis is each character's own first-kill history for the monster
species. Other experience modifiers or eligibility restrictions have not been decided.

The system must show which species a character has previously encountered or defeated, and
whether an imminent kill is expected to award experience.

## Loot and equipment

The initial equipment model includes the following slots:

- Head.
- Chest.
- Left arm.
- Right arm.
- Gloves.
- Accessory 1.
- Accessory 2.
- Amulet.
- Pants.
- Feet.
- Main hand.
- Off hand.

Common item categories include weapons, armor, accessories, throwing items, potions, scrolls,
mana stones, crafting materials, and essences. Every defeated enemy, including summoned enemies,
drops a mana stone whose tier matches the enemy's tier. Mana stones are sold at the Adventurer's
Guild at the end of a dungeon run and are often the primary source of income. Mana stones are
distinct from chance-based monster essences.

All shops are in town; there are no dungeon shops. The final item categories, stacking,
identification, weight, and inventory rules require further refinement. Detailed item rules
belong in 09 Loot & Equipment.

## Town system

Town is persistent within the life of the save. It is where the party prepares for the next
dungeon run. Only a small portion of the city's population are dungeon adventurers; most
citizens have other occupations. The town is intended to host many plot points and events, though
specific plot content and character details are deferred.

The planned town functions include:

- Adventurer's Guild recruitment.
- Mana-stone sales; the Adventurer's Guild is the only legal buyer.
- Equipment purchases or upgrades.
- Selling other eligible loot to appropriate vendors.
- Loot storage.
- Companion management.
- Command-profile setup.
- Temple services, including expensive essence removal.
- Inns, Holy Lands, blacksmiths, merchants, appraisers, the city guard, and a membership-based
  auction house.
- Dungeon entry.
- Feature and town-service unlocking.

The high-level layout has a central palace/noble area, a surrounding belt of four districts,
eight larger outer districts, and eight notable points along the city's edge: two gates and six
Holy Lands. Each race except Draconians has a Holy Land; one is abandoned. The player may enter a
Holy Land only if they belong to its race. The noble area requires nobility or an invitation.
Some additional services or areas may be unlocked or race-restricted.

The initial town scope is to support cashing in loot, upgrading equipment, managing and
recruiting the party, and preparing for another dungeon run. Exact maps, plot points, named
characters, and service procedures belong in 10 Town & Between-Run Progression.

## Permadeath and save deletion

Save-bound town, gold, gear, recruits, progression, and unlocked content persist across dungeon
runs until the main character dies.

If the main character dies:

- The current save is deleted.
- The player cannot continue in town.
- Save-bound gold, gear, essences, recruits, progression, and town state are lost.
- No meta-currency or save backup preserves a partial continuation.
- Some account-level unlocks, such as starting-character benefits, may persist; whether any such
  unlocks exist remains undecided.

If a companion reaches zero HP:

- The companion dies.
- Any item or ability that prevents or reverses death at zero HP has not been confirmed.

## Cross-system dependencies

The systems are coupled in the following ways:

- Combat determines loot, essence drops, and experience discovery.
- Experience determines levels and essence capacity.
- Essences alter combat and exploration capabilities.
- Profiles determine how companions use abilities, equipment, and essences.
- Town equipment changes the party's combat and extraction capability.
- Time spent in combat and exploration determines whether the run succeeds or ends.
- The dungeon determines which enemies, branches, rifts, and loot are available.
- Main-character death invalidates the other persistent systems by deleting the save.

## Requirements

1. The game shall use a strict turn-based round system.
2. The main character shall act before companions in a normal round.
3. Enemies shall act after the full party phase.
4. Early-story party size shall range from one to five total characters; later it may increase
   to six total characters.
5. Companion actions shall be governed by command profiles unless overridden.
6. The dungeon shall contain multiple floors and branching routes.
7. Rifts may appear during a run and shall be completable at most once per run if present.
8. The turn budget shall trigger return to town at zero.
9. A qualifying monster kill shall grant experience based on that party member's species discovery.
10. A character's maximum number of bound essences shall equal their current level, with the
    maximum character level to be determined later.
11. An essence shall alter the consuming party member according to the essence's rules.
12. A companion shall die if they reach zero HP; no death-prevention or reversal mechanic is
    currently confirmed.
13. Town features shall be unlockable and may be race-restricted.
14. Main-character death shall delete the save.
