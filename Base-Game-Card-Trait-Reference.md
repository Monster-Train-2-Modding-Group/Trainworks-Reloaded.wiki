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
- [CardTraitModifyArmorOnHit](#cardtraitmodifyarmoronhit)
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

- `paramInt`: Active Moon Phases^ - Phases when upgrade is applied.<br><br>Upgrade will be automatically removed (including any upgrade Traits) when Out-of-Phase.

  **Valid values:**

  | Value | Meaning |
  |---:|---|
  | 1 | New |
  | 2 | Full |
  | 4 | None |

- `paramInt2`: Moon Phase Modifier Mode^ - How Moon Phase Modifiers for rooms impact when upgrade is applied.<br><br>Additive - Global Phase and Modifiers are valid.<br>Exclusive - Modifiers override Global Phase<br>Ignore - Modifiers always ignored

  **Valid values:**

  | Value | Meaning |
  |---:|---|
  | 0 | Additive |
  | 1 | Exclusive |
  | 2 | Ignore |

- `paramCardUpgradeData`: Upgrade to Apply^ - Automatically removed (including any upgrade Traits) when Out-of-Phase

- `paramBool`: Highlight Card

- `paramDescription`: Description

- `paramTrackedValue`: Tracked Value

- `paramEntryDuration`: Entry Duration

- `paramCardType`: Card Type

- `paramSubtype`: Subtype

- `paramStatusEffects`: Status Effects

- `paramTeamType`: Team


## CardTraitAddDamagePerStatusEffect

### Parameters

- `paramStatusEffects`: Status Effects

- `paramInt`: Damage Per Status Stack

- `paramBool`: Count Attacker Status Stacks^ - TRUE - Stacks on Attacker<br><br>FALSE - Stacks on Target

- `paramInt2`: Allowed Status Types

  **Valid values:**

  | Value | Meaning |
  |---:|---|
  | 0 | UseList |
  | 1 | All |
  | 2 | AllDebuffs |
  | 3 | AllBuffs |


## CardTraitAddMagicPowerToAttackDamage

### Parameters

- `paramTrackedValue`: Tracked Value

- `paramEntryDuration`: Entry Duration

- `paramCardType`: Card Type

- `paramSubtype`: Subtype

- `paramStatusEffects`: Status Effects

- `paramTeamType`: Team


## CardTraitAllowUpgradeOnCardType

### Parameters

- `paramCardType`: Prevent Card Type


## CardTraitCopyOnPlay

### Parameters

- `paramInt`: Num Copies

- `paramCardUpgradeData`: Card Upgrade


## CardTraitCorruptRestricted

### Parameters

- `paramInt`: Corruption Amount Required In Room^ - Cards with Corrupt Restricted may only be played in a room that has some amount of Corruption.

- `paramBool`: Check corruption amount from character room^ - The corruption amount will be checked from the room the character is in (not from the destination).


## CardTraitCorruptState

_This class has no documented parameters._



## CardTraitCostReduceCharactersInTowerState

### Parameters

- `paramSubtype`: Character Subtype

- `paramInt`: Cost Multiplier


## CardTraitCraftedSpike

_This class has no documented parameters._



## CardTraitDamageOverflow

### Parameters

- `paramInt`: Overflow targets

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

- `paramInt`: Num Drawn

- `paramCardUpgradeData`: Card Upgrade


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

- `paramInt`: Energy Increase

- `paramCardType`: Card Type^ - Apply to this type of card in hand.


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

_This class has no documented parameters._



## CardTraitLimitedRange

_This class has no documented parameters._



## CardTraitMagneticState

_This class has no documented parameters._



## CardTraitModifyArmorOnHit

### Parameters

- `paramInt`: Max armor loss OnHit

- `paramDescription`: Description


## CardTraitModifyCardTriggerSlayFireCount

### Parameters

- `paramInt`: Bonus Fire Count

- `paramBool`: Suppress Firing Trigger^ - If TRUE, 'Bonus Fire Count' param is ignored

- `paramTeamType`: Team

- `paramTrackedValue`: Tracked Value

- `paramEntryDuration`: Entry Duration

- `paramCardType`: Card Type

- `paramSubtype`: Subtype

- `paramStatusEffects`: Status Effects


## CardTraitModifyDragonsHoardCap

### Parameters

- `paramInt`: Adjust Dragons Hoard Cap

- `paramTrackedValue`: Tracked Value

- `paramEntryDuration`: Entry Duration

- `paramCardType`: Card Type

- `paramSubtype`: Subtype

- `paramStatusEffects`: Status Effects

- `paramTeamType`: Team


## CardTraitMultiplyDamagePerStatusEffect

### Parameters

- `paramStatusEffects`: Status Effects

- `paramFloat`: Damage Multiplier

- `paramBool`: Also Multiply by Stack Count?


## CardTraitPermafrost

_This class has no documented parameters._



## CardTraitPersistent

_This class has no documented parameters._



## CardTraitRefine

### Parameters

- `paramInt`: Refine Bonus^ - Additional forge/ember gained when this card is Smelted.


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

- `paramInt`: Dragons Hoard Threshold

- `paramCardUpgradeData`: Upgrade at Threshold

- `paramTrackedValue`: Tracked Value

- `paramEntryDuration`: Entry Duration

- `paramCardType`: Card Type

- `paramSubtype`: Subtype

- `paramStatusEffects`: Status Effects

- `paramTeamType`: Team


## CardTraitScalingAddCards

### Parameters

- `paramInt`: Num Cards Multiplier

- `paramBool`: Disable Further Deck Pile Draws This Turn^ - No more card draws from subsequent effects allowed this turn

- `paramTrackedValue`: Tracked Value

- `paramEntryDuration`: Entry Duration

- `paramCardType`: Card Type

- `paramSubtype`: Subtype

- `paramStatusEffects`: Status Effects

- `paramTeamType`: Team


## CardTraitScalingAddDamage

### Parameters

- `paramInt`: Damage Per Stat

- `paramFloat`: Damage Multiplier

- `paramBool`: Trait Damage adds to other Effect Damage^ - TRUE - All Accumulated Damage is Applied<br><br>FALSE - Only Damage from this Trait is Applied

- `paramTrackedValue`: Tracked Value

- `paramEntryDuration`: Entry Duration

- `paramCardType`: Card Type

- `paramSubtype`: Subtype

- `paramStatusEffects`: Status Effects

- `paramTeamType`: Team


## CardTraitScalingAddDamagePerCard

### Parameters

- `paramInt`: Damage Per Stat

- `paramCardData`: Scaling Card Data

- `paramFloat`: Damage Multiplier

- `paramTrackedValue`: Tracked Value

- `paramEntryDuration`: Entry Duration

- `paramCardType`: Card Type

- `paramSubtype`: Subtype

- `paramStatusEffects`: Status Effects

- `paramTeamType`: Team


## CardTraitScalingAddEffectApplications

### Parameters

- `paramInt`: Applications Per Stat

- `paramTrackedValue`: Tracked Value

- `paramEntryDuration`: Entry Duration

- `paramCardType`: Card Type

- `paramSubtype`: Subtype

- `paramStatusEffects`: Status Effects

- `paramTeamType`: Team


## CardTraitScalingAddEnergy

### Parameters

- `paramInt`: Energy Per Stat

- `paramBool`: Next Turn

- `paramTrackedValue`: Tracked Value

- `paramEntryDuration`: Entry Duration

- `paramCardType`: Card Type

- `paramSubtype`: Subtype

- `paramStatusEffects`: Status Effects

- `paramTeamType`: Team


## CardTraitScalingAddForged

### Parameters

- `paramInt`: Forged Count Per Stat

- `paramTrackedValue`: Tracked Value

- `paramEntryDuration`: Entry Duration

- `paramCardType`: Card Type

- `paramSubtype`: Subtype

- `paramStatusEffects`: Status Effects

- `paramTeamType`: Team


## CardTraitScalingAddMagicPower

### Parameters

- `paramInt`: Magic Power Per Stat

- `paramFloat`: Magic Power Multiplier

- `paramDescription`: Additional Card Text Suffix

- `paramBool`: Trait Magic Power adds to other Effect Damage/Healing^ - TRUE - All Accumulated Damage/Healing is Applied<br><br>FALSE - Only Magic Power from this Trait is Applied

- `paramTrackedValue`: Tracked Value

- `paramEntryDuration`: Entry Duration

- `paramCardType`: Card Type

- `paramSubtype`: Subtype

- `paramStatusEffects`: Status Effects

- `paramTeamType`: Team


## CardTraitScalingAddStatusEffect

### Parameters

- `paramInt`: Stacks Per Stat

- `paramInt2`: Status Effect Filter^ - Which Status Effects can be affected

  **Valid values:**

  | Value | Meaning |
  |---:|---|
  | 0 | AnyInStatusEffectParamList |
  | 1 | AnyFlaggedIsPropagatable |
  | 2 | HordeOnly |

- `paramStatusEffects`: Status Effects

- `paramBool`: Only Apply if Source Stacks 0^ - Only applies the scaling if the incoming status effect stacks are 0.

- `paramTrackedValue`: Tracked Value

- `paramEntryDuration`: Entry Duration

- `paramCardType`: Card Type

- `paramSubtype`: Subtype

- `paramTeamType`: Team


## CardTraitScalingAdjustCapacity

### Parameters

- `paramInt`: Amount per Stat

- `paramTrackedValue`: Tracked Value

- `paramEntryDuration`: Entry Duration

- `paramCardType`: Card Type

- `paramSubtype`: Subtype

- `paramStatusEffects`: Status Effects

- `paramTeamType`: Team


## CardTraitScalingAdvanceMoonPhase

### Parameters

- `paramFloat`: Moon Phase Advance Per Stack

- `paramTrackedValue`: Tracked Value

- `paramEntryDuration`: Entry Duration

- `paramCardType`: Card Type

- `paramSubtype`: Subtype

- `paramStatusEffects`: Status Effects

- `paramTeamType`: Team


## CardTraitScalingBuffDamage

### Parameters

- `paramInt`: Stacks Per Stat

- `paramTrackedValue`: Tracked Value

- `paramEntryDuration`: Entry Duration

- `paramCardType`: Card Type

- `paramSubtype`: Subtype

- `paramStatusEffects`: Status Effects

- `paramTeamType`: Team


## CardTraitScalingByConsumedTempCardUpgradeToCard

### Parameters

- `paramInt`: Amount Per Stat


## CardTraitScalingCardDrawCountPerPile

### Parameters

- `paramInt`: Modifier Amount

- `paramInt2`: Target Card Pile^ - Pile to Count cards from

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

- `paramInt3`: Pile Count Threshold^ - There must be at least this many cards in the target pile in order to add the modifier

- `paramBool`: Apply Modifier Per Threshold^ - Scale bonus each succesive time it hits the Pile Count Threshold


## CardTraitScalingDrawAdditionalNextTurn

### Parameters

- `paramInt`: Num Cards Multiplier

- `paramTrackedValue`: Tracked Value

- `paramEntryDuration`: Entry Duration

- `paramCardType`: Card Type

- `paramSubtype`: Subtype

- `paramStatusEffects`: Status Effects

- `paramTeamType`: Team


## CardTraitScalingFeederRules

### Parameters

- `paramInt`: Energy Per Stat

- `paramTrackedValue`: Tracked Value

- `paramEntryDuration`: Entry Duration

- `paramCardType`: Card Type

- `paramSubtype`: Subtype

- `paramStatusEffects`: Status Effects

- `paramTeamType`: Team


## CardTraitScalingHeal

### Parameters

- `paramInt`: Healing Per Stat

- `paramFloat`: Multiplier

- `paramTrackedValue`: Tracked Value

- `paramEntryDuration`: Entry Duration

- `paramCardType`: Card Type

- `paramSubtype`: Subtype

- `paramStatusEffects`: Status Effects

- `paramTeamType`: Team


## CardTraitScalingHealTrain

### Parameters

- `paramInt`: Healing Per Stat

- `paramFloat`: Multiplier

- `paramTrackedValue`: Tracked Value

- `paramEntryDuration`: Entry Duration

- `paramCardType`: Card Type

- `paramSubtype`: Subtype

- `paramStatusEffects`: Status Effects

- `paramTeamType`: Team


## CardTraitScalingMagicPowerOnMoonPhase

### Parameters

- `paramInt`: Active Moon Phases^ - Phases when Magic Power is boosted.

  **Valid values:**

  | Value | Meaning |
  |---:|---|
  | 1 | New |
  | 2 | Full |
  | 4 | None |

- `paramFloat`: Scaling Multiplier^ - Result will be rounded to the nearest Int

- `paramTrackedValue`: Tracked Value

- `paramEntryDuration`: Entry Duration

- `paramCardType`: Card Type

- `paramSubtype`: Subtype

- `paramStatusEffects`: Status Effects

- `paramTeamType`: Team


## CardTraitScalingReduceCost

### Parameters

- `paramInt`: Energy Reduction Per Stat

- `paramTrackedValue`: Tracked Value

- `paramEntryDuration`: Entry Duration

- `paramCardType`: Card Type

- `paramSubtype`: Subtype

- `paramStatusEffects`: Status Effects

- `paramTeamType`: Team


## CardTraitScalingRemoveStatusEffect

### Parameters

- `paramInt`: Stacks Per Stat

- `paramTrackedValue`: Tracked Value

- `paramEntryDuration`: Entry Duration

- `paramCardType`: Card Type

- `paramSubtype`: Subtype

- `paramStatusEffects`: Status Effects

- `paramTeamType`: Team


## CardTraitScalingReturnConsumedCards

### Parameters

- `paramInt`: Cards Per Stat

- `paramTrackedValue`: Tracked Value

- `paramEntryDuration`: Entry Duration

- `paramCardType`: Card Type

- `paramSubtype`: Subtype

- `paramStatusEffects`: Status Effects

- `paramTeamType`: Team


## CardTraitScalingRewardGold

### Parameters

- `paramInt`: Coins Per Stat

- `paramTrackedValue`: Tracked Value

- `paramEntryDuration`: Entry Duration

- `paramCardType`: Card Type

- `paramSubtype`: Subtype

- `paramStatusEffects`: Status Effects

- `paramTeamType`: Team


## CardTraitScalingStatusEffectPerPile

### Parameters

- `paramInt`: Modifier Amount

- `paramInt2`: Target Card Pile^ - Pile to Count cards from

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

- `paramInt3`: Pile Count Threshold^ - There must be at least this many cards in the target pile in order to add the modifier

- `paramBool`: Apply Modifier Per Threshold^ - Scale bonus each succesive time it hits the Pile Count Threshold

- `paramStatusEffects`: Status Effects^ - Status Effects that will be modified by this CardTrait


## CardTraitScalingTempCardUpgradeToCard

### Parameters

- `paramInt`: Amount Per Stat

- `paramTrackedValue`: Tracked Value

- `paramEntryDuration`: Entry Duration

- `paramCardType`: Card Type

- `paramSubtype`: Subtype


## CardTraitScalingUpgradeUnitAttack

### Parameters

- `paramInt`: Stacks Per Stat

- `paramInt3`: Upgrade Scaling Restriction^ - Restrictions on when to apply scaling

  **Valid values:**

  | Value | Meaning |
  |---:|---|
  | 0 | None |
  | 1 | ApplyScalingOnSpawnOnly |

- `paramTrackedValue`: Tracked Value

- `paramEntryDuration`: Entry Duration

- `paramCardType`: Card Type

- `paramSubtype`: Subtype

- `paramStatusEffects`: Status Effects

- `paramTeamType`: Team


## CardTraitScalingUpgradeUnitHealth

### Parameters

- `paramInt`: Stacks Per Stat

- `paramInt3`: Upgrade Scaling Restriction^ - Restrictions on when to apply scaling

  **Valid values:**

  | Value | Meaning |
  |---:|---|
  | 0 | None |
  | 1 | ApplyScalingOnSpawnOnly |

- `paramTrackedValue`: Tracked Value

- `paramEntryDuration`: Entry Duration

- `paramCardType`: Card Type

- `paramSubtype`: Subtype


## CardTraitScalingUpgradeUnitSize

### Parameters

- `paramInt`: Stacks Per Stat

- `paramInt3`: Upgrade Scaling Restriction^ - Restrictions on when to apply scaling

  **Valid values:**

  | Value | Meaning |
  |---:|---|
  | 0 | None |
  | 1 | ApplyScalingOnSpawnOnly |

- `paramTrackedValue`: Tracked Value

- `paramEntryDuration`: Entry Duration

- `paramCardType`: Card Type

- `paramSubtype`: Subtype


## CardTraitScalingUpgradeUnitStatusEffect

### Parameters

- `paramInt`: Stacks Per Stat

- `paramInt3`: Upgrade Scaling Restriction^ - Restrictions on when to apply scaling

  **Valid values:**

  | Value | Meaning |
  |---:|---|
  | 0 | None |
  | 1 | ApplyScalingOnSpawnOnly |

- `paramTrackedValue`: Tracked Value

- `paramEntryDuration`: Entry Duration

- `paramCardType`: Card Type

- `paramSubtype`: Subtype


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
