In this tutorial, we'll create several increasingly complex spell cards. For now, we'll add them to the Banished clan.

## Almost Horn Break

The first spell we're going to make is similar to the classic from Hellhorned Horn Break. It's a card that deals 5 damage and has the Piercing trait. It will also use fully custom (non-animated) art.

That's not the only thing I've prepared for us, though! Going through this line-by-line's a bit hard to follow, so I will drop the whole darn card on you and explain it afterward. Here:

```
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
    "card_art_reference": "@NotHornBreak",
    "pools": [
      "MegaPool"
    ],
    "traits": [
      {
        "id": "@Piercing"
      }
    ],
    "effects": [
      {
        "id": "@Deal5Damage"
      }
    ]
  }
],
"traits": [
  {
    "id": "Piercing",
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
    "id": "NotHornBreak",
    "type": "card_art",
    "extensions":
    {
      "card_art": 
      {
        "sprite": "@NotHornBreak"
      }
    }
  }
],
"sprites": [
  {
    "id": "NotHornBreak",
    "path": "textures/NotHornBreak.png"
  }
]
```

This is very long and intimidating, but it's actually extremely simple. Promise. Let's go through one field at a time:

- `id`: This is the internal ID of your card. Each Card, Trait, Effect whatever needs to have a unique ID.
- `names`: This specifies the names of the card in various languages. The game supports 10 langauges (english, franch, german, russian, portuguese, chinese, spanish, chinese_traditional, korean, and japanese) the field names are the ones just listed.
- `descriptions`: This is the card text, excluding traits like piercing (which add themselves). Note the `[effect0.power]`. This is how you get numbers to show up in your card description. Don't hardcode them! otherwise, you will break shop upgrades! Get them from your effects instead. In this case, it'll get the power (param_int) of the effect at index 0 in the card's effects list.
- `cost`: The ember cost. Pretty self-explanatory.
- `rarity`: The valid rarities are common, uncommon, rare, and champion.
- `targets_room` and `Targetless`: Values for these aren't always obvious. When in doubt, look up a card with a similar targeting mechanism in [MonsterTrainGameData](https://github.com/brandonandzeus/MonsterTrainGameData/tree/main/CardData) and copy it.
- `class`: This is the clan name (ClassBanished, ClassPyreborne, or a Custom one)
- `card_art_reference`: This is an ID to a card_art GameObject. The @ makes the framework refer to an object within your own JSON don't forget it when you want to reference an object!
- `pools`: The card pools the card can appear in. For almost all spell cards, you'll want to put them into the MegaPool, which is the one used by the game for most things.
- `traits`: These are references to CardTraits we want on the card. Like card_art_reference we want to reference something from the traits list so don't forget the @.
- `effects`: Same as above.

The Traits list
This is where we define CardTraits that the card uses. We give each CardTrait an id so when the card is made it knows which CardTrait to reference. 
- `name` - This is the more important parameter, this defines which CardTrait class to use. If you aren't a programmer, this determines what CardTrait to use. Here the Piercing keyword internally is handled by the CardTrait class `CardTraitIgnoreArmor`. We specify which class to use via `name` of the CardTrait.

The Effects list
This is where we define CardEffects that the card uses. We give each CardEffect an id so when the card is made it knows which CardEffect to reference.
- `name` - Like CardTrait this is the more important parameter. To non programmers this is the command that tells the game what effect to play. To programmers this is the CardEffect class to use. Here we want `CardEffectDamage` which is a CardEffect that does damage of course!
- `target_mode` - A basic parameter of the CardEffect we can tell the CardEffect what to target. "drop_target_character" just means the Character selected as a target.
- `target_team` - This parameter filters the list of possible targets from `target_mode`. Here we want to be able to target **both** Heroes (enemy units) and Monsters (friendly units) so we say both.
- `param_int` - Finally this parameter specifies a number. The meaning of this depends on the CardEffect. Since we are specifying CardEffectDamage this specifies the base amount of damage to apply. Tying back into `descriptions` you can fetch this value in a description by [effectX.power] where X is the index of the effect within the card.

Lastly we specify the card_art_reference which refers to a CardArt GameObject the framework builds for us. We give it a sprite to use for the artwork. This is done through the game_object and sprites list in the JSON file. This is always be the similar for each card we make just with a different sprite.