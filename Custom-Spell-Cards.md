In this tutorial, we'll create several increasingly complex spell cards. For now, we'll add them to the Banished clan.

## Not Horn Break (Basic Damaging Card)

### Overview

The first card we’ll make is the simplest kind of spell card — one that deals damage to an enemy unit.

It will also use a keyword, which from this point on we’ll refer to as a CardTrait.

To illustrate, we’ll make a card similar to the Hellhorned clan’s Horn Break. It's a card that deals 5 damage and has the Piercing trait.

The card will use fully custom (non-animated) art.

### Full JSON Definition

Here’s the complete JSON for Not Horn Break. Don’t worry if it looks long — we’ll go through it step by step afterward.

```json
"cards": [
  {
    "id": "NotHornBreak",
    "cost": 1,
    "names": {
      "english": "Not Horn Break",
    },
    "descriptions": {
      "english": "Deal [effect0.power] damage"
    },
    "rarity": "common",
    "targets_room": true,
    "targetless": false,
    "class": "ClassBanished",
    "card_art": "@NotHornBreakCardArt",
    "pools": ["MegaPool"],
    "traits": ["@PiercingTrait"],
    "effects": ["@Deal5Damage"]
  }
],
"traits": [
  {
    "id": "PiercingTrait",
    "name": "CardTraitIgnoreArmor"
  }
],
"effects": [
  {
    "id": "Deal5Damage",
    "name": "CardEffectDamage",
    "target_mode": "drop_target_character",
    "target_team": "both",
    "param_int": 5
  }
],
"game_objects": [
  {
    "id": "NotHornBreakCardArt",
    "type": "card_art",
    "extensions": {
      "card_art": {
        "sprite": "@NotHornBreakSprite"
      }
    }
  }
],
"sprites": [
  {
    "id": "NotHornBreakSprite",
    "path": "textures/NotHornBreak.png"
  }
]
```

### Breaking Down the Card Fields

Let’s understand what each field in the cards section means:

- **`id`** — The internal ID for the card. Everything you define (Cards, Traits, Effects, etc.) must have a unique ID.
- **`names`** — Localized card names. The game supports 10 languages: english, french, german, russian, portuguese, chinese, spanish, chinese_traditional, korean, and japanese.
- **`descriptions`** — The visible card text. Use placeholders like `[effect0.power]` instead of hardcoding numbers — this keeps upgrades and scaling working properly.
- **`cost`** — Ember cost to play the card.
- **`rarity`** — Can be `common`, `uncommon`, `rare`, or `champion`.
- **`targets_room` / `targetless`** — Define how the player targets with this card. These don’t specify *what* is targeted, only *how* targeting behaves.
- **`class`** — The clan this card belongs to (e.g., `ClassBanished`, `ClassPyreborne`, or your custom clan).
- **`traits`, `effects`, `pools`, `card_art`** — References to other objects you define below. Always prefix references to objects in your own JSON with `@`.

Specific interesting fields set on NotHornBreak.

- `"class": "ClassBanished"` — Here we specify ClassBanished as it is the internal name of the Banished clan. Since this is something defined in the base game you should not prefix it with an @.
- `"pools": ["MegaPool"]` — This adds the card to the MegaPool, which is the card pool used for all regular draftable (non–banner unit) cards. Again this is a CardPool defined in the base game so do not prefix it with an @.
- `"targetless": false` — Setting this to false gives the arrow indicator when you play the card.

### Traits

In the `traits` section we define a list of CardTraits that the card uses.

```json
"traits": [
  {
    "id": "PiercingTrait",
    "name": "CardTraitIgnoreArmor"
  }
]
```

- **`id`** — The internal ID for this card trait. No @ prefix is needed since we’re defining it here.
- **`name`** — This required property specifies the class name that defines how this CardTrait behaves. In this case, the Piercing keyword is handled by the class `CardTraitIgnoreArmor`.

### Effects

In the `effects` section we define a list of CardEffects that the card uses.

```json
"effects": [
  {
    "id": "Deal5Damage",
    "name": "CardEffectDamage",
    "target_mode": "drop_target_character",
    "target_team": "both",
    "param_int": 5
  }
]
```

- **`name`** — Just like in the traits section, this required property defines which CardEffect class to use — the code that runs when the effect is applied. Here we use `CardEffectDamage` which is the CardEffect that deals damage to the units targeted.
- **`target_mode`** — This specifies what the card effect targets. Here we specify `drop_target_character` which means the character that was selected when the card was played.
- **`target_team`** — This property filters the list of possible targets from `target_mode`. Here we want to be able to target **both** Heroes (enemy units) and Monsters (friendly units) so we use the value "both".
- **`param_int`** — The integer parameter used by the CardEffect. Its meaning depends on the effect type. Since we’re using CardEffectDamage, this value sets the base amount of damage dealt. In the card’s description, you can reference this with `[effectX.power]`, where X is the index of the effect in the card’s list.

### Card Art and Sprites

Lastly we specify the `card_art` which refers to a CardArt GameObject the framework builds for us. We give it a sprite to use for the artwork. This is done through the `game_object` and `sprites` list in JSON. 
This setup will look almost identical for every card you make — just swap out the sprite path for your own art.

```json
"game_objects": [
  {
    "id": "NotHornBreakCardArt",
    "type": "card_art",
    "extensions": {
      "card_art": {
        "sprite": "@NotHornBreakSprite"
      }
    }
  }
],
"sprites": [
  {
    "id": "NotHornBreakSprite",
    "path": "textures/NotHornBreak.png"
  }
]
```

### Testing Your Card

Once your JSON is saved, rebuild your project and copy to the `Bepinex/plugins` folder.  

If your card doesn’t appear, double-check:

- All `@` references match defined IDs
- There are no trailing commas in your JSON
- The sprite path is correct

Make sure that the BepinEx logs don't produce any warning or error text, If you have the console embled simply checking for red/yellow text.

---

## Give Everyone Armor (Card giving a status effect)

### Overview

Next, we’ll create a **spell card that applies a status effect** and learn more about different `target_mode` values.

This spell will be called **“Give Everyone Armor.”**  
It has a unique effect — it grants **Armor 2** to *every unit* on the current floor, both friendly and enemy.

### Full Json Definition

Here’s the full JSON definition for the card.  
We’ll go over the new parts afterward.

```json
"cards": [
  {
    "id": "GiveEveryoneArmor",
    "cost": 1,
    "names": {
      "english": "Give Everyone Armor",
    },
    "descriptions": {
      "english": "Apply [armor] [effect0.status0.power] to all units."
    },
    "rarity": "uncommon",
    "targets_room": true,
    "targetless": true,
    "class": "ClassBanished",
    "card_art": "@GiveEveryoneArmorCardArt",
    "pools": ["MegaPool"],
    "effects": ["@GiveAllUnitsArmor"]
  }
],
"effects": [
  {
    "id": "GiveAllUnitsArmor",
    "name": "CardEffectAddStatusEffect",
    "target_mode": "room",
    "target_team": "both",
    "param_status_effects": [
      {
        "status": "armor",
        "count": 2
      }
    ]
  }
],
"game_objects": [
  {
    "id": "GiveEveryoneArmorCardArt",
    "type": "card_art",
    "extensions": {
      "card_art": {
        "sprite": "@GiveEveryoneArmorSprite"
      }
    }
  }
],
"sprites": [
  {
    "id": "GiveEveryoneArmorSprite",
    "path": "textures/GiveEveryoneArmor.png"
  }
]
```

### Breaking Down the Fields

You’ll notice that this card looks very similar to **Not Horn Break**.  
Let’s focus only on the important differences.

- **`descriptions`** — `[armor]` is a special placeholder that is automatically replaced with the localization for **Armor**.  
  `[effect0.status0.power]` references the number of stacks of the first status effect in the first effect.

> [!IMPORTANT] 
> Never hardcode numbers in your descriptions! In this case Status stacks can be modified dynamically by upgrades such as **Doublestack** or **Dualism**, and hardcoding values will make your text inaccurate when these are applied to the card.

#### **Targeting**

 The way this card targets units is different.

- **`targetless: true`** — This card does **not** target a specific character. Instead, it applies its effect to every valid target in the room automatically.
- **`target_mode: "room"`** — Because we want the effect to apply to all units on the floor, we use `"room"` as the target mode. This tells the game to find all characters in that room.
- **`target_team: "both"`** — Ensures the effect applies to both friendly and enemy units.

### Effects

The full effect definition for reference:

```json
"effects": [
  {
    "id": "GiveAllUnitsArmor",
    "name": "CardEffectAddStatusEffect",
    "target_mode": "room",
    "target_team": "both",
    "param_status_effects": [
      {
        "status": "armor",
        "count": 2
      }
    ]
  }
]
```

#### Field Details

- **`name`** — This determines the effect type. In this case, we use `CardEffectAddStatusEffect`, a very general-purpose effect used by almost all cards that apply status effects.  
  
> [!TIP]
> If you’re curious, you can look up these classes in a C# decompiler to see how they work internally.

- **`param_status_effects`** — This works like `param_int` but for **status effects**. It defines what effect to apply and how many stacks to give.
  
  ```json
  "param_status_effects": [
    {
      "status": "armor",
      "count": 2
    } 
  ]
  ```
  
  - `status` — The internal ID of the status effect to apply.
  
  - `count` — How many stacks of that status effect to give.
  
> [!WARNING]
> Only include **one** status effect in this list. If you provide multiple, `CardEffectAddStatusEffect` will pick one at random when the effect plays.

- **`param_int`** *(optional)* — For this CardEffect, `param_int` is interpreted as a **chance (0–100)** to apply the status effect.  
  If omitted, the chance defaults to 100%.  
  
> [!NOTE]
> This is different from how `param_int` works in `CardEffectDamage`, so always check what each effect class uses it for. You can look up the class in a C# Decompiler and look for the `CreateEditorInspectorDescriptions` function which should explain the fields the effect uses and what they do.

### Testing Your Card

Add **Give Everyone Armor** to your starter deck, then start a run to verify that:

- It appears with the right name and cost.

- Its description shows **“Apply Armor 2 to all units.”**

- When played, all characters in the selected room gain 2 Armor.

If everything works, congratulations — you’ve just created your first **status effect card**!

---

## Not Razorsharp Edge (Card that applies upgrades)

Overview: This is a card that applies a CardUpgrade to a unit. Basics of CardUpgrades.

Next we will touch upon another thing cards can do, apply upgrades to characters. Here we will be recreating another classic Razorsharp Edge. This card as you may know gives a unit an upgrade +10 attack damage but -2 health.

```
"cards": [
  {
    "id": "NotRazorsharpEdge",
    "cost": 1,
    "names": {
      "english": "Not Razorsharp Edge",
    },
    "descriptions": {
      "english": "Apply +[effect0.upgrade.bonusdamage] and [effect0.upgrade.bonusp] to a unit."
    },
    "rarity": "uncommon",
    "targets_room": true,
    "targetless": false,
    "class": "ClassBanished",
    "card_art": "@NotRazorsharpEdge",
    "pools": [
      "MegaPool"
    ],
    "effects": [
      {
        "id": "@ApplyUpgrade"
      }
    ]
  }
],
"effects": [
  {
    "id": "ApplyUpgrade",
    "name": "CardEffectAddTempCardUpgradeToUnits",
    "target_mode": "drop_target_character",
    "target_team": "both",
    "param_upgrade": "@TenAttackMinusTwoHealth"
    "param_bool": false
  }
],
"upgrades": [
  {
    "id": "TenAttackMinusTwoHealth",
    "bonus_damage": 10,
    "bonus_hp": -2
  }
],
"game_objects": [
  {
    "id": "NotRazorsharpEdge",
    "type": "card_art",
    "extensions":
    {
      "card_art": 
      {
        "sprite": "@NotRazorsharpEdge"
      }
    }
  }
],
"sprites": [
  {
    "id": "NotRazorsharpEdge",
    "path": "textures/NotRazorsharpEdge.png"
  }
]
```

- `descriptions`: More special replacement text syntax. Here `effect0.upgrade` references param_upgrade of the first CardEffect in the card. We then get the bonus_damage and bonus_hp of the CardUpgrade.

Effects list

- `name`: A new CardEffect type. CardEffectAddTempCardUpgradeToUnits, despite its name. Allows you to apply a CardUpgrade to Units, either transient (until it dies), temporary (until the end of the scenario), or permanently (lasting the rest of the run). Usually with stat upgrades to keep the convention you will want them to apply until the end of the scenario.
- `param_upgrade`: The CardUpgrade to apply. This is a reference to the "upgrades" list. Remember to reference an object within your own plugin don't forget the @ before the id.
- `param_bool`: I just tossed this in to illustrate the different knobs of this card effect. Because I set this to false the CardEffect will apply the upgrade temporarily. If you want a permanent upgrade then set it to true.
- `param_bool2`: If you wanted a transient upgrade set this to true. By default boolean params will be false so leaving it out makes it false. I will explain how CardUpgrades work in the next section.

Upgrades list

- `bonus_damage` / `bonus_hp`: self explanatory. These parameters increase or decrease the attack damage or health of a unit here.

### On CardUpgrades.

So this card effect upgrades a character. How the upgrade process works is first the upgrade is applied to a character changing it's stats (among other things).
Then the Upgrade is applied to the characters spawner card if it is a monster.

When a card is upgraded it is applied to a list of upgrades that are either temporary or permanent. The temporary upgrades are cleared at the end of battle.

If a monster card is upgraded the next time you play that card the character gets the upgraded stats from the upgrades previously applied to the card.

So going back to the CardEffectAddTempCardUpgradeToUnits
`param_bool2` controls if the card upgrade is applied to the spawner card.
`param_bool` controls whether the card upgrade goes to a cards temporary or permanent upgrades.

## Play Other Cards (Card w/ a scaling effect)

Overview: This is a card that applies a scaled CardUpgrade to a unit. Scaling CardTraits.

For this tutorial's next card, we shall create the ominously-named-but-otherwise-innocent "Play Other Cards." For the low cost of 2 energy, you can give one of your monsters +2 attack *per card played in this battle.* It serves as an introduction to scaling effects.

As usual, download the art from [here](https://i.postimg.cc/CLnv4fJS/playothercards.png), then gaze upon the code below.

```
"cards": [
  {
    "id": "PlayOthercards",
    "cost": 2,
    "names": {
      "english": "Play Other Cards",
    },
    "descriptions": {
      "english": "Apply +[trait0.power][attack] per card played this battle."
    },
    "rarity": "rare",
    "targets_room": true,
    "targetless": false,
    "class": "ClassBanished",
    "card_art": "@PlayOtherCardsCardArt",
    "pools": [
      "MegaPool"
    ],
    "traits": [
      {
        "id": "@PlayOtherCardsScalingTrait"
      }
    ],
    "effects": [
      {
        "id": "@ApplyScaledUpgrade"
      }
    ]
  }
],
"effects": [
  {
    "id": "ApplyScaledUpgrade",
    "name": "CardEffectAddTempCardUpgradeToUnits",
    "target_mode": "drop_target_character",
    "target_team": "both",
    "param_upgrade": "@PlayOtherCardsUpgrade"
  }
],
"traits": [
  {
    "id": "PlayOtherCardsScalingTrait",
    "name": "CardTraitScalingUpgradeUnitAttack"
    "track_type": "any_card_played",
    "entry_duration": "this_battle",
    "param_int": 2,
  }
]
"upgrades": [
  {
    "id": "PlayOthercardsUpgrade",
    "bonus_damage": 0,
  }
],
"game_objects": [
  {
    "id": "PlayOtherCardsCardArt",
    "type": "card_art",
    "extensions":
    {
      "card_art": 
      {
        "sprite": "@PlayOtherCards"
      }
    }
  }
],
"sprites": [
  {
    "id": "PlayOtherCards",
    "path": "textures/PlayOtherCards.png"
  }
]
```

This sort of scheme is generally how the game handles variable effects. Let's go over the things that changed:

- `description`: To access fields from your traits you just say [trait0.name] here we want param_int so we say power. You know how some cards have sprites in their descriptions, like for, say, the attack symbol? This is how it's done. [attack] will be replaced by the associated sprite.

Effects List

- Nothing interesting here again we use `CardEffectAddTempCardUpgradeToUnits` for this

Upgrades List

- `bonus_damage`: This sets the base amount of damage to gain. We set it to 0 since we want 2 * (number of cards played this battle). The CardTrait does the 2*cards part for us.

Traits List

- `name`: We want to scale an upgrade and only its attack stat. So we use `CardTraitScalingUpgradeUnitAttack`. Its important to only use this CardTrait with spell cards.
- `track_type`: This is the statistic the trait will use to scale the upgrade. In this case, we use AnyCardPlayed, which you may be shocked to hear increments any time a card is played.
- `entry_duration`: This determines the the length of the measurement of the statistic. You can specify This Turn, Previous Turn, or the Entire Battle. Here we want this battle so we use the value this_battle
- `param_int`: The purpose of this field, as with effects, varies by trait type. In this case, it's how much attack the unit gains per the tracked statistic. The statistic gets the numgber of cards played this battle, and then it takes that number and multiplies by param_int here.

Add it to your starting deck, hop into a battle, play other cards, and notice how the card gradually ramps up in damage.

A last note, an observant reader might notice that this card did not have a fancy keyword added to it automatically. As mentioned in [Anatomy of a Card](Anatomy-of-a-Card), Not all CardTraits are keywords. `CardTraitScalingUpgradeUnitAttack` is a CardTrait that doesn't add text to the card.

## Pyre Sharpener (Card with a Trigger)

Overview: CardTriggers, Unplayable cards, CardEffect that affects the pyre.

The next card touches on cards with triggers. So far, all the cards have only had effects that play when you play the card in battle. You can add triggers to a card to have different effects play when the trigger's condition is met. Triggers on cards are represented with a `CardTriggerEffect`. A `CardTriggerEffect` has a Trigger type and a list of CardEffects to play when the Trigger is activated.

With that, let's make a card that has a Reserve trigger that gives your pyre +3 attack.  If you recall, Reserve triggers at the end of the turn if the card is in your hand. The card is also unplayable, meaning you can't play this card like other cards. This card's name is called Pyre Sharpener.

```
"cards": [
  {
    "id": "PyreSharpener",
    "cost": 0,
    "cost_type": "unplayable",
    "names": {
      "english": "Pyre Sharpener",
    },
    "rarity": "common",
    "targets_room": "false",
    "targetless": false,
    "class": "ClassBanished",
    "card_art": "@PyreSharpenerArt",
    "traits": [
      {
        "id": "@Unplayable"
      }
    ],
    "triggers": [
      {
        "id": "@BuffThePyreOnUnplayed"
      }
    ],
    "pools": [
      "MegaPool"
    ],
  }
],
"traits": [
  {
    "id": "Unplayable",
    "name": "CardTraitUnplayable"
  }
],
"effects": [
  {
    "id": "BuffThePyre",
    "name": "CardEffectBuffDamage",
    "target_mode": "pyre",
    "param_int": 3
  }
],
"card_triggers": [
  {
    "id": "BuffThePyreOnUnplayed",
    "trigger": "on_onplayed_positive",
    "descriptions": {
      "english": "Apply +[effect0.power][attack] to your Pyre."
    },
    "effects": [
      {
        "id": "@BuffThePyre"
      }
    ]
  }
],
"game_objects": [
  {
    "id": "PyreSharpenerArt",
    "type": "card_art",
    "extensions":
    {
      "card_art": 
      {
        "sprite": "@PyreSharpener"
      }
    }
  }
],
"sprites": [
  {
    "id": "PyreSharpener",
    "path": "textures/PyreSharpener.png"
  }
]
```

Some interesting things to go over.

- `cost_type`: Little known fact this setting actually doesn't make the card unplayable. It removes the ember icon from the card.
- `descriptions` (absensce): You may notice the card has no description. This is intended as CardTriggers add themselves to the card text.

Traits List

- `traits0.name`: If you were wondering how to make a card actually non-playable, it's done through a CardTrait. Here we use `CardTraitUnplayable` to make the card actually non-playable.

Effects List

- `effects0.name`: `CardEffectBuffDamage` is a card effect that *temporarily* buffs damage, you should only use it with heroes or the pyre. Otherwise if the monster had endless and it dies the buffs applied via this effect don't carry over. Its okay to use this with the pyre because of course if it dies its game over!
- `effects0.target_mode`: "pyre" is how you make a card target the pyre.

Card Triggers List

- `card_triggers0.trigger`: This is the in-game trigger type. Reserve corresponds to either on_unplayed_positive or on_unplayed_negative.
- `card_triggers0.description`: Triggers have descriptions! Triggers will add themselves to the Card text, so there's no need to set description within the card this time. It's better to set the description within the trigger as you can properly use the substitution text `[effect0.power]` here.

So add this card to your initial deck and give it a whirl. You may notice the card looks different than other cards. CardTraits can also change how a card looks, and CardTriggerEffects can as well!