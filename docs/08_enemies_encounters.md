# Enemies & Encounters

> **Status:** v0.1 — high-level design
> **Related docs:** 03 Systems Overview, 04 Turn & Combat, 05 Dungeon & Exploration,
> 07 Progression & Essence

## Purpose and scope

This document describes the role of enemies and encounters at a high level. Enemy species,
abilities, statistics, AI rules, and encounter-by-encounter details belong in later design
documents.

For the initial scope, enemies appear in the dungeon. Combat during town quests—such as
confronting or capturing a criminal—is a possible future expansion, not part of the current
enemy scope.

Dungeon enemies and encounters take inspiration from Dungeon Crawl Stone Soup (DCSS), but the
details must be designed for this game's party-based combat, command profiles, and turn budget.

## Where enemies appear

Enemy populations are associated with dungeon floors, branches, and special areas. A location's
theme and danger should be reflected in the kinds of enemies encountered there.

The floors themselves are authored and static, not randomly generated. Their fixed layouts
support deliberate art direction, atmosphere, and planned story events. Selected DCSS-style
vaults may be added to a floor in some dungeon instances and omitted in others. Vaults provide
curated variations within an otherwise authored floor.

The exact enemy placement rules for ordinary floor encounters and vaults are deferred to
detailed design.

## Enemy generation and summoning

Enemy presence may arise through multiple high-level paths:

- Placed as part of an authored floor or a vault.
- Summoned through a deliberate player or party action.
- Summoned accidentally as a consequence of an action, interaction, or other dungeon event.
- Created by an enemy ability or encounter effect.

Purposeful and accidental summoning are both intended possibilities. The summoning methods,
warning rules, duration, persistence, and relationship to experience and essence drops remain
undecided.

## Enemy identities and encounter roles

Enemies should have distinct, memorable tactical identities. Encounter variety should come
primarily from different abilities and interactions, not only from increasing health or damage.

Possible broad roles include:

- **Melee threats:** Pressure the party at close range and contest positioning.
- **Ranged threats:** Challenge line of sight, cover, and movement.
- **Controllers:** Restrict movement or actions, or otherwise change the party's options.
- **Support enemies:** Strengthen, heal, or protect other enemies.
- **Summoners:** Add creatures or hazards to the encounter.
- **Area threats:** Make particular tiles or routes dangerous.
- **Ambushers:** Exploit concealment or limited vision.
- **Durable threats:** Hold space or demand sustained attention.
- **Special or unique enemies:** Provide memorable encounters with distinctive abilities or
  narrative significance.

These are design categories, not a required roster. A single enemy may combine more than one
role.

## Encounter difficulty and pacing

Dungeon danger increases as the party advances, but difficulty should not rise only through
larger enemy statistics. It may also increase through enemy abilities, combinations, terrain,
hazards, and encounter situations.

Not every encounter must be calibrated as a fair fight that the party is expected to defeat.
Some encounters may be unusually dangerous, especially in optional areas or vaults. They must
still be understandable enough that players can assess the danger and make an informed choice
to engage, reposition, use resources, or retreat where possible.

The turn budget connects encounter design to exploration: a fight costs time as well as health
and resources. Combat and summoning should therefore contribute to the choice between pressing
deeper and preserving what the party has secured.

## Awareness and encounter escalation

DCSS uses sleep, awareness, and noise to let actions affect nearby enemies and potentially draw
additional threats into a fight. This is a useful reference for making an encounter extend
beyond the enemies initially visible.

Whether this game will use noise propagation, sleeping enemies, or other awareness systems is
not decided. If used, these systems should create understandable consequences and remain
consistent with party-based combat and the game's vision-range rules.

## Special encounters

The game may use special or unique enemies as memorable encounters or boss-like threats. Such
enemies could be tied to authored floors, branches, vaults, story events, or rifts.

Whether special enemies are guaranteed, optional, repeatable, or unique to a run is not yet
specified. Rift bosses are already part of the dungeon concept and are covered in
05 Dungeon & Exploration; their specific mechanics belong in later encounter design.

## Experience and essences

The game's progression rules differ from DCSS:

- A character gains experience for killing a monster species for the first time.
- That character does not gain first-kill experience again from additional monsters of that
  species.
- Each party member has an individual first-kill history, so one kill can award experience to
  some party members but not others.
- Most monsters have a chance to drop an essence unique to their species.

These first-kill experience and essence rules are part of this game's design and are not replaced
by DCSS's experience model. The exact handling of summoned monsters for first-kill experience,
essence drops, and species identity remains to be decided.

## Party-based adaptation

DCSS is primarily a single-character combat experience. This game uses a party of up to five
characters early in the story, with a possible increase to six later.

Enemy and encounter design must account for:

- The main character acting before companions in the normal party round.
- Companions following command profiles unless overridden.
- Override commands that may sometimes change a party member's turn priority.
- The risk of companion death and main-character save deletion.
- Clear communication of threats across multiple party members.

Encounter rules should be developed for this game's party systems rather than copied directly
from a single-character game.

## Design principles

- **Place-based identity:** Floors, branches, vaults, and rifts should have recognizable enemy
  populations.
- **Authored atmosphere:** Enemy placement should reinforce each static floor's art direction
  and story purpose.
- **Tactical variety:** Different abilities and combinations should create meaningful decisions.
- **Readable danger:** Give players fair information about threats and their likely consequences.
- **Consequential actions:** Combat, noise if used, and summoning can affect the wider encounter.
- **Distinct progression:** Preserve first-kill-per-species experience and species-specific
  essences as this game's own systems.
- **Party-aware design:** Build encounters for companion profiles, overrides, and multi-actor
  threats.

## Questions for later detail

- How are ordinary enemies placed on each authored floor?
- How do optional vaults affect the floor's enemy population and difficulty?
- What actions or events can purposefully or accidentally summon monsters?
- Do summoned monsters persist, and can they award first-kill experience or drop essences?
- Does the game use noise, sleeping enemies, or another awareness and escalation system?
- How are enemy populations and danger distributed across the 15 floors and branches?
- Which enemy roles and species are needed for the initial playable scope?
- How are named or unique enemies used, and are they one-time encounters?
- What makes an enemy's intent and dangerous ability readable to the party?
- How do enemies target, respond to, or get distracted by different party members?
- Are rift enemies and rift bosses governed by special encounter rules?
