# D&D Encounter Balancer

A Python tool for building mechanically accurate D&D 5e and 5.5e characters and simulating encounter difficulty against SRD monsters. Built against both the 2014 and 2024 SRD rulesets from the ground up, with the goal of producing encounter math that reflects what actually happens at the table rather than what the official guidelines approximate.

---

## What This Is

Encounter balancing in D&D is harder than the official guidelines suggest. Difficulty ratings are notoriously unreliable, and the math behind them does not account for action economy, resource pools, or the compounding effect of class features at higher levels. This tool is an attempt to model encounters more honestly — starting from correctly built characters and working upward from there.

The project is being built in deliberate milestones. The character sheet generator is the foundation everything else depends on, and it gets finished and validated before anything is built on top of it.

---

## Milestone One — Character Sheet Generator

Character generation follows real SRD ruleset logic across all 20 levels. Class features, spell slots, cantrips, and equipment are accumulated correctly per level rather than approximated. Each class follows a curated level-up scheme based on optimal base builds for SRD classes, ensuring the output is structurally valid for encounter math rather than just aesthetically plausible as a character sheet.

**Current state:** 2014 Bard, Barbarian, and Fighter are complete under the curated generation scheme. Remaining 2014 classes and the full 2024 ruleset are in progress.

**Currently customizable:**
- Class
- Level

**Planned customization:**
- Race
- Spells and cantrips
- Armor and shields
- Weapons

Both the 2014 and 2024 SRD rulesets are in scope from the start. The ruleset logic is structured to support both from the ground up rather than retrofitting 5.5e support later.

---

## Planned Features

**SRD Monster Support**
Monster stat blocks are planned but not yet started. The focus is on character generation first — encounter math requires correctly built characters before monster data is worth integrating.

**Encounter Math**
The encounter simulation will start with a straightforward model: average maximum damage per action economy on each side, mapped against HP pools to calculate how many sustained rounds each group would last assuming equal damage distribution. From there the model will evolve toward more complex targeting logic, prioritizing high-value targets on both sides rather than assuming uniform distribution.

The user will be able to specify how many full combat rounds the encounter should last, giving the simulation a defined duration to balance around.

Both the encounter math and monster support are in the planning phase. The roadmap will be updated here as each milestone takes shape.

---

## Relationship to Other Projects

The character sheet generator is temporarily serving as the content layer for a separate API portfolio project during its current development phase. Once that showcase is complete, the generator returns here permanently as the foundation the encounter simulator builds on. It is being built to full SRD spec regardless — the temporary use case does not change the correctness requirements.

---

## Stack

Python. Both the 2014 and 2024 SRD rulesets are in scope from the start. Additional stack details will be documented here as the project progresses beyond the character sheet milestone.