Welcome! In this tutorial, we will create both an **Equipment** and a **Room** card and explain how both works.

Equipment and Room cards both are very similar in setup. Before starting this tutorial, make sure you understand how **Card Upgrades** work by reading:

- [Custom Spell Cards](Custom-Spell-Cards)
- [Custom Monster Cards](Custom-Monster-Cards)

## Heavy Spiked Shield

### Overview

The equipment card we will create is **Heavy Spiked Shield**.

This shield demonstrates the basic setup for an equipment card. When attached to a unit, it:

- Increases the unit's capacity by 1.
- Gives the unit **20 Spikes**.
- Gives the unit **50 Armor**.
- Gives the unit **30 additional Spikes** while it is in the front of the room.

Download the card art [here](https://i.postimg.cc/18t1n9k9/blueeyes.png), then download the equipment icon [here](https://i.postimg.cc/5XRd8hJ8/blueeyes-character.png).

### Full JSON Definition

Equipment cards are set up like other cards, but with two important differences:

1. The card's `card_type` is set to `equipment`.
2. The card uses `CardEffectAttachEquipment` as its main effect.

The equipment itself is defined as a `CardUpgrade`.

```json
{
  "$schema": "https://github.com/Monster-Train-2-Modding-Group/Trainworks-Reloaded/releases/latest/download/schema.json",
  "cards": [
    {
      "id": "SpikedShieldCard",
      "cost": 1,
      "card_type": "equipment",
      "names": {
        "english": "Heavy Spiked Shield"
      },
      "descriptions": {
        "english": "+[effect0.upgrade.bonussize][capacity]."
      },
      "rarity": "uncommon",
      "targets_room": true,
      "targetless": false,
      "card_art": "@SpikedShieldCardArt",
      "effects": [
        "@SpikedShieldEquip"
      ],
      "pools": [
        "EquipmentPool",
        "RoomAndEquipmentDraftPool",
        "RoomAndEquipmentMerchant_EquipmentPool",
        "RoomAndEquipmentMerchant_RoomAndEquipmentPool",
        "EquipmentPoolNonEnemy",
        "FreeEquipmentMutatorPool",
        "RedCrownEquipmentPool",
        "RandomGraftedEquipmentForEvent_NoVoidArms_EquipmentPool"
      ]
    }
  ],
  "effects": [
    {
      "id": "SpikedShieldEquip",
      "name": "CardEffectAttachEquipment",
      "target_mode": "drop_target_character",
      "target_team": "monsters",
      "param_upgrade": "@SpikedShieldUpgrade"
    },
    {
      "id": "SpikedShieldMoreSpiky",
      "name": "CardEffectAddTempCardUpgradeToUnits",
      "target_mode": "self",
      "param_upgrade": "@Spikes30",
      "param_int_3": 1
    },
    {
      "id": "SpikedShieldLessSpiky",
      "name": "CardEffectRemoveTempUpgradeFromUnit",
      "target_mode": "self",
      "param_upgrade": "@Spikes30",
      "param_bool": true
    }
  ],
  "upgrades": [
    {
      "id": "SpikedShieldUpgrade",
      "bonus_size": 1,
      "status_effect_upgrades": [
        {
          "status": "spikes",
          "count": 20
        },
        {
          "status": "armor",
          "count": 50
        }
      ],
      "trigger_upgrades": [
        "@SpikedShieldVanguardMoreSpiky",
        "@SpikedShieldVanguardLostLessSpiky"
      ],
      "icon": "@SpikedShieldIcon"
    },
    {
      "id": "Spikes30",
      "status_effect_upgrades": [
        {
          "status": "spikes",
          "count": 30
        }
      ]
    }
  ],
  "character_triggers": [
    {
      "id": "SpikedShieldVanguardMoreSpiky",
      "trigger": "on_deathwish",
      "descriptions": {
        "english": "Gain [spikes] [effect0.upgrade.status0.power]."
      },
      "effects": [
        "@SpikedShieldMoreSpiky"
      ]
    },
    {
      "id": "SpikedShieldVanguardLostLessSpiky",
      "trigger": "on_deathwish_lost",
      "effects": [
        "@SpikedShieldLessSpiky"
      ]
    }
  ],
  "game_objects": [
    {
      "id": "SpikedShieldCardArt",
      "type": "card_art",
      "extensions": {
        "card_art": {
          "sprite": "@SpikedShieldCardSprite"
        }
      }
    }
  ],
  "sprites": [
    {
      "id": "SpikedShieldCardSprite",
      "path": "textures/card_art/SpikedShield.png"
    },
    {
      "id": "SpikedShieldIcon",
      "path": "textures/icons/SpikedShieldIcon.png"
    }
  ]
}

```

### Breaking Down the Card Fields

```json
{
  "id": "SpikedShieldCard",
  "cost": 1,
  "card_type": "equipment",
  "names": {
    "english": "Heavy Spiked Shield"
  },
  "descriptions": {
    "english": "+[effect0.upgrade.bonussize][capacity]."
  },
  "rarity": "uncommon",
  "targets_room": true,
  "targetless": false,
  "card_art": "@SpikedShieldCardArt",
  "effects": [
    "@SpikedShieldEquip"
  ],
  "pools": [
    "EquipmentPool",
    "RoomAndEquipmentDraftPool",
    "RoomAndEquipmentMerchant_EquipmentPool",
    "RoomAndEquipmentMerchant_RoomAndEquipmentPool",
    "EquipmentPoolNonEnemy",
    "FreeEquipmentMutatorPool",
    "RedCrownEquipmentPool",
    "RandomGraftedEquipmentForEvent_NoVoidArms_EquipmentPool"
  ]
}
```

A few things to note.

- **`card_type`** - This tells the game that this card is an equipment card. Be sure to set this correctly, because the game uses it to determine the card's behavior and presentation.
- **`descriptions`** - We set the base description. Equipment cards automatically show many common stat changes, such as Attack and Health modifications. However, size changes are not shown automatically, so we include the capacity increase in the description.
- **`pools`** - Equipment should be added to several pools so it can appear in the correct places.Since this card is clanless, we do **not** add it to `MegaPool` or any clan-specific pools.
  - `EquipmentPool` - **Mandatory**. This card pool contains ALL equipment cards. Cards in this pool are preloaded at the start of the run. Failure to include the card in this pool may result in a Game Data files are corrupted error, so don't forget to include it in this pool.
  - `RoomAndEquipmentMerchant_EquipmentPool` - **Recommended**. Equipment should be added to this pool, regardless of rarity. This pool is used by the Merchant of Arms for the first shop item, which is an uncommon or rare Equipment. Event specific equipment or non draftable equipment should not be added.
  - `RoomAndEquipmentMerchant_RoomAndEquipmentPool` - **Recommended**.
    All equipment and rooms should also be added to this pool, regardless of rarity. It is also used by the Merchant of arms for the third shop item, which is a rare Equipment or Room.
  - `RoomAndEquipmentDraftPool` - **Recommended**.
    This is the pool used by the Armory map node. Event specific equipment or non draftable equipment should not be added.
  - `EquipmentPoolNonEnemy` - **Recommended**. This is the pool used by Swordmaiden's effect. If the equipment is intended for friendly units, add it here. Note: If it is instead an equipment intended to be played on enemies, then add it to `EquipmentPoolEnemy` instead. 
    Note: If the equipment is not added to either of these two pools, Then Swordmaiden won't be able to draw the equipment at all.
  - `FreeEquipmentMutatorPool` - **Optional**.
    Used by Truffles' ability and the Enchanted Armory mutator. Add the equipment here if it is clanless or, if its a equipment card from a clan, it is usable even when that clan is not primary or allied.
  - `RedCrownEquipmentPool` - **Optional**.
    Used by the Red Crown effect from the Cult of the Lamb crossover event. Add the equipment here if it is clanless or, if its a equipment card from a clan, it is usable even when that clan is not primary or allied.
  - `RandomGraftedEquipmentForEvent_NoVoidArms_EquipmentPool` - **Optional**.
    Allows this equipment to appear as a random graft option from the Plague Doctor event. Add the equipment here if it is clanless or, if its a equipment card from a clan, it is usable even when that clan is not primary or allied.

### Equipment Effects

The main effect used by equipment cards is `CardEffectAttachEquipment`.

```json
    {
      "id": "SpikedShieldEquip",
      "name": "CardEffectAttachEquipment",
      "target_mode": "drop_target_character",
      "target_team": "monsters",
      "param_upgrade": "@SpikedShieldUpgrade"
    },
```

This effect lets the player select a friendly unit and attach the equipment to it.

The required field for this effect is:

```
"param_upgrade": "@SpikedShieldUpgrade"
```

This points to the upgrade that represents the equipment.

### The Equipment upgrade

The equipment itself is defined as an upgrade.

```json
    {
      "id": "SpikedShieldUpgrade",
      "bonus_size": 1,
      "status_effect_upgrades": [
        {
          "status": "spikes",
          "count": 20
        },
        {
          "status": "armor",
          "count": 50
        }
      ],
      "trigger_upgrades": [
        "@SpikedShieldVanguardMoreSpiky",
        "@SpikedShieldVanguardLostLessSpiky"
      ],
      "icon": "@SpikedShieldIcon"
    },
```

When the equipment is attached, this upgrade is applied to the unit.

When the equipment is removed or replaced, the upgrade is removed as well. This reverts the changes made by the equipment.

- `bonus_size` - Changes the unit's size.
  
  - Positive values increase size.
  - Negative values decrease size.
  - Unit size cannot go below 1 or above 6.
- `status_effect_upgrades` - Adds status effects to the equipped unit.
  
  This respects modifiers such as **Dualism**. For example, if the unit has Dualism when the equipment is applied, it will gain **40 Spikes** and **100 Armor** instead.
  
- `trigger_upgrades` - Adds character triggers to the equipped unit, which will be explained in the next section.
  
- `icon` - Equipment requires an icon.
  
  This icon appears on the equipped character. It is also used in merged equipment card art. See [this image]() for a template.
  

### Character Triggers

Now we will use a new trigger: **Vanguard**.

Vanguard is one of the passive blue triggers. Its effect is active only while a condition is true.

For Vanguard, the condition is:

> The unit is in the front of the room.

When the condition becomes true, the Vanguard trigger immediately runs. When the condition stops being true, a separate "lost" trigger runs to undo the effect.

Internally, these triggers are named:

- `on_deathwish` — Vanguard
- `on_deathwish_lost` — Lost Vanguard

Note that `on_deathwish_lost` does not have a player-facing name.

#### Vanguard Setup and Effects

Here is the main Vanguard trigger:

```json
{
  "id": "SpikedShieldVanguardMoreSpiky",
  "trigger": "on_deathwish",
  "descriptions": {
    "english": "Gain [spikes] [effect0.upgrade.status0.power]."
  },
  "effects": [
    "@SpikedShieldMoreSpiky"
  ]
}
```

This trigger applies the following effect:

```json
{
  "id": "SpikedShieldMoreSpiky",
  "name": "CardEffectAddTempCardUpgradeToUnits",
  "target_mode": "self",
  "param_upgrade": "@Spikes30"
  "param_int_3": 1
}
```

That effect applies this temporary upgrade:

```json
{
  "id": "Spikes30",
  "status_effect_upgrades": [
    {
      "status": "spikes",
      "count": 30
    }
  ]
}
```

Together, these make the unit gain **30 Spikes** while it is in the front of the room.

The description uses replacement text to display the number of Spikes granted:

```
[effect0.upgrade.status0.power]
```

This references the first effect's upgrade, then the first status effect inside that upgrade, and gets its count.

#### Removing the Vanguard Bonus

Because Vanguard is conditional, we also need to remove the bonus when the unit is no longer in front.

If we do not do this, the unit will gain another 30 Spikes every time it moves to the front without losing the previous bonus.

```json
{
  "id": "SpikedShieldVanguardLostLessSpiky",
  "trigger": "on_deathwish_lost",
  "effects": [
    "@SpikedShieldLessSpiky"
  ]
}
```

This trigger uses the following effect:

```json
{
  "id": "SpikedShieldLessSpiky",
  "name": "CardEffectRemoveTempUpgradeFromUnit",
  "target_mode": "self",
  "param_upgrade": "@Spikes30",
  "param_bool": true
}
```

This is an effect that removes a previously applied upgrade from a unit. `"param_bool": true` is the flag that makes the effect respect dualism.

We also do **not** give `on_deathwish_lost` a description, because it does not have a player-facing name or icon. Addi### Why Use Temporary Upgrades Instead of Adding Spikes Directly?

You may wonder why we use:

`CardEffectAddTempCardUpgradeToUnits`and `CardEffectRemoveTempUpgradeFromUnit`

instead of directly adding and removing Spikes with `CardEffectAddStatusEffect` and `CardEffectRemoveStatusEffect`.

The reason is subtle but important.

`CardEffectRemoveStatusEffect` removes the **exact amount** specified by the effect. It does not account for modifiers like **Dualism**.

For example:

1. A unit has Dualism.
2. It moves to the front of the room.
3. The Vanguard effect grants 30 Spikes, but Dualism doubles that to 60 Spikes.
4. The unit later moves out of the front position.
5. If we used `CardEffectRemoveStatusEffect`, only 30 Spikes would be removed.

That would leave the unit with 30 extra Spikes it should not have.

By applying the Spikes through a temporary upgrade instead, both the application and removal respect the same modifiers. This keeps the unit's stats correct.

### Testing Your Card

You can verify that everything is working correctly with the following test:

1. Get a copy of the equipment and play it on an active monster.
  
  **Expected Result:**
  
  - The unit should immediately gain **20 Spikes** and **50 Armor**.
  - The unit's size should increase by **1**.
  - If the unit is in the front of the room, it should also gain **30 additional Spikes**.
2. Spawn another unit in front of the equipped unit.
  
  **Expected Result:**
  
  - The equipped unit should immediately lose the **30 bonus Spikes** from Vanguard.
3. Give yourself **Just Cause** and swap the unit's position.
  
  **Expected Result:**
  
  - The unit should gain or lose the **30 bonus Spikes** depending on whether it is in the front of the room.
4. Replace the equipment on the unit.
  
  **Expected Result:**
  
  - The unit should lose **20 Spikes**.
  - The unit should lose **50 Armor**.
  - The unit's size should decrease by **1**.
  - If the unit was in front of the room, it should also lose the **30 bonus Spikes** from Vanguard.