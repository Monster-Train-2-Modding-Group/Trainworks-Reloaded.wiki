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

## Examples

| Description Text | How It Resolves |
| :--- | :--- |
| `Deal [effect0.power] damage.` | Reads `param_int` from the first `CardEffectData` on the card, applying spell power and relic modifiers. |
| `Apply [effect0.status0.power] [status0].` | Reads the stack count of the first status effect on `effect0`, automatically doubling it if the card/unit has **Dualism**. |
| `Add a [effect0.effectcardname] to your hand.` | Displays the localized name of the `CardData` set in `effect0`'s `param_card` field. |
| `Gain +[effect0.upgrade.bonusdamage] [attack] and +[effect0.upgrade.bonushp] [health].` | Steps into the `CardUpgradeData` attached to `effect0` and pulls its Attack and HP bonuses. |
| `Slay: Gain +[effect0.upgrade.bonusdamage] [attack].` | On a unit's Character Trigger, steps into its first `CardEffectData`, then into its `param_upgrade`, and reads `bonusDamage`. |
| `Deal [effect0.minpower] to [effect0.maxpower] damage.` | Reads `param_min_int` and `param_max_int` from `effect0`. |

---

## Troubleshooting & Gotchas

* **`-1` appearing in card text:** If a path successfully reaches an object, but you ask for a leaf property that object type does not support (for example, `[charactertrigger0.secondarypower]` or `[effect0.bonusdamage]`), the game outputs `-1` instead of throwing an error.
* **`[status0.power]` failing on a card:** Statuses on cards live inside effects or traits, not on the card root. Use `[effect0.status0.power]` or `[trait0.status0.power]`. Root-level `[status0.power]` only works on `CardUpgradeData`, `RoomModifierData`, and `CardTraitData`.
* **Empty output for `effectcardname`:** Name lookups only work if the path starts with `effectN` or `triggerN`. Calling `[trait0.effectcardname]` or `[upgrade0.effectcardname]` will resolve to an empty string.