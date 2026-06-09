## Shining Horn

### Overview

We will create **Shining Horn**, an Artifact that gives **Endless** to every Imp unit in the player's deck.

The Artifact will also display the number of Imps currently in the player's deck. This helps the player determine whether Shining Horn is a useful reward before selecting it.

Shining Horn introduces several important relic concepts:

- Creating an Artifact, known internally as a **CollectableRelic**.
- RelicPools
- Applying a temporary CardUpgrade to matching cards.
- Adding dynamically generated text with a DescriptionModifier.

### Full JSON Definition

```json
{
  "$schema": "https://github.com/Monster-Train-2-Modding-Group/Trainworks-Reloaded/releases/latest/download/schema.json",
  "relics": [
    {
      "id": "ShiningHorn",
      "type": "collectable",
      "names": {
        "english": "Shining Horn"
      },
      "descriptions": {
        "english": "[imp] units get [endless]."
      },
      "lore_style": "herzal",
      "relic_effects": [ "@AddEndlessToImps" ],
      "icon": "@ShiningHornIcon",
      "icon_small": "@ShiningHornSmallIcon",
      "extensions": [
        {
          "collectable": {
            "class": "ClassHellhorned",
            "pools": [ "MegaRelicPool" ],
            "rarity": "uncommon",
            "description_modifiers": [
              {
                "name": "CardCountDescriptionModifier",
                "param_card_type": "monster",
                "text_formats": {
                  "english": "([value] [imp] units)"
                },
                "param_subtype": "SubtypesData_Imp_0f9b989f-15b5-4b16-8378-5d8ed8691e7c"
              }
            ]
          }
        }
      ]
    }
  ],
  "relic_effects": [
    {
      "id": "AddEndlessToImps",
      "name": "RelicEffectAddTempUpgrade",
      "source_team": "monsters",
      "param_upgrade": "@EndlessForImps"
    }
  ],
  "upgrades": [
    {
      "id": "EndlessForImps",
      "is_unique": true,
      "status_effect_upgrades": [
        {
          "status": "endless",
          "count": 1
        }
      ],
      "filters": [ "@OnlyImps" ]
    }
  ],
  "upgrade_masks": [
    {
      "id": "OnlyImps",
      "card_type": "monster",
      "required_subtypes": [ "SubtypesData_Imp_0f9b989f-15b5-4b16-8378-5d8ed8691e7c" ]
    }
  ],
  "sprites": [
    {
      "id": "ShiningHornIcon",
      "path": "textures/relic_art/ShiningHornIcon.png"
    },
    {
      "id": "ShiningHornSmallIcon",
      "path": "textures/relic_art/ShiningHornSmallIcon.png"
    }
  ]
}
```

### The Artifact Definition

Relics come in several different types. The framework must know which type of relic it needs to create.

Shining Horn is a **CollectableRelic**, which is the type of relic presented to players as an Artifact:

```json
    {
      "id": "ShiningHorn",
      "type": "collectable",
      "names": {
        "english": "Shining Horn"
      },
      "descriptions": {
        "english": "[imp] units get [endless]."
      },
      "lore_style": "herzal",
      "relic_effects": [ "@AddEndlessToImps" ],
      "icon": "@ShiningHornIcon",
      "icon_small": "@ShiningHornSmallIcon",
      "extensions": [
        {
          "collectable": {
            "class": "ClassHellhorned",
            "pools": [ "MegaRelicPool" ],
            "rarity": "uncommon",
            "description_modifiers": [
              {
                "name": "CardCountDescriptionModifier",
                "param_card_type": "monster",
                "text_formats": {
                  "english": "([value] [imp] units)"
                },
                "param_subtype": "SubtypesData_Imp_0f9b989f-15b5-4b16-8378-5d8ed8691e7c"
              }
            ]
          }
        }
      ]
    }
```

- `type` - This tells the framework to create a CollectableRelic.
  
- `relic_effects` - This specifies the RelicEffects the relic has.
  
- `lore_style` - This controls the style of the tooltips for the lore of this relic.
  
- `icon`/`icon_small` - These are the icons for the Artifact. We need a main one and a smaller variant for the HUD.
  
- `extensions` - This sections defines properties exclusive to CollectableRelics.
  

#### CollectableRelic Properties

Properties specific to CollectableRelics are placed inside a `collectable` extension:

```json
      "extensions": [
        {
          "collectable": {
            "class": "ClassHellhorned",
            "pools": [ "MegaRelicPool" ],
            "rarity": "uncommon",
            "description_modifiers": [
              {
                "name": "CardCountDescriptionModifier",
                "param_card_type": "monster",
                "text_formats": {
                  "english": "([value] [imp] units)"
                },
                "param_subtype": "SubtypesData_Imp_0f9b989f-15b5-4b16-8378-5d8ed8691e7c"
              }
            ]
          }
        }
      ]
```

- `class` - This is the clan associated with the Artifact. Omit for a Clanless artifact.
  
- `pools` - This is the list of RelicPools where to put this Artifact. This should always be `MegaRelicPool`
  
- `rarity` - Controls the rarity. This should either be `common` or `uncommon`. This also affects the price in Merchant of Trinkets.
  
- `description_modifiers` - This property is responsible for appending dynamically generated text to the end of the Relic's description.
  

#### Description Modifiers

As mentioned description modifiers allow an Artifact to append dynamically generated text to the end of the Artifact's description.

For this artifact it is only valuable when the player's deck contains Imps. To help the player evaluate the Artifact, we will append the current number of Imp units to its description.

Here is our description modifier:

```json
            "description_modifiers": [
              {
                "name": "CardCountDescriptionModifier",
                "param_card_type": "monster",
                "text_formats": {
                  "english": "([value] [imp] units)"
                },
                "param_subtype": "SubtypesData_Imp_0f9b989f-15b5-4b16-8378-5d8ed8691e7c"
              }
```

- `name` - This is the name of the DescriptionModifier class. Like CardEffects, CardTraits, and RoomModifiers. This references code (a class) that is executed that implements the behavior.
  
- `text_formats` This is the base format string provided in various languages. [value] is a placeholder that will be replaced with the value the description modifier computes.
  
  `param_card_type` / `param_subtype` - these are the parameters `CardCountDescriptionModifier` uses, the meaning depends on which description modifier is used.
  

#### CardCountDescriptionModifier

`CardCountDescriptionModifier` counts cards that satisfy the supplied criteria:

The first restriction requires the cards to be monster cards:

```json
"param_card_type": "monster"
```

The second restriction requires the cards to have the Imp subtype:

```json
"param_subtype": "SubtypesData_Imp_0f9b989f-15b5-4b16-8378-5d8ed8691e7c"
```

Together, these properties cause the modifier to count only Imp unit cards in the player's deck. The count of imp cards will replace [value] in `text_formats` giving us our dynamically generated description to append to the Artifacts description.

### Relic Effects

Artifacts use **RelicEffects** instead of the CardEffects used by cards and characters:

```json
"relic_effects": [ "@AddEndlessToImps" ]
```

RelicEffects are much more powerful than CardEffects. Depending on the effect, they can operate both inside and outside combat and modify many aspects of a run.

For example, RelicEffects can modify:

- Cards in the player's deck.
- Enemy encounters.
- Card and Artifact rarities.
- Merchant behavior.
- Run-wide rules and values.

Shining Horn references a RelicEffect that applies an upgrade to every matching Imp card.

#### The RelicEffect

The Artifact references the following RelicEffect:

```json
    {
      "id": "AddEndlessToImps",
      "name": "RelicEffectAddTempUpgrade",
      "source_team": "monsters",
      "param_upgrade": "@EndlessForImps"
    }
```

- `name` like with CardEffects we specify the code that gets executed that implements the RelicEffect. Here we specify the RelicEffect class `RelicEffectAddTempUpgrade`
  
- `source_team` - This is just like `target_team` with CardEffects. The team that will be affected by the RelicEffect.
  
- `param_upgrade` - This is a parameter sent to the RelicEffect. Its meaning depends on the RelicEffect that you are using.
  

#### RelicEffectAddTempUpgrade

`RelicEffectAddTempUpgrade` applies a CardUpgrade to matching cards:

```json
"name": "RelicEffectAddTempUpgrade"
```

The upgrade is considered temporary because it is granted by the Artifact during the run rather than permanently added to card.

The CardUpgrade being applied is referenced by `param_upgrade`:

```json
"param_upgrade": "@EndlessForImps"
```

The upgrade itself determines both what is added and which cards are eligible to receive it.

#### The Endless Upgrade

The CardUpgrade applied by the RelicEffect is defined as follows:

```json
    {
      "id": "EndlessForImps",
      "is_unique": true,
      "status_effect_upgrades": [
        {
          "status": "endless",
          "count": 1
        }
      ],
      "filters": [ "@OnlyImps" ]
    }
```

For any upgrade to be used by `RelicEffectAddTempUpgrade` it is important that the `is_unique` flag on this upgrade is set to true. Otherwise, each time a clone of the card is acquired the RelicEffect will continuously stack the upgrade onto the card clone.

`is_unique` prevents that by only allowing 1 instance of this upgrade to be applied to the card.

The upgrade also has a CardUpgradeMask to restrict the upgrade only for Imp units as shown here:

```json
    {
      "id": "OnlyImps",
      "card_type": "monster",
      "required_subtypes": [ "SubtypesData_Imp_0f9b989f-15b5-4b16-8378-5d8ed8691e7c" ]
    }
```

We restrict to only Monster cards, with the Imp subtype.

### Testing

1. Start a run with Hellhorned preferably Shardtail Queen
  
2. Give yourself the artifact either through the GUI or by using the console (command: `artifact ShiningHorn`)
  
3. Check the description of the artifact. Depending on your start it should include the exact number of imps in your deck.
  
4. Draw an imp during battle. It should have the Green Endless text.