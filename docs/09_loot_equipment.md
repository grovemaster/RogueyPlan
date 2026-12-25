# Loot & Equipment

> **Status:** v0.1 — high-level design
> **Related docs:** 03 Systems Overview, 05 Dungeon & Exploration,
> 06 Player Character & Party, 07 Progression & Essence, 08 Enemies & Encounters,
> [10 Town & Between-Run Progression](10_town_between_runs.md),
> 12 Player Experience & Interface

## Purpose

This document defines the high-level role of dungeon loot, equipment, and consumable items.
Exact item lists, attributes, formulas, inventory limits, and economy values belong in later
specifications.

The design takes broad inspiration from Dungeon Crawl Stone Soup (DCSS): items provide
different tactical and defensive options, carry tradeoffs, and include a mix of predictable
rewards and uncertain discoveries. The implementation must account for a multi-character party,
the game's equipment slots, town-based shops, and the turn-budgeted expedition loop.

## Loot sources and role

Loot may be discovered in the dungeon as floor rewards, in optional vaults, or through enemy
encounters. Loot gives the party a reason to explore, supports adaptation to threats, and
provides rewards to bring back to town.

Loot should offer a variety of value:

- Immediate combat or survival options.
- Equipment upgrades and situational alternatives.
- Items whose purpose or properties may initially be uncertain.
- Economic value when sold in town.
- Essences, which are a separate character-progression resource.

The exact floor-level item placement and drop-generation rules are not defined here.

## Mana stones and expedition income

Every defeated enemy drops one mana stone, including enemies summoned purposefully or
accidentally in the dungeon.

- A mana stone's tier matches the defeated enemy's tier.
- For example, a tier 9 enemy drops a tier 9 mana stone.
- Mana stones can be sold to the Adventurer's Guild at the end of a dungeon run.
- Mana stones are often expected to be the player's primary source of income.

Mana stones are distinct from monster essences. A mana stone is an economic reward; an essence
is a chance-based species-specific progression item. Whether a particular enemy can also drop
an essence is governed by the essence rules.

The money value of each tier and exact end-of-run sale procedure remain to be defined.

## Equipment

Equipment is a major part of preparing the party in town and responding to dungeon threats.
Players may equip party members with better equipment at their discretion.

The current equipment slots are:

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

The model has more body slots than DCSS. DCSS armor principles can inform these slots: armor
provides protection, while heavier or more restrictive pieces may impose tradeoffs such as
reduced mobility, evasion, stealth, or access to other abilities. The exact tradeoffs and
whether they apply to particular slots remain open.

### Weapons

Weapons change how a character attacks. Broad weapon differences may include:

- Damage and accuracy.
- Attack speed or turn cost.
- Reach or area of effect.
- One-handed or two-handed use.
- Additional effects or elemental properties.
- Compatibility with character development, abilities, or equipment choices.

A weapon with higher damage should not automatically be the best choice for every character or
situation. Weapon proficiency, character build, and the opportunity cost of using a hand or
equipment slot may matter.

Unarmed combat may be possible even without an equipped weapon; its role and rules remain
undecided.

### Armor

Armor protects characters but may carry tradeoffs. Armor pieces could differ by protection,
weight, mobility, stealth, resistance, or compatibility with abilities.

The expanded armor-slot layout allows armor to be distributed across head, torso, arms, hands,
legs, and feet. Whether each slot contributes independently to protection, has unique secondary
effects, or is restricted by race or body type requires detailed design.

### Accessories

Accessories, including the two accessory slots and amulet slot, can provide specialized
benefits. Potential effects include attributes, defenses, resistances, utility, and abilities.

The distinction between accessory and amulet item categories, and which effects belong to each,
remains to be defined.

## Item qualities and special equipment

Ordinary equipment may have properties beyond its base type. Examples of possible modifiers
include:

- Enchantment that improves or changes base performance.
- A weapon property that adds an effect or damage type.
- A special armor or accessory property.
- A rare item's unique ability or combination of properties.

Rare equipment may be randomly generated or deliberately authored. Special items can have
benefits and drawbacks, so a rare item is not automatically a strict upgrade.

The frequency, identification, modification, and balance of enchanted or unique equipment remain
open for detailed design.

## Consumables and magical devices

Consumables and devices provide tactical options beyond equipped gear. Potential categories
include:

- Throwing items.
- Potions.
- Scrolls.
- Mana stones, as an economic drop and resource.
- Other limited-use or rechargeable devices.
- Crafting materials or other utility items, if included.

Potions and scrolls can provide varied effects. Wands or other magical devices may provide
limited charges or uses. These items should give players choices for survival, offense, escape,
or utility rather than functioning only as passive bonuses.

The exact categories, effects, charges, cooldowns, and usability rules are not specified.

## Identification and uncertainty

Some finds may be unidentified when discovered. Their identity or properties may become known
through use, appraisal, purchase, or another identification method.

This can make a find an informed risk rather than an immediately guaranteed upgrade. The
identification model should preserve useful information for planning and should not rely on
misleading interface presentation.

Which item categories can be unidentified, what information is shown before identification, and
how identification works are open decisions.

## Inventory and item handling

The final inventory model is undecided. Areas to define include:

- Capacity, weight, or encumbrance.
- Whether items stack and stack limits.
- How equipment, consumables, essences, and mana stones are separated or displayed.
- Whether items can be traded between party members during a run.
- Whether items can be dropped, lost, or destroyed in the dungeon.
- What is preserved on extraction and what is lost on main-character death.

Inventory handling should support a party without making routine item management overwhelm
tactical play.

## Town commerce

All shops are located in town, not in the dungeon. Shop purchases are part of between-run
preparation and operate alongside selling loot and mana stones at the Adventurer's Guild.

Town shops may offer selected equipment, consumables, or other goods. Their inventories,
availability, prices, and unlock rules belong in Town & Between-Run Progression.

## Design principles

- **Useful variety:** Items should create different combat, survival, and preparation options.
- **Meaningful tradeoffs:** Better protection or attack power may come with a cost.
- **Party-aware equipment:** Items should support different characters and party roles.
- **Reward exploration:** Vaults and optional routes can provide unusual or valuable finds.
- **Income with a clear source:** Mana stones provide a reliable core income stream from enemy
  encounters.
- **Keep progression systems distinct:** Mana stones are currency; essences modify characters.
- **Town-centered economy:** Shopping happens in town, not during dungeon exploration.

## Questions for later detail

- What is the value of each mana-stone tier, and can stones be used for anything besides selling?
- How are tier 9 and other enemy tiers defined?
- What loot can enemies drop besides mana stones and possible essences?
- What does each equipment slot contribute, and which slots have armor?
- What are weapon proficiency and unarmed combat rules?
- Which equipment tradeoffs apply, and how are they shown to players?
- Which item categories can be unidentified?
- Which item types stack, and are inventory capacity or weight limits used?
- What items survive extraction, companion death, or main-character death?
- Can gear or consumables be passed between party members during a run?
- How do town shops stock and price their goods?
