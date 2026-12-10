Descriptions on cards, triggers, upgrades, relics, and room modifiers support bracketed placeholder tags (such as `[effect0.power]` or `[trait0.status0.power]`). When the game renders text, it dynamically resolves these tags by walking the fields of the GameData and extracting the final value. It is important not to hardcode these values as the game will consider upgrades, traits, and other modifiers on the card when rendering this value. This page explains all of the substitution parameters.

---

## How Tag Resolution Works

Every replacement tag uses dot-notation to form a path starting from the **root GameData object** that owns the description (e.g., cards (`CardData`) , upgrades (`CardUpgradeData`), relics (`RelicData`), character_triggers (`CharacterTriggerData`), card_triggers (`CardTriggerEffectData`) or room_modifiers (`RoomModifierData`):

```text
[step1.step2.leafProperty]
```

* **Zero-Based Indexing:** Lists and arrays on data objects use a 0-based index suffix (e.g., `effect0` is the first effect, `effect1` is the second).
* **Legacy Aliasing:** Any segment starting with `paramint` is automatically treated as `power` (e.g., `[effect0.paramint]` resolves the same as `[effect0.power]`).
* **Dynamic Coloring:** When any modifier, relic, or status like **dualism** alters a value from its base amount, the UI automatically highlights the resolved number in green.

---

## Step 1: Starting GameData

What you can write as the first segment of a tag depends on which GAmeData owns the description key you are editing:

* **Card (`CardData` / `CardState`):** Can start with `effectN`, `traitN`, `triggerN`, or `upgradeN`.
* **Card Upgrade (`CardUpgradeData` / `CardUpgradeState`):** Can start with `effectN`, `traitN`, `statusN`, `charactertriggerN`, `triggereffectN`, `roommodifierN`, or directly with an **Upgrade Leaf Property** (e.g., `[bonusdamage]`).
* **RelicData (`RelicData`):** Can start with `effectN`, `statusN`, `upgrade`, `triggerN`, or directly with a **Standard Power Leaf Property** (e.g., `[power]`).
* **Character Trigger (`CharacterTriggerData`):** Can start with `effectN`, `upgrade`, or directly with `[power]` / `[powerabs]`.
* **Card Trigger (`CardTriggerEffectData`):** Can start with `effectN`, `triggereffectN`, or `upgrade`.
* **Room Modifier (`RoomModifierData`):** Can start with `effectN`, `statusN`, `upgrade`, or directly with `[power]`, `[secondarypower]`, or `[powerabs]`.

---

## Step 2: Traversing Fields

Once you select a starting field, you can chain additional dot-separated segments to step deeper into nested data structures before reaching a leaf property.

| Field Type | Tag Syntax | Available Nested Steps |
| :--- | :--- | :--- |
| **Effect** (`CardEffectData`) | `effectN` | `statusN`, `upgrade`, `effectcardname`, `unboxedcardname`, or **Standard Power** leaf |
| **Trait** (`CardTraitData`) | `traitN` | `statusN`, `upgrade`, or **Standard Power** leaf |
| **Card Trigger** (`CardTriggerEffectData`) | `triggerN` | `effectN`, `triggereffectN`, `upgrade`, or **Standard Power** leaf |
| **Trigger Effect** (`CardTriggerData`) | `triggereffectN` | `effectN`, `triggereffectN`, `upgrade`, or **Standard Power** leaf |
| **Character Trigger** (`CharacterTriggerData`) | `charactertriggerN` | `effectN`, `upgrade`, or **Standard Power** leaf |
| **Card Upgrade** (`CardUpgradeData`) | `upgradeN` (or `upgrade`) | `effectN`, `traitN`, `statusN`, `charactertriggerN`, `triggereffectN`, `roommodifierN`, or **Upgrade** leaf |
| **Room Modifier** (`RoomModifierData`) | `roommodifierN` | `effectN`, `statusN`, `upgrade` (always index `0`), or **Standard Power** leaf |
| **Status Effect** (`StatusEffectStackData`) | `statusN` | **Terminal only** — must be followed immediately by a **Standard Power** leaf |

---

## Step 3: Leaf Properties

The final segment in a path extracts the actual number or text displayed to the player.

### Standard Power Properties
Used at the end of Effects, Traits, Triggers, Room Modifiers, Relics, and Status Effects:

* **`power`** *(alias: `paramint`)* — Extracts the primary integer value (`param_int` on effects/traits/relics/rooms, `count` on status effects, or `trigger_At_threshold` on character triggers). Automatically includes modifiers, relic adders, and **dualism** doubling.
* **`secondarypower`** — Extracts the secondary integer parameter (`param_int_2` on effects, traits, room modifiers, and relics). Does not trigger modified text coloring.
* **`tertiarypower`** — Extracts the third integer parameter (`param_int_3` on effects and traits). Does not trigger modified text coloring.
* **`powerabs`** — Extracts the absolute value of `power`.
* **`power_unmodified`** — Extracts the base `param_int` or status effect stack count before any adjustments are applied.
* **`power_noadders`** — *(Status Effects only)* Extracts the stack count excluding relic/card stack adders, while still respecting dualism.
* **`minpower`** — *(Effects & Relics)* Extracts `param_min_int`.
* **`maxpower`** — *(Effects & Relics)* Extracts `param_max_int`.
* **`statusmultiplier`** — *(Traits only)* Used specifically by `CardTraitScalingAddStatusEffect` to display `paramInt * modifiedStacks`, when an X-Stack can be applied (Doublestack, Triplestack, or Quadrastack).
* **`pyrehealthpower`** — *(Relics only)* Looks up the equipped Pyre's upgrade HP bonus using `param_int_2`.
* **`pyreattackpower`** — *(Relics only)* Looks up the equipped Pyre's upgrade Attack bonus using `param_int_2`.

### Card Upgrade Properties
Used when the path ends on a `CardUpgradeData` (e.g., `[upgrade0.bonusdamage]` or `[bonusdamage]` on an upgrade's own description):

* **`bonusdamage`** — Attack bonus granted by the upgrade.
* **`bonushp`** — Max HP bonus granted by the upgrade.
* **`unhealedbonushp`** — Current/unhealed HP bonus granted by the upgrade.
* **`costreduction`** — Ember cost reduction amount (positive reduces cost, negative increases it).
* **`costreductionabs`** — Absolute value of the Ember cost reduction.
* **`bonusheal`** — Healing bonus granted by the upgrade.
* **`bonussize`** — Capacity/size modification granted by the upgrade.
* **`bonusequipment`** — Equipment limit bonus granted by the upgrade.

### Special Text Substitutions
* **`effectcardname`** — Must follow an `effectN` (e.g., `[effect0.effectcardname]` or `[trigger0.effect0.effectcardname]`). Resolves to the localized name of the card assigned to `paramCardData` on that effect.
* **`unboxedcardname`** — Used on effects that unbox stored units (such as Jack-in-the-Box / Small Box effects). Resolves to a newline-separated, parenthesized list of the boxed card titles, or the localized exhausted message if empty.
* **`[x]`** — Standalone tag (no dot path). Renders the X-cost icon (`<sprite name="Xcost">`), or `(<sprite name="Xcost">+N)` in green if relics, rooms, or card modifiers alter the X-cost.


---

## Standard String & Sprite Replacements

In addition to dynamic property paths, there's also static bracketed tags with formatted keywords, icons, and sprites. Note that `[x]` is also handled dynamically if relics, room modifiers, or card modifiers alter X-cost reduction.


| Tag                      | Replacement Value                |
|--------------------------|----------------------------------|
|[ability]                 |<b>Ability</b>                    |
|[action]                  |<b>Action</b>                     |
|[advance]                 |<b>Advance</b>                    |
|[animus]                  |Animus                            |
|[annihilate]              |<b>Purge</b>                      |
|[armor]                   |<b>Armor</b>                      |
|[ascend]                  |<b>Ascend</b>                     |
|[attack]                  |<sprite name="Attack">            |
|[attuned]                 |<b>Attuned</b>                    |
|[automaton]               |Construct                         |
|[avarice]                 |<b>Avarice</b>                    |
|[battleonly]              |<nobr>battle-only</nobr>          |
|[blight]                  |Blight                            |
|[buff]                    |<b>Buff</b>                       |
|[burnout]                 |<b>Burnout</b>                    |
|[burst]                   |<b>Burst</b>                      |
|[capacity]                |<sprite name="Capacity">          |
|[celebrate]               |<b>Celebrate</b>                  |
|[chained]                 |<b>Chained</b>                    |
|[coin]                    |<sprite name="Gold">              |
|[conduit]                 |<b>Conduit</b>                    |
|[consume]                 |<b>Consume</b>                    |
|[cooldown]                |<b>Cooldown</b>                   |
|[corrupt]                 |<sprite name="ChargedEchoes">     |
|[corruption]              |<b>Corruption</b>                 |
|[corruptionaddedtriggered]|Inspire!                          |
|[corruptpoison]           |<b>Reap</b>                       |
|[craft]                   |<b>Craft</b>                      |
|[damageshield]            |<nobr><b>Damage Shield</b></nobr> |
|[dazed]                   |<b>Dazed</b>                      |
|[deathwish]               |<b>Deathwish</b>                  |
|[debuff]                  |<b>Debuff</b>                     |
|[decay]                   |<b>Decay</b>                      |
|[demon]                   |Demon                             |
|[deploy]                  |<b>Deployment</b>                 |
|[deployable]              |<b>Deployable</b>                 |
|[deploymentember]         |<sprite name="DeploymentEmber">   |
|[deployphase]             |<b>Deployment Phase</b>           |
|[descend]                 |<b>Descend</b>                    |
|[devotion]                |<b>Devotion</b>                   |
|[devotionlevel]           |<b>Monolith Level</b>             |
|[devotionlevels]          |<b>Monolith Levels</b>            |
|[difficulty1]             |<b>Bloom</b>                      |
|[difficulty2]             |<b>Tangle</b>                     |
|[difficulty3]             |<b>Overgrowth</b>                 |
|[dormant]                 |<b>Dormant</b>                    |
|[dragonshoard]            |<b>Dragon's Hoard</b>             |
|[dragonshoardicon]        |<sprite name="DragonsHoard">      |
|[draw]                    |Draw                              |
|[duality]                 |<b>Dualism</b>                    |
|[eaten]                   |<b>Eaten</b>                      |
|[elite]                   |<b>Elite</b>                      |
|[ember]                   |<sprite name="Ember">             |
|[emberdrain]              |<b>Emberdrain</b>                 |
|[emptycorrupt]            |<sprite name="CorruptionSlot">    |
|[endless]                 |<b>Endless</b>                    |
|[endofturntriggered]      |End of Turn!                      |
|[enhance]                 |<b>Enhance</b>                    |
|[ephemeral]               |<b>Ephemeral</b>                  |
|[equipped]                |<b>Equipped</b>                   |
|[etchtriggered]           |Etch!                             |
|[explosive]               |<b>Explosive</b>                  |
|[extension]               |<b>Extension</b>                  |
|[extinguish]              |<b>Extinguish</b>                 |
|[extinguishtriggered]     |Extinguish!                       |
|[feed]                    |<b>Gorge</b>                      |
|[forge]                   |<b>Forge</b>                      |
|[forgepoint]              |<b>Forge Point</b>                |
|[forgepoints]             |<b>Forge Points</b>               |
|[fragile]                 |<b>Fragile</b>                    |
|[freeze]                  |<b>Frozen</b>                     |
|[frostbite]               |<b>Frostbite</b>                  |
|[full]                    |<b>Full Moon</b>                  |
|[fullmoon]                |<b>Full Moon</b>                  |
|[funguy]                  |<b>Funguy</b>                     |
|[golem]                   |Hollow                            |
|[gorge]                   |<b>Gorge</b>                      |
|[gorgetriggered]          |Gorge!                            |
|[graft]                   |<b>Graft</b>                      |
|[halfbreak]               |<size=35%><br><br></size>         |
|[harvest]                 |<b>Harvest</b>                    |
|[harvesttriggered]        |Harvest!                          |
|[haste]                   |<b>Haste</b>                      |
|[hatch]                   |<b>Shell</b>                      |
|[hatched]                 |<b>Hatch</b>                      |
|[heal_immune]             |<b>Heartless</b>                  |
|[health]                  |<sprite name="Health">            |
|[heavy]                   |<b>Heavy</b>                      |
|[hellborneharvest]        |<b>Hellborne Harvest</b>          |
|[hittriggered]            |Revenge!                          |
|[hivemind]                |<b>Hivemind</b>                   |
|[horde]                   |<b>Horde</b>                      |
|[immobile]                |<b>Immobile</b>                   |
|[imp]                     |Imp                               |
|[incant]                  |<b>Incant</b>                     |
|[incanttriggered]         |Incant!                           |
|[inert]                   |<b>Inert</b>                      |
|[infested]                |<b>Infested</b>                   |
|[infused]                 |<b>Infused</b>                    |
|[inherent]                |<b>Intrinsic</b>                  |
|[juice]                   |<b>Doublestack</b>                |
|[juice3]                  |<b>Triplestack</b>                |
|[juice4]                  |<b>Quadrastack</b>                |
|[junk]                    |<b>Scourge</b>                    |
|[lifesteal]               |<b>Lifesteal</b>                  |
|[mageblade]               |<b>Mageblade</b>                  |
|[magicpower]              |<nobr><b>Magic Power</b></nobr>   |
|[malaise]                 |<b>Malaise</b>                    |
|[manifest]                |<b>Manifest</b>                   |
|[mass]                    |<b>Mass</b>                       |
|[meleeweakness]           |<nobr><b>Melee Weakness</b></nobr>|
|[mix]                     |<b>Mix</b>                        |
|[mooncycle]               |<b>Mooncycle</b>                  |
|[moonlit]                 |<b>Full Moon</b>                  |
|[moonshade]               |<b>New Moon</b>                   |
|[multistrike]             |<b>Multistrike</b>                |
|[mute]                    |<b>Mute</b>                       |
|[new]                     |<b>New Moon</b>                   |
|[newmoon]                 |<b>New Moon</b>                   |
|[onturnbegintriggered]    |Action!                           |
|[overpowered]             |<b>Overpowered</b>                |
|[pain]                    |<b>Pain</b>                       |
|[permafrost]              |<b>Permafrost</b>                 |
|[persistent]              |<b>Persistent</b>                 |
|[phase]                   |<b>Phase</b>                      |
|[piercing]                |<b>Piercing</b>                   |
|[postcombat]              |<b>Resolve</b>                    |
|[powerup]                 |<b>Powerup</b>                    |
|[propagate]               |<b>Propagate</b>                  |
|[punish]                  |<b>Punish</b>                     |
|[purified]                |<b>Purified</b>                   |
|[pyrebound]               |<b>Pyrebound</b>                  |
|[pyregel]                 |<b>Pyregel</b>                    |
|[pyrehealth]              |<sprite name="PyreHealth">        |
|[pyrestain]               |<b>Pyrestain</b>                  |
|[quick]                   |<b>Quick</b>                      |
|[rage]                    |<b>Rage</b>                       |
|[raise]                   |<b>Reform</b>                     |
|[rally]                   |<b>Rally</b>                      |
|[rallytriggered]          |Rally!                            |
|[reanimated]              |<b>Reanimated</b>                 |
|[refined]                 |<b>Refined</b>                    |
|[regen]                   |<b>Regen</b>                      |
|[rejuvenate]              |<b>Rejuvenate</b>                 |
|[rejuvenatetriggered]     |Rejuvenate!                       |
|[reserve]                 |<b>Reserve</b>                    |
|[resolve]                 |<b>Resolve</b>                    |
|[resolvetriggered]        |Resolve!                          |
|[respite]                 |A Brief Respite                   |
|[retain]                  |<b>Holdover</b>                   |
|[retreat]                 |<b>Retreat</b>                    |
|[revenge]                 |<b>Revenge</b>                    |
|[revengetriggered]        |Revenge!                          |
|[revive]                  |                                  |
|[rooted]                  |<b>Rooted</b>                     |
|[sacrifice]               |<b>Sacrifice</b>                  |
|[salvage]                 |<b>Salvage</b>                    |
|[sap]                     |<b>Sap</b>                        |
|[scourget1]               |<b>Chime of Despair</b>           |
|[scourget2]               |<b>Discordant Toll</b>            |
|[scourget3]               |<b>Resonant Ruin</b>              |
|[scrap]                   |<b>Scrap</b>                      |
|[shift]                   |<b>Shift</b>                      |
|[shroom]                  |<b>Shroom</b>                     |
|[silence]                 |<b>Silence</b>                    |
|[siphon]                  |<b>Siphon</b>                     |
|[size]                    |<sprite name="Capacity">          |
|[slay]                    |<b>Slay</b>                       |
|[slaytriggered]           |Slay!                             |
|[smelt]                   |<b>Smelt</b>                      |
|[snack]                   |Morsel                            |
|[soul]                    |<b>Soul</b>                       |
|[soulscourge]             |<b>Tivi's Scourge</b>             |
|[spark]                   |<b>Fuel</b>                       |
|[spawn]                   |<b>Spawn</b>                      |
|[spellshield]             |<nobr><b>Spell Shield</b></nobr>  |
|[spellweakness]           |<nobr><b>Spell Weakness</b></nobr>|
|[spikes]                  |<b>Spikes</b>                     |
|[splitter]                |Splitter                          |
|[stasis]                  |<b>Stasis</b>                     |
|[stealth]                 |<b>Stealth</b>                    |
|[steelguard]              |<b>Steelguard</b>                 |
|[strike]                  |<b>Strike</b>                     |
|[striketriggered]         |Strike!                           |
|[stygianblessing]         |<b>Shard</b>                      |
|[summon]                  |<b>Summon</b>                     |
|[suppressed]              |<b>Suppressed</b>                 |
|[sweep]                   |<b>Sweep</b>                      |
|[tenacious]               |<b>Tenacious</b>                  |
|[timebomb]                |<b>Timebomb</b>                   |
|[titanite]                |<b>Titanite</b>                   |
|[titanskin]               |<b>Titanskin</b>                  |
|[tomb]                    |Tomb                              |
|[tooltipUpgradeIcon]      |◇                                 |
|[trample]                 |<b>Trample</b>                    |
|[trigger]                 |<b>Trigger</b>                    |
|[troop]                   |<b>Troop</b>                      |
|[undying]                 |<b>Reanimate</b>                  |
|[unstable]                |<b>Unstable</b>                   |
|[valor]                   |<b>Valor</b>                      |
|[vanguard]                |<b>Vanguard</b>                   |
|[wane]                    |<b>Waning Moon</b>                |
|[waningmoon]              |<b>Waning Moon</b>                |
|[wax]                     |<b>Waxing Moon</b>                |
|[waxer]                   |Waxer                             |
|[waxingmoon]              |<b>Waxing Moon</b>                |
|[wickless]                |Wickless                          |
|[witherbloom]             |<b>Witherbloom</b>                |
|[x]                       |<sprite name="Xcost">             |
|[zeal]                    |<b>Zeal</b>                       |


---

## Examples

| Description Text | How It Resolves |
| :--- | :--- |
| `Deal [effect0.power] damage.` | Reads `param_int` from the first `CardEffectData` on the card, applying spell power and relic modifiers. |
| `Apply [effect0.status0.power] [status0].` | Reads the stack count of the first status effect on `effect0`, automatically doubling it if the card/unit has **Dualism**. |
| `Add a [effect0.effectcardname] to your hand.` | Displays the localized name of the `CardData` set in `effect0`'s `param_card` field. |
| `Gain +[effect0.upgrade.bonusdamage] [attack] and +[effect0.upgrade.bonushp] [health].` | Steps into the `CardUpgradeData` attached to `effect0` and pulls its Attack and HP bonuses. |
| `Gain +[effect0.upgrade.bonusdamage] [attack].` | On a unit's Character Trigger, steps into its first `CardEffectData`, then into its `param_upgrade`, and reads `bonusDamage`. |
| `Deal [effect0.minpower] to [effect0.maxpower] damage.` | Reads `param_min_int` and `param_max_int` from `effect0`. |

---

## Troubleshooting & Gotchas

* **`-1` appearing in card text:** If a path successfully reaches an object, but you ask for a leaf property that object type does not support (for example, `[charactertrigger0.secondarypower]` or `[effect0.bonusdamage]`), the game outputs `-1` instead of throwing an error.
* **`[status0.power]` failing on a card:** Statuses on cards live inside effects or traits, not on the card root. Use `[effect0.status0.power]` or `[trait0.status0.power]`. Root-level `[status0.power]` only works on `CardUpgradeData`, `RoomModifierData`, and `CardTraitData`.
* **Empty output for `effectcardname`:** Name lookups only work if the path starts with `effectN` or `triggerN`. Calling `[trait0.effectcardname]` or `[upgrade0.effectcardname]` will resolve to an empty string.
