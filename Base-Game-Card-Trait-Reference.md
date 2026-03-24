# CardTrait

## Table of Contents

- [CardTraitAddCardUpgradeOnMoonPhase](#cardtraitaddcardupgradeonmoonphase)
- [CardTraitAddDamagePerStatusEffect](#cardtraitadddamageperstatuseffect)
- [CardTraitAddMagicPowerToAttackDamage](#cardtraitaddmagicpowertoattackdamage)
- [CardTraitAllowUpgradeOnCardType](#cardtraitallowupgradeoncardtype)
- [CardTraitCopyOnPlay](#cardtraitcopyonplay)
- [CardTraitCorruptRestricted](#cardtraitcorruptrestricted)
- [CardTraitCorruptState](#cardtraitcorruptstate)
- [CardTraitCostReduceCharactersInTowerState](#cardtraitcostreducecharactersintowerstate)
- [CardTraitCraftedSpike](#cardtraitcraftedspike)
- [CardTraitDamageOverflow](#cardtraitdamageoverflow)
- [CardTraitDistinct](#cardtraitdistinct)
- [CardTraitDrawInDeploymentPhase](#cardtraitdrawindeploymentphase)
- [CardTraitDrawOnPlay](#cardtraitdrawonplay)
- [CardTraitDummy](#cardtraitdummy)
- [CardTraitEphemeral](#cardtraitephemeral)
- [CardTraitExhaustState](#cardtraitexhauststate)
- [CardTraitFreeze](#cardtraitfreeze)
- [CardTraitGraftedEquipment](#cardtraitgraftedequipment)
- [CardTraitHeavy](#cardtraitheavy)
- [CardTraitIgnoreArmor](#cardtraitignorearmor)
- [CardTraitIncreaseCostOfCardsInHand](#cardtraitincreasecostofcardsinhand)
- [CardTraitInfusion](#cardtraitinfusion)
- [CardTraitInscryptionCorpseEater](#cardtraitinscryptioncorpseeater)
- [CardTraitIntrinsicState](#cardtraitintrinsicstate)
- [CardTraitJuice](#cardtraitjuice)
- [CardTraitJuice3](#cardtraitjuice3)
- [CardTraitJuice4](#cardtraitjuice4)
- [CardTraitLevelMonsterState](#cardtraitlevelmonsterstate)
- [CardTraitLimitedRange](#cardtraitlimitedrange)
- [CardTraitMagneticState](#cardtraitmagneticstate)
- [CardTraitModifyCardTriggerSlayFireCount](#cardtraitmodifycardtriggerslayfirecount)
- [CardTraitModifyDragonsHoardCap](#cardtraitmodifydragonshoardcap)
- [CardTraitMultiplyDamagePerStatusEffect](#cardtraitmultiplydamageperstatuseffect)
- [CardTraitPermafrost](#cardtraitpermafrost)
- [CardTraitPersistent](#cardtraitpersistent)
- [CardTraitRefine](#cardtraitrefine)
- [CardTraitResetFullCostReductionUpgrades](#cardtraitresetfullcostreductionupgrades)
- [CardTraitRetain](#cardtraitretain)
- [CardTraitReturnToHandEquipment](#cardtraitreturntohandequipment)
- [CardTraitSalvage](#cardtraitsalvage)
- [CardTraitScalingAddCardUpgradeAtDragonsHoardThreshold](#cardtraitscalingaddcardupgradeatdragonshoardthreshold)
- [CardTraitScalingAddCards](#cardtraitscalingaddcards)
- [CardTraitScalingAddDamage](#cardtraitscalingadddamage)
- [CardTraitScalingAddDamagePerCard](#cardtraitscalingadddamagepercard)
- [CardTraitScalingAddEffectApplications](#cardtraitscalingaddeffectapplications)
- [CardTraitScalingAddEnergy](#cardtraitscalingaddenergy)
- [CardTraitScalingAddForged](#cardtraitscalingaddforged)
- [CardTraitScalingAddMagicPower](#cardtraitscalingaddmagicpower)
- [CardTraitScalingAddStatusEffect](#cardtraitscalingaddstatuseffect)
- [CardTraitScalingAdjustCapacity](#cardtraitscalingadjustcapacity)
- [CardTraitScalingAdvanceMoonPhase](#cardtraitscalingadvancemoonphase)
- [CardTraitScalingBuffDamage](#cardtraitscalingbuffdamage)
- [CardTraitScalingByConsumedTempCardUpgradeToCard](#cardtraitscalingbyconsumedtempcardupgradetocard)
- [CardTraitScalingCardDrawCountPerPile](#cardtraitscalingcarddrawcountperpile)
- [CardTraitScalingDrawAdditionalNextTurn](#cardtraitscalingdrawadditionalnextturn)
- [CardTraitScalingFeederRules](#cardtraitscalingfeederrules)
- [CardTraitScalingHeal](#cardtraitscalingheal)
- [CardTraitScalingHealTrain](#cardtraitscalinghealtrain)
- [CardTraitScalingMagicPowerOnMoonPhase](#cardtraitscalingmagicpoweronmoonphase)
- [CardTraitScalingReduceCost](#cardtraitscalingreducecost)
- [CardTraitScalingRemoveStatusEffect](#cardtraitscalingremovestatuseffect)
- [CardTraitScalingReturnConsumedCards](#cardtraitscalingreturnconsumedcards)
- [CardTraitScalingRewardGold](#cardtraitscalingrewardgold)
- [CardTraitScalingStatusEffectPerPile](#cardtraitscalingstatuseffectperpile)
- [CardTraitScalingTempCardUpgradeToCard](#cardtraitscalingtempcardupgradetocard)
- [CardTraitScalingUpgradeUnitAttack](#cardtraitscalingupgradeunitattack)
- [CardTraitScalingUpgradeUnitHealth](#cardtraitscalingupgradeunithealth)
- [CardTraitScalingUpgradeUnitSize](#cardtraitscalingupgradeunitsize)
- [CardTraitScalingUpgradeUnitStatusEffect](#cardtraitscalingupgradeunitstatuseffect)
- [CardTraitSelfPurge](#cardtraitselfpurge)
- [CardTraitShowCardTargets](#cardtraitshowcardtargets)
- [CardTraitSpellAffinity](#cardtraitspellaffinity)
- [CardTraitStrongerMagicPower](#cardtraitstrongermagicpower)
- [CardTraitTrample](#cardtraittrample)
- [CardTraitTreasure](#cardtraittreasure)
- [CardTraitUnplayable](#cardtraitunplayable)
- [CardTraitUnpurgable](#cardtraitunpurgable)


## CardTraitAddCardUpgradeOnMoonPhase

### Parameters

- `param_int`: Active Moon Phases^ - Phases when upgrade is applied.<br><br>Upgrade will be automatically removed (including any upgrade Traits) when Out-of-Phase.

  **Valid values:**

  | Value | Meaning |
  |---:|---|
  | 1 | New |
  | 2 | Full |
  | 4 | None |

- `param_int_2`: Moon Phase Modifier Mode^ - How Moon Phase Modifiers for rooms impact when upgrade is applied.<br><br>Additive - Global Phase and Modifiers are valid.<br>Exclusive - Modifiers override Global Phase<br>Ignore - Modifiers always ignored

  **Valid values:**

  | Value | Meaning |
  |---:|---|
  | 0 | Additive |
  | 1 | Exclusive |
  | 2 | Ignore |

- `param_upgrade`: Upgrade to Apply^ - Automatically removed (including any upgrade Traits) when Out-of-Phase

- `param_bool`: Highlight Card

- `param_description`: Description

- `param_tracked_value`: Tracked Value

- `param_entry_duration`: Entry Duration

- `param_card_type`: Card Type

- `param_subtype`: Subtype

- `param_status_effects`: Status Effects

- `param_team`: Team


## CardTraitAddDamagePerStatusEffect

### Parameters

- `param_status_effects`: Status Effects

- `param_int`: Damage Per Status Stack

- `param_bool`: Count Attacker Status Stacks^ - TRUE - Stacks on Attacker<br><br>FALSE - Stacks on Target

- `param_int_2`: Allowed Status Types

  **Valid values:**

  | Value | Meaning |
  |---:|---|
  | 0 | UseList |
  | 1 | All |
  | 2 | AllDebuffs |
  | 3 | AllBuffs |


## CardTraitAddMagicPowerToAttackDamage

### Parameters

- `param_tracked_value`: Tracked Value

- `param_entry_duration`: Entry Duration

- `param_card_type`: Card Type

- `param_subtype`: Subtype

- `param_status_effects`: Status Effects

- `param_team`: Team


## CardTraitAllowUpgradeOnCardType

### Parameters

- `param_card_type`: Prevent Card Type


## CardTraitCopyOnPlay

### Parameters

- `param_int`: Num Copies

- `param_upgrade`: Card Upgrade


## CardTraitCorruptRestricted

### Parameters

- `param_int`: Corruption Amount Required In Room^ - Cards with Corrupt Restricted may only be played in a room that has some amount of Corruption.

- `param_bool`: Check corruption amount from character room^ - The corruption amount will be checked from the room the character is in (not from the destination).


## CardTraitCorruptState

_This class has no documented parameters._



## CardTraitCostReduceCharactersInTowerState

### Parameters

- `param_subtype`: Character Subtype

- `param_int`: Cost Multiplier


## CardTraitCraftedSpike

_This class has no documented parameters._



## CardTraitDamageOverflow

### Parameters

- `param_int`: Overflow targets

  **Valid values:**

  | Value | Meaning |
  |---:|---|
  | 0 | FriendlyTeam |
  | 1 | OpposingTeam |
  | 2 | HeroTeam |
  | 3 | MonsterTeam |


## CardTraitDistinct

_This class has no documented parameters._



## CardTraitDrawInDeploymentPhase

_This class has no documented parameters._



## CardTraitDrawOnPlay

### Parameters

- `param_int`: Num Drawn

- `param_upgrade`: Card Upgrade


## CardTraitDummy

_This class has no documented parameters._



## CardTraitEphemeral

_This class has no documented parameters._



## CardTraitExhaustState

_This class has no documented parameters._



## CardTraitFreeze

_This class has no documented parameters._



## CardTraitGraftedEquipment

_This class has no documented parameters._



## CardTraitHeavy

_This class has no documented parameters._



## CardTraitIgnoreArmor

_This class has no documented parameters._



## CardTraitIncreaseCostOfCardsInHand

### Parameters

- `param_int`: Energy Increase

- `param_card_type`: Card Type^ - Apply to this type of card in hand.


## CardTraitInfusion

_This class has no documented parameters._



## CardTraitInscryptionCorpseEater

_This class has no documented parameters._



## CardTraitIntrinsicState

_This class has no documented parameters._



## CardTraitJuice

_This class has no documented parameters._



## CardTraitJuice3

_This class has no documented parameters._



## CardTraitJuice4

_This class has no documented parameters._



## CardTraitLevelMonsterState

### Parameters

- `param_card`: The card.


## CardTraitLimitedRange

_This class has no documented parameters._



## CardTraitMagneticState

_This class has no documented parameters._



## CardTraitModifyCardTriggerSlayFireCount

### Parameters

- `param_int`: Bonus Fire Count

- `param_bool`: Suppress Firing Trigger^ - If TRUE, 'Bonus Fire Count' param is ignored

- `param_team`: Team

- `param_tracked_value`: Tracked Value

- `param_entry_duration`: Entry Duration

- `param_card_type`: Card Type

- `param_subtype`: Subtype

- `param_status_effects`: Status Effects


## CardTraitModifyDragonsHoardCap

### Parameters

- `param_int`: Adjust Dragons Hoard Cap

- `param_tracked_value`: Tracked Value

- `param_entry_duration`: Entry Duration

- `param_card_type`: Card Type

- `param_subtype`: Subtype

- `param_status_effects`: Status Effects

- `param_team`: Team


## CardTraitMultiplyDamagePerStatusEffect

### Parameters

- `param_status_effects`: Status Effects

- `param_float`: Damage Multiplier

- `param_bool`: Also Multiply by Stack Count?


## CardTraitPermafrost

_This class has no documented parameters._



## CardTraitPersistent

_This class has no documented parameters._



## CardTraitRefine

### Parameters

- `param_int`: Refine Bonus^ - Additional forge/ember gained when this card is Smelted.


## CardTraitResetFullCostReductionUpgrades

_This class has no documented parameters._



## CardTraitRetain

_This class has no documented parameters._



## CardTraitReturnToHandEquipment

_This class has no documented parameters._



## CardTraitSalvage

_This class has no documented parameters._



## CardTraitScalingAddCardUpgradeAtDragonsHoardThreshold

### Parameters

- `param_int`: Dragons Hoard Threshold

- `param_upgrade`: Upgrade at Threshold

- `param_tracked_value`: Tracked Value

- `param_entry_duration`: Entry Duration

- `param_card_type`: Card Type

- `param_subtype`: Subtype

- `param_status_effects`: Status Effects

- `param_team`: Team


## CardTraitScalingAddCards

### Parameters

- `param_int`: Num Cards Multiplier

- `param_bool`: Disable Further Deck Pile Draws This Turn^ - No more card draws from subsequent effects allowed this turn

- `param_tracked_value`: Tracked Value

- `param_entry_duration`: Entry Duration

- `param_card_type`: Card Type

- `param_subtype`: Subtype

- `param_status_effects`: Status Effects

- `param_team`: Team


## CardTraitScalingAddDamage

### Parameters

- `param_int`: Damage Per Stat

- `param_float`: Damage Multiplier

- `param_bool`: Trait Damage adds to other Effect Damage^ - TRUE - All Accumulated Damage is Applied<br><br>FALSE - Only Damage from this Trait is Applied

- `param_tracked_value`: Tracked Value

- `param_entry_duration`: Entry Duration

- `param_card_type`: Card Type

- `param_subtype`: Subtype

- `param_status_effects`: Status Effects

- `param_team`: Team


## CardTraitScalingAddDamagePerCard

### Parameters

- `param_int`: Damage Per Stat

- `param_card`: Scaling Card Data

- `param_float`: Damage Multiplier

- `param_tracked_value`: Tracked Value

- `param_entry_duration`: Entry Duration

- `param_card_type`: Card Type

- `param_subtype`: Subtype

- `param_status_effects`: Status Effects

- `param_team`: Team


## CardTraitScalingAddEffectApplications

### Parameters

- `param_int`: Applications Per Stat

- `param_tracked_value`: Tracked Value

- `param_entry_duration`: Entry Duration

- `param_card_type`: Card Type

- `param_subtype`: Subtype

- `param_status_effects`: Status Effects

- `param_team`: Team


## CardTraitScalingAddEnergy

### Parameters

- `param_int`: Energy Per Stat

- `param_bool`: Next Turn

- `param_tracked_value`: Tracked Value

- `param_entry_duration`: Entry Duration

- `param_card_type`: Card Type

- `param_subtype`: Subtype

- `param_status_effects`: Status Effects

- `param_team`: Team


## CardTraitScalingAddForged

### Parameters

- `param_int`: Forged Count Per Stat

- `param_tracked_value`: Tracked Value

- `param_entry_duration`: Entry Duration

- `param_card_type`: Card Type

- `param_subtype`: Subtype

- `param_status_effects`: Status Effects

- `param_team`: Team


## CardTraitScalingAddMagicPower

### Parameters

- `param_int`: Magic Power Per Stat

- `param_float`: Magic Power Multiplier

- `param_description`: Additional Card Text Suffix

- `param_bool`: Trait Magic Power adds to other Effect Damage/Healing^ - TRUE - All Accumulated Damage/Healing is Applied<br><br>FALSE - Only Magic Power from this Trait is Applied

- `param_tracked_value`: Tracked Value

- `param_entry_duration`: Entry Duration

- `param_card_type`: Card Type

- `param_subtype`: Subtype

- `param_status_effects`: Status Effects

- `param_team`: Team


## CardTraitScalingAddStatusEffect

### Parameters

- `param_int`: Stacks Per Stat

- `param_int_2`: Status Effect Filter^ - Which Status Effects can be affected

  **Valid values:**

  | Value | Meaning |
  |---:|---|
  | 0 | AnyInStatusEffectParamList |
  | 1 | AnyFlaggedIsPropagatable |
  | 2 | HordeOnly |

- `param_status_effects`: Status Effects

- `param_bool`: Only Apply if Source Stacks 0^ - Only applies the scaling if the incoming status effect stacks are 0.

- `param_tracked_value`: Tracked Value

- `param_entry_duration`: Entry Duration

- `param_card_type`: Card Type

- `param_subtype`: Subtype

- `param_team`: Team


## CardTraitScalingAdjustCapacity

### Parameters

- `param_int`: Amount per Stat

- `param_tracked_value`: Tracked Value

- `param_entry_duration`: Entry Duration

- `param_card_type`: Card Type

- `param_subtype`: Subtype

- `param_status_effects`: Status Effects

- `param_team`: Team


## CardTraitScalingAdvanceMoonPhase

### Parameters

- `param_float`: Moon Phase Advance Per Stack

- `param_tracked_value`: Tracked Value

- `param_entry_duration`: Entry Duration

- `param_card_type`: Card Type

- `param_subtype`: Subtype

- `param_status_effects`: Status Effects

- `param_team`: Team


## CardTraitScalingBuffDamage

### Parameters

- `param_int`: Stacks Per Stat

- `param_tracked_value`: Tracked Value

- `param_entry_duration`: Entry Duration

- `param_card_type`: Card Type

- `param_subtype`: Subtype

- `param_status_effects`: Status Effects

- `param_team`: Team


## CardTraitScalingByConsumedTempCardUpgradeToCard

### Parameters

- `param_int`: Amount Per Stat


## CardTraitScalingCardDrawCountPerPile

### Parameters

- `param_int`: Modifier Amount

- `param_int_2`: Target Card Pile^ - Pile to Count cards from

  **Valid values:**

  | Value | Meaning |
  |---:|---|
  | 0 | DeckPile |
  | 1 | DiscardPile |
  | 2 | ExhaustedPile |
  | 3 | HandPile |
  | 4 | KeepInStandBy |
  | 5 | DeckPileTop |
  | 6 | None |
  | 7 | DeckPileRandom |
  | 8 | EatenPile |

- `param_int_3`: Pile Count Threshold^ - There must be at least this many cards in the target pile in order to add the modifier

- `param_bool`: Apply Modifier Per Threshold^ - Scale bonus each succesive time it hits the Pile Count Threshold


## CardTraitScalingDrawAdditionalNextTurn

### Parameters

- `param_int`: Num Cards Multiplier

- `param_tracked_value`: Tracked Value

- `param_entry_duration`: Entry Duration

- `param_card_type`: Card Type

- `param_subtype`: Subtype

- `param_status_effects`: Status Effects

- `param_team`: Team


## CardTraitScalingFeederRules

### Parameters

- `param_int`: Energy Per Stat

- `param_tracked_value`: Tracked Value

- `param_entry_duration`: Entry Duration

- `param_card_type`: Card Type

- `param_subtype`: Subtype

- `param_status_effects`: Status Effects

- `param_team`: Team


## CardTraitScalingHeal

### Parameters

- `param_int`: Healing Per Stat

- `param_float`: Multiplier

- `param_tracked_value`: Tracked Value

- `param_entry_duration`: Entry Duration

- `param_card_type`: Card Type

- `param_subtype`: Subtype

- `param_status_effects`: Status Effects

- `param_team`: Team


## CardTraitScalingHealTrain

### Parameters

- `param_int`: Healing Per Stat

- `param_float`: Multiplier

- `param_tracked_value`: Tracked Value

- `param_entry_duration`: Entry Duration

- `param_card_type`: Card Type

- `param_subtype`: Subtype

- `param_status_effects`: Status Effects

- `param_team`: Team


## CardTraitScalingMagicPowerOnMoonPhase

### Parameters

- `param_int`: Active Moon Phases^ - Phases when Magic Power is boosted.

  **Valid values:**

  | Value | Meaning |
  |---:|---|
  | 1 | New |
  | 2 | Full |
  | 4 | None |

- `param_float`: Scaling Multiplier^ - Result will be rounded to the nearest Int

- `param_tracked_value`: Tracked Value

- `param_entry_duration`: Entry Duration

- `param_card_type`: Card Type

- `param_subtype`: Subtype

- `param_status_effects`: Status Effects

- `param_team`: Team


## CardTraitScalingReduceCost

### Parameters

- `param_int`: Energy Reduction Per Stat

- `param_tracked_value`: Tracked Value

- `param_entry_duration`: Entry Duration

- `param_card_type`: Card Type

- `param_subtype`: Subtype

- `param_status_effects`: Status Effects

- `param_team`: Team


## CardTraitScalingRemoveStatusEffect

### Parameters

- `param_int`: Stacks Per Stat

- `param_tracked_value`: Tracked Value

- `param_entry_duration`: Entry Duration

- `param_card_type`: Card Type

- `param_subtype`: Subtype

- `param_status_effects`: Status Effects

- `param_team`: Team


## CardTraitScalingReturnConsumedCards

### Parameters

- `param_int`: Cards Per Stat

- `param_tracked_value`: Tracked Value

- `param_entry_duration`: Entry Duration

- `param_card_type`: Card Type

- `param_subtype`: Subtype

- `param_status_effects`: Status Effects

- `param_team`: Team


## CardTraitScalingRewardGold

### Parameters

- `param_int`: Coins Per Stat

- `param_tracked_value`: Tracked Value

- `param_entry_duration`: Entry Duration

- `param_card_type`: Card Type

- `param_subtype`: Subtype

- `param_status_effects`: Status Effects

- `param_team`: Team


## CardTraitScalingStatusEffectPerPile

### Parameters

- `param_int`: Modifier Amount

- `param_int_2`: Target Card Pile^ - Pile to Count cards from

  **Valid values:**

  | Value | Meaning |
  |---:|---|
  | 0 | DeckPile |
  | 1 | DiscardPile |
  | 2 | ExhaustedPile |
  | 3 | HandPile |
  | 4 | KeepInStandBy |
  | 5 | DeckPileTop |
  | 6 | None |
  | 7 | DeckPileRandom |
  | 8 | EatenPile |

- `param_int_3`: Pile Count Threshold^ - There must be at least this many cards in the target pile in order to add the modifier

- `param_bool`: Apply Modifier Per Threshold^ - Scale bonus each succesive time it hits the Pile Count Threshold

- `param_status_effects`: Status Effects^ - Status Effects that will be modified by this CardTrait


## CardTraitScalingTempCardUpgradeToCard

### Parameters

- `param_int`: Amount Per Stat

- `param_tracked_value`: Tracked Value

- `param_entry_duration`: Entry Duration

- `param_card_type`: Card Type

- `param_subtype`: Subtype


## CardTraitScalingUpgradeUnitAttack

### Parameters

- `param_int`: Stacks Per Stat

- `param_int_3`: Upgrade Scaling Restriction^ - Restrictions on when to apply scaling

  **Valid values:**

  | Value | Meaning |
  |---:|---|
  | 0 | None |
  | 1 | ApplyScalingOnSpawnOnly |

- `param_tracked_value`: Tracked Value

- `param_entry_duration`: Entry Duration

- `param_card_type`: Card Type

- `param_subtype`: Subtype

- `param_status_effects`: Status Effects

- `param_team`: Team


## CardTraitScalingUpgradeUnitHealth

### Parameters

- `param_int`: Stacks Per Stat

- `param_int_3`: Upgrade Scaling Restriction^ - Restrictions on when to apply scaling

  **Valid values:**

  | Value | Meaning |
  |---:|---|
  | 0 | None |
  | 1 | ApplyScalingOnSpawnOnly |

- `param_tracked_value`: Tracked Value

- `param_entry_duration`: Entry Duration

- `param_card_type`: Card Type

- `param_subtype`: Subtype


## CardTraitScalingUpgradeUnitSize

### Parameters

- `param_int`: Stacks Per Stat

- `param_int_3`: Upgrade Scaling Restriction^ - Restrictions on when to apply scaling

  **Valid values:**

  | Value | Meaning |
  |---:|---|
  | 0 | None |
  | 1 | ApplyScalingOnSpawnOnly |

- `param_tracked_value`: Tracked Value

- `param_entry_duration`: Entry Duration

- `param_card_type`: Card Type

- `param_subtype`: Subtype


## CardTraitScalingUpgradeUnitStatusEffect

### Parameters

- `param_int`: Stacks Per Stat

- `param_int_3`: Upgrade Scaling Restriction^ - Restrictions on when to apply scaling

  **Valid values:**

  | Value | Meaning |
  |---:|---|
  | 0 | None |
  | 1 | ApplyScalingOnSpawnOnly |

- `param_tracked_value`: Tracked Value

- `param_entry_duration`: Entry Duration

- `param_card_type`: Card Type

- `param_subtype`: Subtype


## CardTraitSelfPurge

_This class has no documented parameters._



## CardTraitShowCardTargets

_This class has no documented parameters._



## CardTraitSpellAffinity

_This class has no documented parameters._



## CardTraitStrongerMagicPower

_This class has no documented parameters._



## CardTraitTrample

_This class has no documented parameters._



## CardTraitTreasure

_This class has no documented parameters._



## CardTraitUnplayable

_This class has no documented parameters._



## CardTraitUnpurgable

_This class has no documented parameters._
