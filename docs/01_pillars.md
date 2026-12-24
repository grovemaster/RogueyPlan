# Pillars & Vision

> **Status:** v0.2 — living document
> **Related docs:** 02 Concept, 14 Scope, 15 Open Questions

This document captures the non-negotiable identity of the game. Every other design decision
should be checked against these pillars. If a proposed mechanic conflicts with a pillar,
either the mechanic changes or the pillar is formally retired — we never quietly compromise.

## Game in one sentence
A tile-based, turn-based roguelike where you lead a small party of companions into a dungeon
that expires on a strict turn budget — survive long enough to escape with loot, gear up and
recruit in town, and go again. **If your main character dies, the save is gone.**

## The Pillars

### Pillar 1 — Tactical, legible turn combat
Every decision on the board should be readable at a glance: ranges, line of sight, initiative
order, and threat zones are visible. No hidden rolls. No fog over combat-relevant information
except genuine stealth.

**Implication:** UI must always surface distance to nearest enemy, AoE coverage, "who moves
next," and party HP at a glance.

### Pillar 2 — The party is the player, but the player is the anchor
You only directly control the main character. Everyone else acts from **command profiles** you
author, with optional real-time command overrides. **When the main character dies, the save is
gone.** Save-bound gold, gear, recruits, story progression, and town state are lost. Whether any
account-level unlocks, such as starting-character benefits, can persist is still undecided.

**Implication:** Profiles must be expressive enough to feel meaningful but simple enough to set
up in seconds. Command overrides must feel like a tactical power-up, not a punishment for
misconfiguring a profile. Every gold coin and every recruit is a *risk investment*, and the
player should feel that.

### Pillar 3 — The dungeon is on a timer
Every run is bounded by a **turn budget**. When it hits zero, the party is teleported back to
town, and the **save is preserved**. This is the "win" condition of a run: come back alive
with stuff.

**Implication:** Pacing is a first-class design constraint. Depth, loot, and difficulty must all
be tuned so a "good" run typically ends around 70–90% of budget spent.

### Pillar 4 — Town is where you become dangerous
The town is the meta-progression surface: selling, gear, recruitment, and preparation all happen
here. The dungeon is where you spend what you've built. **Town state persists across dungeon
runs until the main character dies.**

**Implication:** Town interactions must feel rewarding and visible. Every gold coin should
produce a tangible difference in the next run — and every run puts that investment at risk.

### Pillar 5 — Run structure is a complete experience
Each run (town → dungeon → town) should be self-contained enough that even short or failed runs
feel like a finished session. We do not rely on "one more run" as a substitute for a satisfying
single run.

**Implication:** Even a run that ends on turn 30 should feel like it had a beginning, middle,
and end.

## What this game IS
- **True permadeath.** Main character death = save deleted. No "next save" continuation.
  Whether any account-level unlocks exist outside the save remains undecided.
- **Soft recovery within a save.** NPCs who die in the dungeon can often be re-recruited in
  town. Gold and gear are preserved across runs until the main character dies.
- **Risk-forward meta progression.** Everything you build in town is wagered every time you
  enter the dungeon.

## What this game is NOT
- Not an open-world RPG. No overworld map.
- Not a real-time strategy. Strict turn-based.
- Not a build-collection game. Gear matters, but we do not aim for "10,000 builds."
- Not a co-op game. Single player only, even though the party is multiple actors.
- Not a soft-permadeath or roguelite. There is no "meta-currency" that survives a main character
  death. No New Game+.

## Target experience (emotional arc)
1. **Preparation** (town): calm, deliberate, light — but shadowed by the stakes.
2. **Early dungeon**: exploration, discovery, confidence.
3. **Mid dungeon**: pressure builds, budget ticking down, hard choices.
4. **Late dungeon / escape**: tension, reward, relief.
5. **Return to town**: satisfaction, planning the next loop, *aware* that one bad run wipes it.

## Success criteria
- A new player can complete their first full run within a single sitting, with or without a death.
- A returning player can name **at least three** different command profiles they've used and the
  situations where each was better.
- The turn budget feels meaningful: at least one run where the player chose to "bank and flee"
  vs. "go for one more room," and both felt legitimate.
- A main character death feels **earned and fair**, not arbitrary — the player can point to the
  decision or moment that caused it.
- A player who has been playing for 5+ hours should feel the weight of their save; a death
  should hurt.

## Open questions
- Do we want **multiple dungeons** (different themes / turn budgets / loot tables) in scope, or
  one dungeon with difficulty tiers?
- What is the **max party size** in practice? The system allows 1–5, but do we always allow 5,
  or do some companions require prerequisites?
- Is there a **narrative frame** (a reason the dungeon resets) or is the loop abstract / procedural?
- When a **recruited NPC dies** in the dungeon, is the loss *permanent for the save* or do they
  return to the recruitment pool? (Current assumption: they return, with a cooldown or story
  gate.)
