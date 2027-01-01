# Town & Between-Run Progression

> **Status:** v0.1 — high-level design
> **Related docs:** 01 Pillars & Vision, 03 Systems Overview, 05 Dungeon & Exploration,
> 06 Player Character & Party, 07 Progression & Essence, 09 Loot & Equipment,
> 13 World & Narrative

## Purpose and current scope

The town is the party's base between dungeon runs. Its initial gameplay scope is to provide
enough services for the player to:

- Cash in dungeon loot.
- Acquire upgrades.
- Recruit and manage party members.
- Prepare for the next dungeon run.

The town contains multiple locations, occupations, and communities, but the first design pass
focuses on supporting the between-run loop. Detailed plot integration, named characters,
individual quests, and a complete town layout will be planned later.

Town is an absolute monarchy under a King, with a Privy Council that advises but does not
approve policy. Day-to-day administration uses a Crown bureaucracy, with defined civic roles
available to nobles; the King decides appointments, though noble houses may nominate candidates.
The City Guard has district commanders in a chain of command answering to the King and is separate
from the Royal Army and noble household troops. District courts and a higher town court handle
local justice. The proposed succession law, noble hierarchy, military structure, and further
government details are documented in 13 World & Narrative.

The Crown bureaucracy includes fourteen planned District Administrative Offices, which handle
local administration and tax collection, and a Records & Census office that maintains citizen
age and coming-of-age records. The fourteen-office count has not yet been reconciled with the
town's current district map.

## The town as a living city

Only a small portion of the population consists of adventurers who enter the dungeon. Most
citizens have other occupations, including baking, government administration, blacksmithing,
commerce, and other trades.

The town is also expected to be a major narrative setting, with many plot points and events
eventually taking place there. The specific plots, characters, and event progression are outside
the current high-level service design.

The setting establishes that living beings cannot leave town, that the Dungeon is its unique
source of valuable Dungeon goods, and that mana stones back local currency and can be
transmuted into necessities. Town also has a separate settlement beneath it, provisionally
called Below Town. These world rules are detailed in 13 World & Narrative.

## High-level city structure

The planned city layout has three broad layers:

1. A central area containing the royal palace and noble residential district.
2. A belt of four districts surrounding the center.
3. Eight outer districts surrounding the belt; these are the largest districts by land area.

At the northern and southern edges of the city are gates leading outside the city. The city edge
also has six Holy Lands, spaced approximately around the perimeter. Together the two gates and
six Holy Lands form eight notable edge locations.

Each race except Draconians has a Holy Land, corresponding to the six planned non-Draconian
races. One Holy Land is abandoned. Its history and narrative significance are intentionally
reserved for a later plot design. At the beginning of the game, all nobles are humans or
Draconians; most are human. Broader race and political context is documented in
13 World & Narrative.

This is a structural concept, not a finalized map. Exact boundaries, routes, building placement,
district names, and visual design will be developed later.

## Locations and services

The town includes, at a high level:

- **Adventurer's Guild:** A Crown bureaucracy institution that handles recruitment and party
  services and is the only legal buyer of mana stones. Party registration is persistent but not
  legally required to enter the Dungeon; it is used by the Dimension Square Inspection Office
  and required for some Guild services. First-time adventurers may enter without registration
  and are registered when they return to cash out mana stones. Registration is practically
  important for substantial mana-stone earnings and standard entry documents on later
  expeditions.
- **Dimension Square Inspection Office:** A standalone Crown agency that manages monthly
  Dimension Square openings, entry documents, and explorer ID tags. It administers access rules
  set by the King and uses Guild party-registration records for ordinary entry administration.
- **Temple:** A location for religious or spiritual services, including the expensive removal of
  a character-bound essence.
- **Holy Lands:** Race-specific communities and locations; access is restricted to members of
  the corresponding race.
- **Blacksmiths:** Equipment-related services and purchases. They may buy loot within their
  specialty, such as weapons and armor.
- **Merchants:** Broad commerce services; they may buy many kinds of loot, subject to limits.
- **Appraisers:** A possible service for learning the identity or properties of uncertain items.
- **Inns:** Lodging and other services to be determined.
- **City guard:** A city institution and possible future source of town events or quests.
- **Auction house:** A commerce location available only to members.

These are high-level roles rather than complete service specifications. The exact goods,
procedures, prices, eligibility, and limitations belong in later documents.

## Commerce rules

Only the Adventurer's Guild may legally purchase mana stones. Mana stones are a major source of
income and are sold to the Guild at the end of a dungeon run.

The Guild calculates adventurer payments by total mana-stone weight using a fixed value per unit
of weight, rather than a tier-by-tier price spread. Higher-tier stones weigh more and therefore
yield a higher payment. The established non-human exchange fee is the stated exception. The
Guild promptly sells purchased stones to the Treasury to replenish its payment funds, and also
earns revenue from paid adventurer services. Guild income pays its employee salaries and
operating costs; Guild employees such as clerks are distinct from adventurers. Exact Treasury
remittance prices and Guild service fees remain undecided.

Potential paid Guild services include recruitment, storage, training, registration, expedition
services, and the companionship spell. Registration is required for certain services, with the
exact list to be determined later.

The Guild offers a **companionship spell** that ensures registered party members appear together
when entering the Dungeon. Without the spell, adventurers are normally placed at random locations
on Floor 1. It may be purchased for one expedition or prepaid for a chosen term, such as six
months, to make it automatic during that period.

Blacksmiths and merchants may purchase other forms of loot, but each kind of vendor may have
limits based on its trade. For example, a blacksmith may buy weapons and armor, while a merchant
may buy a wider range of items.

The auction house requires membership to access. Membership eligibility, fees, auction rules,
and offered goods remain undecided.

## Race and status-based access

- A player may enter the noble district only if they are a noble or have an invitation.
- A Holy Land may be entered only by members of its corresponding race.
- Each race except Draconians has a Holy Land.
- Some additional town locations or services may be race-restricted.

These access rules define broad boundaries. The exact exceptions, invitation sources, service
eligibility, and effect on plot progression will be decided in detailed town and narrative
design.

## Between-run loop

After an expedition, the player uses town services to convert the run's results into preparation
for another attempt. The broad sequence is:

```text
Return from dungeon
  -> sell mana stones to the Adventurer's Guild
  -> sell eligible loot or seek services
  -> recruit or manage party members
  -> purchase or improve equipment
  -> use other available services
  -> prepare and enter the dungeon again
```

The player can use town locations and services while the main character's save remains active.
The exact ordering, time cost, and whether certain services advance town events are not defined.

## Save persistence and death

Town state persists across dungeon runs within the current save. If the main character dies, the
save is deleted and save-bound town state and progression are lost.

Some unlocks may potentially persist outside the save—for example, starting-character
benefits—but this exception is undecided. The design must distinguish save-bound progression
from any account-level unlocks before persistence rules are finalized.

## Design boundaries

### Initial town design includes

- Core services needed to sell loot, improve equipment, recruit and manage the party, and prepare
  for another run.
- A high-level city structure with a central noble area, four inner districts, eight outer
  districts, two exterior gates, and six race Holy Lands.
- Broad vendor roles and the rule that the Guild alone legally buys mana stones.
- Race- and status-based access at a high level.

### Deferred for later

- Detailed district layout, names, routes, architecture, and maps.
- Specific plot points, events, and named characters.
- Shop inventories, prices, purchase limits, and membership rules.
- Adventurer Rank thresholds and Guild procedures.
- The Temple's detailed services and essence-removal price.
- Inn, appraiser, city guard, and auction-house mechanics.
- The abandoned Holy Land's history and plot.

Combat in town quests, such as fighting or capturing a criminal, is a possible future expansion
and is not part of the current town gameplay scope.

## Questions for later detail

- Which services are available at the start, and which are unlocked?
- What can the player do at the inns and through appraisers?
- What membership does the auction house require, and what is traded there?
- How does Adventurer Rank progress and change Guild services?
- What loot can each merchant type legally or practically purchase?
- Are town services race-restricted beyond Holy Land access?
- Which unlocks, if any, persist after main-character death?
- When should town plot events be integrated into the between-run loop?
