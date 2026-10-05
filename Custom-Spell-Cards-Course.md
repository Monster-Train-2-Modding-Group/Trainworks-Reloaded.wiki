# Custom Spell Cards Tutorial Series

Welcome to the **Custom Spell Cards** tutorial series for Trainworks Reloaded! Rather than tackling every card feature at once, this guide is split into modular, recipe-style lessons. Each tutorial walks through building one complete, playable card while highlighting a distinct mechanic.

---

## Tutorial Path

| Part | Card Name | Core Concepts Introduced |
| :--- | :--- | :--- |
| **[Part 1: Basic Damaging Spell](Spell01-Basic-Damaging-Spell)** | Not Horn Break | JSON schema validation, basic card anatomy, traits, targeted damage, text placeholders, sprite & art loading. |
| **[Part 2: Status Effects & Rooms]((Spell02-Status-Effects)** | Give Everyone Armor | Applying status effects, room-wide targeting. |
| **[Part 3: Unit Stat Upgrades]((Spell03-Unit-Upgrades)** | Not Razorsharp Edge | Applying CardUpgrades to units, upgrade lifestimes (temporary, transient, permanent), reading upgrade values in card text. |
| **[Part 4: Dynamic Scaling Spells]((Spell04-Dynamic-Scaling)** | Play Other Cards | Stat-tracking Traits, Scaling upgrades. |
| **[Part 5: Unplayable Hand Triggers]((Spell05-Hand-Triggers)** | Pyre Sharpener | `CardTraitUnplayable`, CardTriggers, Pyre targeting. |
| **[Part 6: Conditionals & Card Pools]((Spell06-Conditionals-and-Pools)** | Hymnist Recruit | Chaining sequential effects, Conditional effect execution, spending gold, custom `card_pools` and pull weighting. |

---

## Prerequisites

Before beginning:
* Ensure your modding environment is set up with BepInEx, Trainworks Reloaded, and Conductor installed.
* Open your project in an editor that supports JSON schemas (such as VS Code) to get real-time validation and autocomplete.

Ready to begin? Head to **[Part 1: Basic Damaging Spell (Not Horn Break)]((Spell01-Basic-Damaging-Spell)**.