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

| Tag | Replacement Value |
| :--- | :--- |
| `[rage]` | `<b>Rage</b>` |
| `[enhance]` | `<b>Enhance</b>` |
| `[ember]` | `<sprite name="Ember">` |
| `[deploymentember]` | `<sprite name="DeploymentEmber">` |
| `[draw]` | `Draw` |
| `[ascend]` | `<b>Ascend</b>` |
| `[descend]` | `<b>Descend</b>` |
| `[attack]` | `<sprite name="Attack">` |
| `[burnout]` | `<b>Burnout</b>` |
| `[timebomb]` | `<b>Timebomb</b>` |
| `[health]` | `<sprite name="Health">` |
| `[dazed]` | `<b>Dazed</b>` |
| `[regen]` | `<b>Regen</b>` |
| `[damageshield]` | `<nobr><b>Damage Shield</b></nobr>` |
| `[summon]` | `<b>Summon</b>` |
| `[armor]` | `<b>Armor</b>` |
| `[imp]` | `Imp` |
| `[spikes]` | `<b>Spikes</b>` |
| `[multistrike]` | `<b>Multistrike</b>` |
| `[golem]` | `Hollow` |
| `[animus]` | `Animus` |
| `[quick]` | `<b>Quick</b>` |
| `[annihilate]` | `<b>Purge</b>` |
| `[battleonly]` | `<nobr>battle-only</nobr>` |
| `[consume]` | `<b>Consume</b>` |
| `[sacrifice]` | `<b>Sacrifice</b>` |
| `[rooted]` | `<b>Rooted</b>` |
| `[raise]` | `<b>Reform</b>` |
| `[sap]` | `<b>Sap</b>` |
| `[frostbite]` | `<b>Frostbite</b>` |
| `[stealth]` | `<b>Stealth</b>` |
| `[freeze]` | `<b>Frozen</b>` |
| `[spark]` | `<b>Fuel</b>` |
| `[inert]` | `<b>Inert</b>` |
| `[lifesteal]` | `<b>Lifesteal</b>` |
| `[extinguish]` | `<b>Extinguish</b>` |
| `[coin]` | `<sprite name="Gold">` |
| `[spellweakness]` | `<nobr><b>Spell Weakness</b></nobr>` |
| `[incant]` | `<b>Incant</b>` |
| `[snack]` | `Morsel` |
| `[inherent]` | `<b>Intrinsic</b>` |
| `[sweep]` | `<b>Sweep</b>` |
| `[magicpower]` | `<nobr><b>Magic Power</b></nobr>` |
| `[rejuvenate]` | `<b>Rejuvenate</b>` |
| `[haste]` | `<b>Haste</b>` |
| `[retain]` | `<b>Holdover</b>` |
| `[heal_immune]` | `<b>Heartless</b>` |
| `[revive]` | *(empty string)* |
| `[harvest]` | `<b>Harvest</b>` |
| `[siphon]` | `<b>Siphon</b>` |
| `[tomb]` | `Tomb` |
| `[postcombat]` | `<b>Resolve</b>` |
| `[buff]` | `<b>Buff</b>` |
| `[debuff]` | `<b>Debuff</b>` |
| `[wickless]` | `Wickless` |
| `[waxer]` | `Waxer` |
| `[size]` | `<sprite name="Capacity">` |
| `[splitter]` | `Splitter` |
| `[endless]` | `<b>Endless</b>` |
| `[feed]` | `<b>Gorge</b>` |
| `[blight]` | `Blight` |
| `[eaten]` | `<b>Eaten</b>` |
| `[pyrebound]` | `<b>Pyrebound</b>` |
| `[silence]` | `<b>Silence</b>` |
| `[automaton]` | `Construct` |
| `[spellshield]` | `<nobr><b>Spell Shield</b></nobr>` |
| `[trigger]` | `<b>Trigger</b>` |
| `[trample]` | `<b>Trample</b>` |
| `[capacity]` | `<sprite name="Capacity">` |
| `[strike]` | `<b>Strike</b>` |
| `[slay]` | `<b>Slay</b>` |
| `[resolve]` | `<b>Resolve</b>` |
| `[respite]` | `A Brief Respite` |
| `[piercing]` | `<b>Piercing</b>` |
| `[demon]` | `Demon` |
| `[permafrost]` | `<b>Permafrost</b>` |
| `[juice]` | `<b>Doublestack</b>` |
| `[halfbreak]` | `<size=35%><br><br></size>` |
| `[junk]` | `<b>Scourge</b>` |
| `[revenge]` | `<b>Revenge</b>` |
| `[x]` | `<sprite name="Xcost">` |
| `[emberdrain]` | `<b>Emberdrain</b>` |
| `[slaytriggered]` | `Slay!` |
| `[harvesttriggered]` | `Harvest!` |
| `[extinguishtriggered]` | `Extinguish!` |
| `[resolvetriggered]` | `Resolve!` |
| `[incanttriggered]` | `Incant!` |
| `[rejuvenatetriggered]` | `Rejuvenate!` |
| `[gorgetriggered]` | `Gorge!` |
| `[striketriggered]` | `Strike!` |
| `[revengetriggered]` | `Revenge!` |
| `[hittriggered]` | `Revenge!` |
| `[pyrehealth]` | `<sprite name="PyreHealth">` |
| `[fragile]` | `<b>Fragile</b>` |
| `[stygianblessing]` | `<b>Shard</b>` |
| `[rallytriggered]` | `Rally!` |
| `[meleeweakness]` | `<nobr><b>Melee Weakness</b></nobr>` |
| `[stasis]` | `<b>Stasis</b>` |
| `[onturnbegintriggered]` | `Action!` |
| `[rally]` | `<b>Rally</b>` |
| `[infused]` | `<b>Infused</b>` |
| `[tooltipUpgradeIcon]` | `◇` |
| `[ability]` | `<b>Ability</b>` |
| `[cooldown]` | `<b>Cooldown</b>` |
| `[shift]` | `<b>Shift</b>` |
| `[pyregel]` | `<b>Pyregel</b>` |
| `[dragonshoard]` | `<b>Dragon's Hoard</b>` |
| `[dragonshoardicon]` | `<sprite name="DragonsHoard">` |
| `[advance]` | `<b>Advance</b>` |
| `[retreat]` | `<b>Retreat</b>` |
| `[deathwish]` | `<b>Deathwish</b>` |
| `[valor]` | `<b>Valor</b>` |
| `[fullmoon]` | `<b>Full Moon</b>` |
| `[newmoon]` | `<b>New Moon</b>` |
| `[waxingmoon]` | `<b>Waxing Moon</b>` |
| `[waningmoon]` | `<b>Waning Moon</b>` |
| `[avarice]` | `<b>Avarice</b>` |
| `[action]` | `<b>Action</b>` |
| `[decay]` | `<b>Decay</b>` |
| `[mooncycle]` | `<b>Mooncycle</b>` |
| `[new]` | `<b>New Moon</b>` |
| `[wax]` | `<b>Waxing Moon</b>` |
| `[full]` | `<b>Full Moon</b>` |
| `[wane]` | `<b>Waning Moon</b>` |
| `[propagate]` | `<b>Propagate</b>` |
| `[phase]` | `<b>Phase</b>` |
| `[titanskin]` | `<b>Titanskin</b>` |
| `[unstable]` | `<b>Unstable</b>` |
| `[horde]` | `<b>Horde</b>` |
| `[undying]` | `<b>Reanimate</b>` |
| `[graft]` | `<b>Graft</b>` |
| `[moonlit]` | `<b>Full Moon</b>` |
| `[moonshade]` | `<b>New Moon</b>` |
| `[mix]` | `<b>Mix</b>` |
| `[funguy]` | `<b>Funguy</b>` |
| `[attuned]` | `<b>Attuned</b>` |
| `[shroom]` | `<b>Shroom</b>` |
| `[juice3]` | `<b>Triplestack</b>` |
| `[mageblade]` | `<b>Mageblade</b>` |
| `[conduit]` | `<b>Conduit</b>` |
| `[scrap]` | `<b>Scrap</b>` |
| `[titanite]` | `<b>Titanite</b>` |
| `[troop]` | `<b>Troop</b>` |
| `[ephemeral]` | `<b>Ephemeral</b>` |
| `[corruption]` | `<b>Corruption</b>` |
| `[spawn]` | `<b>Spawn</b>` |
| `[deployphase]` | `<b>Deployment Phase</b>` |
| `[deploy]` | `<b>Deployment</b>` |
| `[celebrate]` | `<b>Celebrate</b>` |
| `[duality]` | `<b>Dualism</b>` |
| `[scourget1]` | `<b>Chime of Despair</b>` |
| `[scourget2]` | `<b>Discordant Toll</b>` |
| `[scourget3]` | `<b>Resonant Ruin</b>` |
| `[reserve]` | `<b>Reserve</b>` |
| `[deployable]` | `<b>Deployable</b>` |
| `[heavy]` | `<b>Heavy</b>` |
| `[mute]` | `<b>Mute</b>` |
| `[soul]` | `<b>Soul</b>` |
| `[etchtriggered]` | `Etch!` |
| `[equipped]` | `<b>Equipped</b>` |
| `[gorge]` | `<b>Gorge</b>` |
| `[endofturntriggered]` | `End of Turn!` |
| `[reanimated]` | `<b>Reanimated</b>` |
| `[mass]` | `<b>Mass</b>` |
| `[pyrestain]` | `<b>Pyrestain</b>` |
| `[hatch]` | `<b>Shell</b>` |
| `[hatched]` | `<b>Hatch</b>` |
| `[corrupt]` | `<sprite name="ChargedEchoes">` |
| `[corruptpoison]` | `<b>Reap</b>` |
| `[emptycorrupt]` | `<sprite name="CorruptionSlot">` |
| `[purified]` | `<b>Purified</b>` |
| `[powerup]` | `<b>Powerup</b>` |
| `[overpowered]` | `<b>Overpowered</b>` |
| `[hivemind]` | `<b>Hivemind</b>` |
| `[dormant]` | `<b>Dormant</b>` |
| `[forge]` | `<b>Forge</b>` |
| `[extension]` | `<b>Extension</b>` |
| `[manifest]` | `<b>Manifest</b>` |
| `[smelt]` | `<b>Smelt</b>` |
| `[burst]` | `<b>Burst</b>` |
| `[salvage]` | `<b>Salvage</b>` |
| `[forgepoint]` | `<b>Forge Point</b>` |
| `[forgepoints]` | `<b>Forge Points</b>` |
| `[malaise]` | `<b>Malaise</b>` |
| `[infested]` | `<b>Infested</b>` |
| `[hellborneharvest]` | `<b>Hellborne Harvest</b>` |
| `[corruptionaddedtriggered]` | `Inspire!` |
| `[witherbloom]` | `<b>Witherbloom</b>` |
| `[soulscourge]` | `<b>Tivi's Scourge</b>` |
| `[refined]` | `<b>Refined</b>` |
| `[elite]` | `<b>Elite</b>` |
| `[difficulty1]` | `<b>Bloom</b>` |
| `[difficulty2]` | `<b>Tangle</b>` |
| `[difficulty3]` | `<b>Overgrowth</b>` |
| `[explosive]` | `<b>Explosive</b>` |
| `[persistent]` | `<b>Persistent</b>` |
| `[juice4]` | `<b>Quadrastack</b>` |
| `[craft]` | `<b>Craft</b>` |
| `[steelguard]` | `<b>Steelguard</b>` |
| `[vanguard]` | `<b>Vanguard</b>` |
| `[chained]` | `<b>Chained</b>` |
| `[zeal]` | `<b>Zeal</b>` |
| `[punish]` | `<b>Punish</b>` |
| `[immobile]` | `<b>Immobile</b>` |
| `[pain]` | `<b>Pain</b>` |
| `[tenacious]` | `<b>Tenacious</b>` |
| `[suppressed]` | `<b>Suppressed</b>` |
| `[devotion]` | `<b>Devotion</b>` |
| `[devotionlevel]` | `<b>Monolith Level</b>` |
| `[devotionlevels]` | `<b>Monolith Levels</b>` |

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
