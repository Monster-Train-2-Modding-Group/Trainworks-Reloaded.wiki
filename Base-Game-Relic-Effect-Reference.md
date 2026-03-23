# RelicEffect

## Table of Contents

- [GrosMichelRelicEffectChanceToDestroySelf](#grosmichelreliceffectchancetodestroyself)
- [RelicEffectAddAllChampionsToDeck](#reliceffectaddallchampionstodeck)
- [RelicEffectAddAlliedChampionToDeck](#reliceffectaddalliedchampiontodeck)
- [RelicEffectAddAlliedChampionToDeckAndRandomUpgradeItAtLightforge](#reliceffectaddalliedchampiontodeckandrandomupgradeitatlightforge)
- [RelicEffectAddAttackCardScaling](#reliceffectaddattackcardscaling)
- [RelicEffectAddBattleCardToHand](#reliceffectaddbattlecardtohand)
- [RelicEffectAddBattleCardToHandOnUnitTrigger](#reliceffectaddbattlecardtohandonunittrigger)
- [RelicEffectAddBonusCardToCardDrafts](#reliceffectaddbonuscardtocarddrafts)
- [RelicEffectAddCardSetStartOfRun](#reliceffectaddcardsetstartofrun)
- [RelicEffectAddCardUpgradeToExpensiveCards](#reliceffectaddcardupgradetoexpensivecards)
- [RelicEffectAddCardsNull](#reliceffectaddcardsnull)
- [RelicEffectAddCardsStartOfBattle](#reliceffectaddcardsstartofbattle)
- [RelicEffectAddCardsStartOfRun](#reliceffectaddcardsstartofrun)
- [RelicEffectAddChampionCardToHand](#reliceffectaddchampioncardtohand)
- [RelicEffectAddEffectOnMooncycle](#reliceffectaddeffectonmooncycle)
- [RelicEffectAddEffectOnStatusAdded](#reliceffectaddeffectonstatusadded)
- [RelicEffectAddEffectOnUnitDeath](#reliceffectaddeffectonunitdeath)
- [RelicEffectAddEffectOnUnitSpawn](#reliceffectaddeffectonunitspawn)
- [RelicEffectAddEffectPerPileStartOfTurn](#reliceffectaddeffectperpilestartofturn)
- [RelicEffectAddEffectStartOfTurn](#reliceffectaddeffectstartofturn)
- [RelicEffectAddEquipmentLimit](#reliceffectaddequipmentlimit)
- [RelicEffectAddGoldOnExhaust](#reliceffectaddgoldonexhaust)
- [RelicEffectAddGoldOnPurge](#reliceffectaddgoldonpurge)
- [RelicEffectAddGoldOnPyreDamage](#reliceffectaddgoldonpyredamage)
- [RelicEffectAddPermanentCorruptionStartOfCombat](#reliceffectaddpermanentcorruptionstartofcombat)
- [RelicEffectAddPostBattleReward](#reliceffectaddpostbattlereward)
- [RelicEffectAddPostBattleRewardOnBossDeath](#reliceffectaddpostbattlerewardonbossdeath)
- [RelicEffectAddPrecachedBattleCardToHand](#reliceffectaddprecachedbattlecardtohand)
- [RelicEffectAddPyreAttackAndHealthPerCardInDeck](#reliceffectaddpyreattackandhealthpercardindeck)
- [RelicEffectAddRelic](#reliceffectaddrelic)
- [RelicEffectAddRelicStartOfRun](#reliceffectaddrelicstartofrun)
- [RelicEffectAddRemoveTempUpgradeOnUnitTrigger](#reliceffectaddremovetempupgradeonunittrigger)
- [RelicEffectAddSpellUpgradeSlot](#reliceffectaddspellupgradeslot)
- [RelicEffectAddStartingUpgradeToCardDrafts](#reliceffectaddstartingupgradetocarddrafts)
- [RelicEffectAddStartingUpgradeToUnitCards](#reliceffectaddstartingupgradetounitcards)
- [RelicEffectAddStatusEffectMultiplier](#reliceffectaddstatuseffectmultiplier)
- [RelicEffectAddStatusEffectOnCorruptionAdded](#reliceffectaddstatuseffectoncorruptionadded)
- [RelicEffectAddStatusEffectOnDamage](#reliceffectaddstatuseffectondamage)
- [RelicEffectAddStatusEffectOnEnterPyreRoom](#reliceffectaddstatuseffectonenterpyreroom)
- [RelicEffectAddStatusEffectOnEnterRoomIndex](#reliceffectaddstatuseffectonenterroomindex)
- [RelicEffectAddStatusEffectOnFirstSpawn](#reliceffectaddstatuseffectonfirstspawn)
- [RelicEffectAddStatusEffectOnMoonPhase](#reliceffectaddstatuseffectonmoonphase)
- [RelicEffectAddStatusEffectOnOtherStatusRemoved](#reliceffectaddstatuseffectonotherstatusremoved)
- [RelicEffectAddStatusEffectOnSpawn](#reliceffectaddstatuseffectonspawn)
- [RelicEffectAddStatusEffectOnSpawnCov10Hack](#reliceffectaddstatuseffectonspawncov10hack)
- [RelicEffectAddStatusEffectOnStatusApplied](#reliceffectaddstatuseffectonstatusapplied)
- [RelicEffectAddStatusEffectOnTurnStart](#reliceffectaddstatuseffectonturnstart)
- [RelicEffectAddStatusEffectOnUnitMoved](#reliceffectaddstatuseffectonunitmoved)
- [RelicEffectAddStatusEffectToTeamOnSpawn](#reliceffectaddstatuseffecttoteamonspawn)
- [RelicEffectAddStatusOnUnitMovedUpDown](#reliceffectaddstatusonunitmovedupdown)
- [RelicEffectAddTempSoloUnitUpgradeStartOfTurn](#reliceffectaddtempsolounitupgradestartofturn)
- [RelicEffectAddTempUpgrade](#reliceffectaddtempupgrade)
- [RelicEffectAddTempUpgradeOnGoldThreshold](#reliceffectaddtempupgradeongoldthreshold)
- [RelicEffectAddTempUpgradePerRelic](#reliceffectaddtempupgradeperrelic)
- [RelicEffectAddTempUpgradeToCardsInHandIfCheaper](#reliceffectaddtempupgradetocardsinhandifcheaper)
- [RelicEffectAddTempUpgradeToRandomCardInHand](#reliceffectaddtempupgradetorandomcardinhand)
- [RelicEffectAddTrainRoomAttachmentOnMoonPhase](#reliceffectaddtrainroomattachmentonmoonphase)
- [RelicEffectAddTrainRoomAttachmentOnStartOfCombat](#reliceffectaddtrainroomattachmentonstartofcombat)
- [RelicEffectAddTrait](#reliceffectaddtrait)
- [RelicEffectAddTraitToHand](#reliceffectaddtraittohand)
- [RelicEffectAddTrigger](#reliceffectaddtrigger)
- [RelicEffectAddTriggerOnEnemySpawn](#reliceffectaddtriggeronenemyspawn)
- [RelicEffectAddUnitUpgradeOnMoonPhase](#reliceffectaddunitupgradeonmoonphase)
- [RelicEffectAddUnitUpgradePerPile](#reliceffectaddunitupgradeperpile)
- [RelicEffectAddUnitUpgradeSlot](#reliceffectaddunitupgradeslot)
- [RelicEffectAddUnitUpgradeTillEndCombatOnMooncycle](#reliceffectaddunitupgradetillendcombatonmooncycle)
- [RelicEffectAdditionalDrawDuringRelentless](#reliceffectadditionaldrawduringrelentless)
- [RelicEffectAdditionalDrawForEnemyOccupiedFloors](#reliceffectadditionaldrawforenemyoccupiedfloors)
- [RelicEffectAdditionalDrawOnTowerFullHealth](#reliceffectadditionaldrawontowerfullhealth)
- [RelicEffectAdditionalDrawPerCardType](#reliceffectadditionaldrawpercardtype)
- [RelicEffectAdditionalForgePoints](#reliceffectadditionalforgepoints)
- [RelicEffectAdditionalSmeltEmber](#reliceffectadditionalsmeltember)
- [RelicEffectAdjustAttackByStatusEffect](#reliceffectadjustattackbystatuseffect)
- [RelicEffectAdjustMixAmount](#reliceffectadjustmixamount)
- [RelicEffectAllDamageIsPiercing](#reliceffectalldamageispiercing)
- [RelicEffectApplyCardUpgradeOnCardTraitAdded](#reliceffectapplycardupgradeoncardtraitadded)
- [RelicEffectApplyCardUpgradeToHandEndOfTurn](#reliceffectapplycardupgradetohandendofturn)
- [RelicEffectApplyCardUpgradeToHandEndOfTurnOnMoon](#reliceffectapplycardupgradetohandendofturnonmoon)
- [RelicEffectApplyExtraPyreDamage](#reliceffectapplyextrapyredamage)
- [RelicEffectAutoselectTrainPath](#reliceffectautoselecttrainpath)
- [RelicEffectBalatroBananaShake](#reliceffectbalatrobananashake)
- [RelicEffectBlockRoomSummon](#reliceffectblockroomsummon)
- [RelicEffectBuffPyreForBossKill](#reliceffectbuffpyreforbosskill)
- [RelicEffectBumpOnTurnEnd](#reliceffectbumponturnend)
- [RelicEffectCardDrawOnCardDraw](#reliceffectcarddrawoncarddraw)
- [RelicEffectCardDrawOnCardPlay](#reliceffectcarddrawoncardplay)
- [RelicEffectCardDrawOnHeal](#reliceffectcarddrawonheal)
- [RelicEffectCardDrawPerPileStartOfTurn](#reliceffectcarddrawperpilestartofturn)
- [RelicEffectCardDuplicator](#reliceffectcardduplicator)
- [RelicEffectCardUpgrade](#reliceffectcardupgrade)
- [RelicEffectCardUpgradeRandomCardsInDeck](#reliceffectcardupgraderandomcardsindeck)
- [RelicEffectCardsFromHandToDeck](#reliceffectcardsfromhandtodeck)
- [RelicEffectChanceAddEffectAfterSpawn](#reliceffectchanceaddeffectafterspawn)
- [RelicEffectChanceAddEffectOnDamageCardPlayed](#reliceffectchanceaddeffectondamagecardplayed)
- [RelicEffectChanceAddEffectOnSpawn](#reliceffectchanceaddeffectonspawn)
- [RelicEffectChanceBackToFrontOnTrigger](#reliceffectchancebacktofrontontrigger)
- [RelicEffectChanceToDestroySelf](#reliceffectchancetodestroyself)
- [RelicEffectChangeFloorCapacity](#reliceffectchangefloorcapacity)
- [RelicEffectChangeGoldReward](#reliceffectchangegoldreward)
- [RelicEffectChangeHeroSpawnRoom](#reliceffectchangeherospawnroom)
- [RelicEffectChangeNumCardsToApplyRandomDraftEnhancerTo](#reliceffectchangenumcardstoapplyrandomdraftenhancerto)
- [RelicEffectChangeSingleFloorCapacity](#reliceffectchangesinglefloorcapacity)
- [RelicEffectChangeStartingHandSize](#reliceffectchangestartinghandsize)
- [RelicEffectChangeTraitCorruption](#reliceffectchangetraitcorruption)
- [RelicEffectChangeTreasureUnitCount](#reliceffectchangetreasureunitcount)
- [RelicEffectChooseDiscardsDrawReplacementsOnPostOpeningDraw](#reliceffectchoosediscardsdrawreplacementsonpostopeningdraw)
- [RelicEffectConserveEnergyEndOfTurn](#reliceffectconserveenergyendofturn)
- [RelicEffectConserveEnergyEndOfTurnFlatAmount](#reliceffectconserveenergyendofturnflatamount)
- [RelicEffectConserveEnergyStartOfTurn](#reliceffectconserveenergystartofturn)
- [RelicEffectConserveForgePoints](#reliceffectconserveforgepoints)
- [RelicEffectCopyCardOnCardPlay](#reliceffectcopycardoncardplay)
- [RelicEffectCopyRandomCardFromDeckEndOfBattle](#reliceffectcopyrandomcardfromdeckendofbattle)
- [RelicEffectCorruptionOnCorruptRestrictedPlayed](#reliceffectcorruptiononcorruptrestrictedplayed)
- [RelicEffectCurrencyForPyreDamage](#reliceffectcurrencyforpyredamage)
- [RelicEffectDamageEnemyOnAscend](#reliceffectdamageenemyonascend)
- [RelicEffectDamageEnemyOnDescend](#reliceffectdamageenemyondescend)
- [RelicEffectDamageEnemyOnFriendlyTrigger](#reliceffectdamageenemyonfriendlytrigger)
- [RelicEffectDamageEnemyOnHeal](#reliceffectdamageenemyonheal)
- [RelicEffectDamageForNumCardsStartOfBattle](#reliceffectdamagefornumcardsstartofbattle)
- [RelicEffectDamageOnCardPlayed](#reliceffectdamageoncardplayed)
- [RelicEffectDamageOnCorruptionAdded](#reliceffectdamageoncorruptionadded)
- [RelicEffectDamageOnExhaust](#reliceffectdamageonexhaust)
- [RelicEffectDamageOnMonsterSummoned](#reliceffectdamageonmonstersummoned)
- [RelicEffectDamageOnUnitAbility](#reliceffectdamageonunitability)
- [RelicEffectDamageOrHealUnitsEndOfTurn](#reliceffectdamageorhealunitsendofturn)
- [RelicEffectDamagePyreOnMerchantPurchase](#reliceffectdamagepyreonmerchantpurchase)
- [RelicEffectDamagePyreStartOfRun](#reliceffectdamagepyrestartofrun)
- [RelicEffectDisableCharacterDespawns](#reliceffectdisablecharacterdespawns)
- [RelicEffectDisableRoomPreview](#reliceffectdisableroompreview)
- [RelicEffectDisableShards](#reliceffectdisableshards)
- [RelicEffectDisableTowerHealing](#reliceffectdisabletowerhealing)
- [RelicEffectDisableUndo](#reliceffectdisableundo)
- [RelicEffectDisableUnitAbilities](#reliceffectdisableunitabilities)
- [RelicEffectDrawCardAfterEachClanPlayed](#reliceffectdrawcardaftereachclanplayed)
- [RelicEffectDrawCardAndGainEmberOnDrawType](#reliceffectdrawcardandgainemberondrawtype)
- [RelicEffectDrawOnCardPurged](#reliceffectdrawoncardpurged)
- [RelicEffectDrawOnCorruptionAdded](#reliceffectdrawoncorruptionadded)
- [RelicEffectDrawOnPreOpeningDraw](#reliceffectdrawonpreopeningdraw)
- [RelicEffectDrawOnPreOpeningDrawCascade](#reliceffectdrawonpreopeningdrawcascade)
- [RelicEffectDrawOnTrigger](#reliceffectdrawontrigger)
- [RelicEffectDrawToMaxStartOfCombat](#reliceffectdrawtomaxstartofcombat)
- [RelicEffectEatMorselOnMorselPlayed](#reliceffecteatmorselonmorselplayed)
- [RelicEffectEmberOnUnitTrigger](#reliceffectemberonunittrigger)
- [RelicEffectEnableSpecialCharacters](#reliceffectenablespecialcharacters)
- [RelicEffectEndlessScalingOnSpawn](#reliceffectendlessscalingonspawn)
- [RelicEffectEnergyAndCardDrawOnCardPlaySequence](#reliceffectenergyandcarddrawoncardplaysequence)
- [RelicEffectEnergyAndCardDrawOnUnitSpawned](#reliceffectenergyandcarddrawonunitspawned)
- [RelicEffectEnergyOnCardEarlyDiscard](#reliceffectenergyoncardearlydiscard)
- [RelicEffectEnergyOnCardPlay](#reliceffectenergyoncardplay)
- [RelicEffectEnergyOnCardPurged](#reliceffectenergyoncardpurged)
- [RelicEffectEnergyOnCorruptRestrictedPlayed](#reliceffectenergyoncorruptrestrictedplayed)
- [RelicEffectEnergyOnUnitSpawned](#reliceffectenergyonunitspawned)
- [RelicEffectEnhanceOnCardDiscarded](#reliceffectenhanceoncarddiscarded)
- [RelicEffectEnhanceOnMonsterExhausted](#reliceffectenhanceonmonsterexhausted)
- [RelicEffectExtraChampionUpgrades](#reliceffectextrachampionupgrades)
- [RelicEffectExtraSpawnsFirstUnitPerTurn](#reliceffectextraspawnsfirstunitperturn)
- [RelicEffectFirstRoomCardIsPlayedOnAllFloors](#reliceffectfirstroomcardisplayedonallfloors)
- [RelicEffectForceBonusEnemyCovenant](#reliceffectforcebonusenemycovenant)
- [RelicEffectForgeEndOfTurn](#reliceffectforgeendofturn)
- [RelicEffectForgeEndOfTurnPerEmber](#reliceffectforgeendofturnperember)
- [RelicEffectFreezeRandomCards](#reliceffectfreezerandomcards)
- [RelicEffectGainEmberAfterEachClanPlayed](#reliceffectgainemberaftereachclanplayed)
- [RelicEffectGetCardCopiesOnDeck](#reliceffectgetcardcopiesondeck)
- [RelicEffectGoldForPyreHealthOnDeparture](#reliceffectgoldforpyrehealthondeparture)
- [RelicEffectGoldOnTrigger](#reliceffectgoldontrigger)
- [RelicEffectGoldOnTriggerScaledByStatusCount](#reliceffectgoldontriggerscaledbystatuscount)
- [RelicEffectGrantRewardStartOfRun](#reliceffectgrantrewardstartofrun)
- [RelicEffectHealEnemyOnAscend](#reliceffecthealenemyonascend)
- [RelicEffectHealEnemyOnDescend](#reliceffecthealenemyondescend)
- [RelicEffectHealOnMoonPhase](#reliceffecthealonmoonphase)
- [RelicEffectHealStartOfTurn](#reliceffecthealstartofturn)
- [RelicEffectHealTrainOnPyreKill](#reliceffecthealtrainonpyrekill)
- [RelicEffectHealthChangeOnExhaust](#reliceffecthealthchangeonexhaust)
- [RelicEffectIncantTriggeredByUnitAbilities](#reliceffectincanttriggeredbyunitabilities)
- [RelicEffectIncreasePyreAttack](#reliceffectincreasepyreattack)
- [RelicEffectIncreasePyreAttackFlat](#reliceffectincreasepyreattackflat)
- [RelicEffectIncreasePyreHealth](#reliceffectincreasepyrehealth)
- [RelicEffectIncreasePyreHealthFlat](#reliceffectincreasepyrehealthflat)
- [RelicEffectModifyBackInRoomCharacterMaxAttackEachTurn](#reliceffectmodifybackinroomcharactermaxattackeachturn)
- [RelicEffectModifyCardAttack](#reliceffectmodifycardattack)
- [RelicEffectModifyCardCostIfNoUpgrades](#reliceffectmodifycardcostifnoupgrades)
- [RelicEffectModifyCardDraftRarity](#reliceffectmodifycarddraftrarity)
- [RelicEffectModifyCardHealingPower](#reliceffectmodifycardhealingpower)
- [RelicEffectModifyCardHealth](#reliceffectmodifycardhealth)
- [RelicEffectModifyCardHealthPerRarityType](#reliceffectmodifycardhealthperraritytype)
- [RelicEffectModifyCardMagicPowerOnCardPlayed](#reliceffectmodifycardmagicpoweroncardplayed)
- [RelicEffectModifyCardMagicalPower](#reliceffectmodifycardmagicalpower)
- [RelicEffectModifyCardMagicalPowerScaling](#reliceffectmodifycardmagicalpowerscaling)
- [RelicEffectModifyCardPlayedCostStat](#reliceffectmodifycardplayedcoststat)
- [RelicEffectModifyCardTypeCost](#reliceffectmodifycardtypecost)
- [RelicEffectModifyCharacterAttackDamage](#reliceffectmodifycharacterattackdamage)
- [RelicEffectModifyCharacterAttackOrHealthPercentage](#reliceffectmodifycharacterattackorhealthpercentage)
- [RelicEffectModifyCharacterMaxHealth](#reliceffectmodifycharactermaxhealth)
- [RelicEffectModifyCharacterMaxHealthPerRarityType](#reliceffectmodifycharactermaxhealthperraritytype)
- [RelicEffectModifyCharacterMaxHealthPerRarityTypeTrigger](#reliceffectmodifycharactermaxhealthperraritytypetrigger)
- [RelicEffectModifyCharacterMaxHealthPercentage](#reliceffectmodifycharactermaxhealthpercentage)
- [RelicEffectModifyCorruptionOnCardPlayed](#reliceffectmodifycorruptiononcardplayed)
- [RelicEffectModifyCorruptionStartOfCombat](#reliceffectmodifycorruptionstartofcombat)
- [RelicEffectModifyDraftSkip](#reliceffectmodifydraftskip)
- [RelicEffectModifyDragonsHoardCap](#reliceffectmodifydragonshoardcap)
- [RelicEffectModifyDragonsHoardEndOfBattle](#reliceffectmodifydragonshoardendofbattle)
- [RelicEffectModifyDragonsHoardStartOfCombat](#reliceffectmodifydragonshoardstartofcombat)
- [RelicEffectModifyEnergy](#reliceffectmodifyenergy)
- [RelicEffectModifyEnergyDuringDeployment](#reliceffectmodifyenergyduringdeployment)
- [RelicEffectModifyEnergyOnMoonPhase](#reliceffectmodifyenergyonmoonphase)
- [RelicEffectModifyEnergyReducingEveryTurn](#reliceffectmodifyenergyreducingeveryturn)
- [RelicEffectModifyEnergyScaling](#reliceffectmodifyenergyscaling)
- [RelicEffectModifyEnergyStartOfCombat](#reliceffectmodifyenergystartofcombat)
- [RelicEffectModifyEnergyWhenFloorsOccupied](#reliceffectmodifyenergywhenfloorsoccupied)
- [RelicEffectModifyFirstCardCostPerPile](#reliceffectmodifyfirstcardcostperpile)
- [RelicEffectModifyFloorCapacityByTowerHealth](#reliceffectmodifyfloorcapacitybytowerhealth)
- [RelicEffectModifyForgeUpgrade](#reliceffectmodifyforgeupgrade)
- [RelicEffectModifyFrontInRoomCharacterMaxHealthEachTurn](#reliceffectmodifyfrontinroomcharactermaxhealtheachturn)
- [RelicEffectModifyGoldEndOfBattle](#reliceffectmodifygoldendofbattle)
- [RelicEffectModifyMagicPowerPerGold](#reliceffectmodifymagicpowerpergold)
- [RelicEffectModifyMaxCorruption](#reliceffectmodifymaxcorruption)
- [RelicEffectModifyMerchantAddGoods](#reliceffectmodifymerchantaddgoods)
- [RelicEffectModifyMerchantAllCosts](#reliceffectmodifymerchantallcosts)
- [RelicEffectModifyMerchantBlessingCosts](#reliceffectmodifymerchantblessingcosts)
- [RelicEffectModifyMerchantFrontlineCosts](#reliceffectmodifymerchantfrontlinecosts)
- [RelicEffectModifyMerchantHealingCosts](#reliceffectmodifymerchanthealingcosts)
- [RelicEffectModifyMerchantPurgeCosts](#reliceffectmodifymerchantpurgecosts)
- [RelicEffectModifyMerchantReplaceGoods](#reliceffectmodifymerchantreplacegoods)
- [RelicEffectModifyMerchantRerollCosts](#reliceffectmodifymerchantrerollcosts)
- [RelicEffectModifyMonsterCapacity](#reliceffectmodifymonstercapacity)
- [RelicEffectModifyMonsterCost](#reliceffectmodifymonstercost)
- [RelicEffectModifyPlayCountForExhaust](#reliceffectmodifyplaycountforexhaust)
- [RelicEffectModifyRandomRoomCapacity](#reliceffectmodifyrandomroomcapacity)
- [RelicEffectModifyRandomRoomCapacityAfterBattle](#reliceffectmodifyrandomroomcapacityafterbattle)
- [RelicEffectModifyRoomCapacityOnCardPlay](#reliceffectmodifyroomcapacityoncardplay)
- [RelicEffectModifyStatusMagnitude](#reliceffectmodifystatusmagnitude)
- [RelicEffectModifyTargetsRandom](#reliceffectmodifytargetsrandom)
- [RelicEffectModifyTowerMaxHealth](#reliceffectmodifytowermaxhealth)
- [RelicEffectModifyTrainRoomCardCostIfNoUnitsOnFloor](#reliceffectmodifytrainroomcardcostifnounitsonfloor)
- [RelicEffectModifyTrait](#reliceffectmodifytrait)
- [RelicEffectModifyTrial](#reliceffectmodifytrial)
- [RelicEffectModifyTrialGoldRewards](#reliceffectmodifytrialgoldrewards)
- [RelicEffectModifyTriggerCount](#reliceffectmodifytriggercount)
- [RelicEffectModifyUnitAbilityCooldown](#reliceffectmodifyunitabilitycooldown)
- [RelicEffectMonsterSpellSingleToTeamTargeting](#reliceffectmonsterspellsingletoteamtargeting)
- [RelicEffectMonstersAreAllSubtypes](#reliceffectmonstersareallsubtypes)
- [RelicEffectMoonPhaseAlwaysActive](#reliceffectmoonphasealwaysactive)
- [RelicEffectMultiplyAttackLate](#reliceffectmultiplyattacklate)
- [RelicEffectMultiplyMagicPower](#reliceffectmultiplymagicpower)
- [RelicEffectNoRespiteWaves](#reliceffectnorespitewaves)
- [RelicEffectNull](#reliceffectnull)
- [RelicEffectOnSpawnHeroSubstitution](#reliceffectonspawnherosubstitution)
- [RelicEffectOnlyTooltips](#reliceffectonlytooltips)
- [RelicEffectOverrideCardDraftClassType](#reliceffectoverridecarddraftclasstype)
- [RelicEffectOverrideCardDraftRarity](#reliceffectoverridecarddraftrarity)
- [RelicEffectOverridePyreHeart](#reliceffectoverridepyreheart)
- [RelicEffectPayCardCostWithPyreHealth](#reliceffectpaycardcostwithpyrehealth)
- [RelicEffectPaySkipCostWithPyreHealth](#reliceffectpayskipcostwithpyrehealth)
- [RelicEffectPersistMonsterHp](#reliceffectpersistmonsterhp)
- [RelicEffectPreventMonstersDamagingHeroes](#reliceffectpreventmonstersdamagingheroes)
- [RelicEffectPreventStatusEffectDecay](#reliceffectpreventstatuseffectdecay)
- [RelicEffectPurgeCards](#reliceffectpurgecards)
- [RelicEffectPurgeCardsUntilDeckLimitMet](#reliceffectpurgecardsuntildecklimitmet)
- [RelicEffectPurgeChampion](#reliceffectpurgechampion)
- [RelicEffectPurgeEquipmentExhaustedMonsterCard](#reliceffectpurgeequipmentexhaustedmonstercard)
- [RelicEffectPurgeExhaustedMonsterCard](#reliceffectpurgeexhaustedmonstercard)
- [RelicEffectPurgeStarterDeck](#reliceffectpurgestarterdeck)
- [RelicEffectPurgeStarterDeckMatchingFilter](#reliceffectpurgestarterdeckmatchingfilter)
- [RelicEffectPurgeToExhaustUpgrade](#reliceffectpurgetoexhaustupgrade)
- [RelicEffectPurify](#reliceffectpurify)
- [RelicEffectPyreHeartResurrection](#reliceffectpyreheartresurrection)
- [RelicEffectRandomCardCostOnDraw](#reliceffectrandomcardcostondraw)
- [RelicEffectRandomUpgrade](#reliceffectrandomupgrade)
- [RelicEffectRandomizeWaveOrder](#reliceffectrandomizewaveorder)
- [RelicEffectRebalanceUnstable](#reliceffectrebalanceunstable)
- [RelicEffectRebalanceValor](#reliceffectrebalancevalor)
- [RelicEffectRemoveSelf](#reliceffectremoveself)
- [RelicEffectRemoveSpellUpgradeSlot](#reliceffectremovespellupgradeslot)
- [RelicEffectRemoveStatusEffectOnSpawn](#reliceffectremovestatuseffectonspawn)
- [RelicEffectRemoveTempTraitFromHandAfterPlay](#reliceffectremovetemptraitfromhandafterplay)
- [RelicEffectRemoveTempTraitPostDiscard](#reliceffectremovetemptraitpostdiscard)
- [RelicEffectRemoveUnitUpgradeSlot](#reliceffectremoveunitupgradeslot)
- [RelicEffectReplaceChampion](#reliceffectreplacechampion)
- [RelicEffectRoomMonsterCapacityModifier](#reliceffectroommonstercapacitymodifier)
- [RelicEffectScaleStatusApplicationsOnSpawn](#reliceffectscalestatusapplicationsonspawn)
- [RelicEffectSetPyreHealthOnDeparture](#reliceffectsetpyrehealthondeparture)
- [RelicEffectShowtime](#reliceffectshowtime)
- [RelicEffectShuffleUnitsEndOfTurn](#reliceffectshuffleunitsendofturn)
- [RelicEffectSortDrawPileByDrawOrder](#reliceffectsortdrawpilebydraworder)
- [RelicEffectSpawnMonsterOnTurnStart](#reliceffectspawnmonsteronturnstart)
- [RelicEffectSpawnRandomUnitStartOfCombat](#reliceffectspawnrandomunitstartofcombat)
- [RelicEffectSpawnUnitFromDeck](#reliceffectspawnunitfromdeck)
- [RelicEffectSpawnUnitStartOfCombat](#reliceffectspawnunitstartofcombat)
- [RelicEffectSubstituteTreasureUnitOnSpawn](#reliceffectsubstitutetreasureunitonspawn)
- [RelicEffectSuppressExhaust](#reliceffectsuppressexhaust)
- [RelicEffectSuppressHandDiscard](#reliceffectsuppresshanddiscard)
- [RelicEffectTowerDamageDealtGoldScaling](#reliceffecttowerdamagedealtgoldscaling)
- [RelicEffectTowerDamageDealtModified](#reliceffecttowerdamagedealtmodified)
- [RelicEffectTrainHealOnCardPlay](#reliceffecttrainhealoncardplay)
- [RelicEffectTrainRoomAttachmentsAlwaysEmbedded](#reliceffecttrainroomattachmentsalwaysembedded)
- [RelicEffectUnlockTrialSins](#reliceffectunlocktrialsins)
- [RelicEffectUpgradeCardOnGain](#reliceffectupgradecardongain)
- [RelicEffectUpgradeCardOnPurchasingUpgrade](#reliceffectupgradecardonpurchasingupgrade)
- [RelicEffectUpgradeMatchingCards](#reliceffectupgradematchingcards)


## GrosMichelRelicEffectChanceToDestroySelf

### Parameters

- `paramInt`: Percent Chance To Destroy Relic (0-100)

- `paramInt2`: Number of Turns To Wait Before Applying Effect


## RelicEffectAddAllChampionsToDeck

_This class has no documented parameters._



## RelicEffectAddAlliedChampionToDeck

_This class has no documented parameters._



## RelicEffectAddAlliedChampionToDeckAndRandomUpgradeItAtLightforge

### Parameters

- `paramInt`: Upgrade Count


## RelicEffectAddAttackCardScaling

### Parameters

- `paramCardType`: Card Type

- `paramInt`: Stat Increase


## RelicEffectAddBattleCardToHand

### Parameters

- `paramCardPool`: Card To Add^ - Randomly choose one of the cards in this pool.

- `paramCardUpgradeData`: Card Upgrade


## RelicEffectAddBattleCardToHandOnUnitTrigger

### Parameters

- `paramCardPool`: Card Pool

- `paramSourceTeam`: Source Team

- `paramInt`: Count

- `paramTrigger`: Trigger

- `paramCharacterSubtype`: Required Subtype

- `paramCardUpgradeData`: Temp Upgrade


## RelicEffectAddBonusCardToCardDrafts

### Parameters

- `paramCardPool`: Card Pool

- `paramBool`: Apply to Single Random Card


## RelicEffectAddCardSetStartOfRun

### Parameters

- `paramBool`: Do not show at start?

- `paramCardSetBuilder`: Card Set Builder


## RelicEffectAddCardUpgradeToExpensiveCards

### Parameters

- `paramCardUpgradeData`: Upgrade

- `paramCardType`: Exclusive Card Type^ - Optional Filter for Specific Card Type

- `paramInt`: Cost Requirement

- `paramBool`: Include Consume Energy Types


## RelicEffectAddCardsNull

### Parameters

- `paramCardPool`: Card Pool


## RelicEffectAddCardsStartOfBattle

### Parameters

- `paramBool`: Get All Cards In Pool?

- `paramBool2`: Cards are Permanent?

- `paramCardPool`: Card Pool

- `paramCardUpgradeData`: Optional Card Upgrade

- `paramBool3`: Add to Hand?


## RelicEffectAddCardsStartOfRun

### Parameters

- `paramBool`: Get All Cards In Pool?

- `paramCardPool`: Card Pool

- `paramCardUpgradeData`: Optional Card Upgrade

- `paramBool2`: Include upgrade in relic tooltip?^ - Used to show the full title and description of the optional card upgrade in the tooltip for the relic.


## RelicEffectAddChampionCardToHand

### Parameters

- `paramRandomChampionPool`: Champion Card Pool


## RelicEffectAddEffectOnMooncycle

### Parameters

- `paramInt`: Rooms Affected^ - Which Rooms will be affected when this artifact triggers

  **Valid values:**

  | Value | Meaning |
  |---:|---|
  | 0 | ApplyToCurrentRoom |
  | 1 | ApplyToAllRooms |
  | 2 | ApplyToRandomRoom |

- `paramCardEffects`: Card Effects


## RelicEffectAddEffectOnStatusAdded

### Parameters

- `paramInt`: Unique Status Effects Needed^ - If > 0, unit must have this many status effects to fire the Effects

- `paramBool`: Only Trigger at Needed Count^ - TRUE - Only triggers when the needed count is reached exactly<br><br>FALSE - trigger at needed count and above

- `paramSourceTeam`: Source Team

- `paramCharacterSubtype`: Subtype

- `paramCardEffects`: Card Effects


## RelicEffectAddEffectOnUnitDeath

### Parameters

- `paramInt`: From Damage Type

  **Valid values:**

  | Value | Meaning |
  |---:|---|
  | 0 | Default |
  | 1 | Spikes |
  | 2 | Poison |
  | 3 | TowerHeart |
  | 4 | DirectAttack |
  | 5 | Splash |
  | 6 | Trample |
  | 7 | CorruptPoison |
  | 8 | Decay |
  | 9 | Corruption |
  | 10 | SpellOverflow |

- `paramSourceTeam`: Source Team

- `paramCharacterSubtype`: Subtype

- `paramCardEffects`: Card Effects


## RelicEffectAddEffectOnUnitSpawn

### Parameters

- `paramSourceTeam`: Source Team

- `paramCharacterSubtype`: Subtype

- `paramCardEffects`: Card Effects


## RelicEffectAddEffectPerPileStartOfTurn

### Parameters

- `paramMinInt`: Target Card Pile^ - Pile to Count cards from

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

- `paramMaxInt`: Pile Count Threshold^ - Ex: 10 = trigger CardEffect every 10 cards

- `paramBool`: Apply to all Rooms?

- `paramCardEffects`: Card Effects

- `paramStatusEffects`: Status Effects


## RelicEffectAddEffectStartOfTurn

### Parameters

- `paramInt`: Rooms Affected^ - Which Rooms will be affected when this artifact triggers

  **Valid values:**

  | Value | Meaning |
  |---:|---|
  | 0 | ApplyToCurrentRoom |
  | 1 | ApplyToAllRooms |
  | 2 | ApplyToRandomRoom |

- `paramCardEffects`: Card Effects


## RelicEffectAddEquipmentLimit

### Parameters

- `paramInt`: Add Amount^ - How much to raise the equipment limit

- `paramBool`: Only Graft Equipment^ - Equipment limit is only raised for graft equipment.

- `paramCharacterSubtype`: Character Subtypes^ - Character Subtypes


## RelicEffectAddGoldOnExhaust

### Parameters

- `paramInt`: Gold Amount


## RelicEffectAddGoldOnPurge

### Parameters

- `paramInt`: Gold Amount

- `paramCardType`: Purged Card Type Filter


## RelicEffectAddGoldOnPyreDamage

### Parameters

- `paramInt`: Gold Amount


## RelicEffectAddPermanentCorruptionStartOfCombat

### Parameters

- `paramInt`: Add Permanent Amount

- `paramFloat`: Floor Index


## RelicEffectAddPostBattleReward

### Parameters

- `paramReward`: Reward


## RelicEffectAddPostBattleRewardOnBossDeath

### Parameters

- `paramReward`: Reward

- `paramInt`: Num Applications

- `paramExcludeCharacterSubtypes`: Boss Tags


## RelicEffectAddPrecachedBattleCardToHand

### Parameters

- `paramCardPool`: Card Pool^ - Randomly choose one of the primary or allied clan cards in this pool.


## RelicEffectAddPyreAttackAndHealthPerCardInDeck

### Parameters

- `paramInt`: Pyre Attack Bonus

- `paramInt2`: Pyre Health Bonus


## RelicEffectAddRelic

### Parameters

- `paramRelic`: Relic


## RelicEffectAddRelicStartOfRun

### Parameters

- `paramRelic`: Starting Relic


## RelicEffectAddRemoveTempUpgradeOnUnitTrigger

### Parameters

- `paramSourceTeam`: Source Team

- `paramTrigger`: Trigger

- `paramCharacterSubtype`: Required Subtype

- `paramCardUpgradeData`: Temp Upgrade

- `paramBool`: Remove

- `paramInt2`: Upgrade Lifetime

  **Valid values:**

  | Value | Meaning |
  |---:|---|
  | 0 | TemporaryUntilEndOfBattle |
  | 1 | TemporaryUntilUnitDeath |


## RelicEffectAddSpellUpgradeSlot

_This class has no documented parameters._



## RelicEffectAddStartingUpgradeToCardDrafts

### Parameters

- `paramEnhancerPool`: Enhancer Rewards

- `paramBool`: Apply to Single Random Card


## RelicEffectAddStartingUpgradeToUnitCards

### Parameters

- `paramEnhancerPool`: Enhancer Rewards

- `paramCardFilter`: Unit Card Filter

- `paramInt2`: Upgrade Selection Method

  **Valid values:**

  | Value | Meaning |
  |---:|---|
  | 0 | SelectRandom |
  | 1 | SelectRandomAllowMultiple |
  | 2 | SelectAll |


## RelicEffectAddStatusEffectMultiplier

### Parameters

- `paramInt`: Multiplier

- `paramStatusEffects`: Status Effects


## RelicEffectAddStatusEffectOnCorruptionAdded

### Parameters

- `paramSourceTeam`: Target Team

- `paramTargetMode`: Target Mode

- `paramStatusEffects`: Status Effects

- `paramBool`: Apply Only During Monster Turn^ - If true, the status effects will only be applied if corruption is added during the monster turn.


## RelicEffectAddStatusEffectOnDamage

### Parameters

- `paramSourceTeam`: Target Team

- `paramStatusEffects`: Status Effects To Apply

- `paramBool`: Allow Negative


## RelicEffectAddStatusEffectOnEnterPyreRoom

### Parameters

- `paramBool`: Ignore Bosses?

- `paramStatusEffects`: Status Effects

- `paramInt`: Max Activations Per Battle


## RelicEffectAddStatusEffectOnEnterRoomIndex

### Parameters

- `paramStatusEffects`: Status Effects

- `paramInt`: Room Index

- `paramSourceTeam`: Source Team

- `paramBool`: First Wave Only


## RelicEffectAddStatusEffectOnFirstSpawn

### Parameters

- `paramSourceTeam`: Target Team

- `paramInt`: Restrict to Room Index

- `paramInt2`: Max HP % as Stacks^ - Percentage of max health used as the number of stacks to add of the given status effect (overrides the Count on the status effect).<br><br>For example, if this is set to 50, an enemy with max health of 120 will have 60 stacks of the status effect added.

- `paramBool`: Restrict to Room?

- `paramString`: NoCard / OnlyFromCard^ - NoCard = The status effect is only added to characters that aren't summoned from a card. OnlyFromCard = The status effect is only added to characters that are summoned from a card.

- `paramCharacterSubtype`: Required Subtype

- `paramExcludeCharacterSubtypes`: Excluded Subtypes

- `paramStatusEffects`: Status Effects

- `paramBool2`: Require Graft

- `paramCharacters`: Character Filter


## RelicEffectAddStatusEffectOnMoonPhase

### Parameters

- `paramSourceTeam`: Target Team

- `paramTargetMode`: Target Mode

- `paramStatusEffects`: Status Effects

- `paramCharacterSubtype`: Required Subtype

- `paramBool`: Do Not Animate?

- `paramInt2`: Active Moon Phases^ - Phases when status effect is applied

  **Valid values:**

  | Value | Meaning |
  |---:|---|
  | 1 | New |
  | 2 | Full |
  | 4 | None |


## RelicEffectAddStatusEffectOnOtherStatusRemoved

### Parameters

- `paramString`: Other Status ID

- `paramSourceTeam`: Target Team

- `paramStatusEffects`: Status Effects


## RelicEffectAddStatusEffectOnSpawn

### Parameters

- `paramSourceTeam`: Target Team

- `paramInt`: Restrict to Room Index

- `paramInt2`: Max HP % as Stacks^ - Percentage of max health used as the number of stacks to add of the given status effect (overrides the Count on the status effect).<br><br>For example, if this is set to 50, an enemy with max health of 120 will have 60 stacks of the status effect added.

- `paramBool`: Restrict to Room?

- `paramString`: NoCard / OnlyFromCard^ - NoCard = The status effect is only added to characters that aren't summoned from a card. OnlyFromCard = The status effect is only added to characters that are summoned from a card.

- `paramCharacterSubtype`: Required Subtype

- `paramExcludeCharacterSubtypes`: Excluded Subtypes

- `paramStatusEffects`: Status Effects

- `paramBool2`: Require Graft

- `paramCharacters`: Character Filter


## RelicEffectAddStatusEffectOnSpawnCov10Hack

### Parameters

- `paramSourceTeam`: Target Team

- `paramInt`: Restrict to Room Index

- `paramBool`: Restrict to Room?

- `paramString`: NoCard / OnlyFromCard^ - NoCard = The status effect is only added to characters that aren't summoned from a card. OnlyFromCard = The status effect is only added to characters that are summoned from a card.

- `paramCharacterSubtype`: Required Subtype

- `paramExcludeCharacterSubtypes`: Excluded Subtypes

- `paramStatusEffects`: Status Effects


## RelicEffectAddStatusEffectOnStatusApplied

### Parameters

- `paramInt`: Status Effect Conditions^ - Optional filters based on stack counts

  **Valid values:**

  | Value | Meaning |
  |---:|---|
  | 0 | None |
  | 1 | AddOnlyIfNonZeroStacks |
  | 2 | AddOnlyOnFirstTimeApplication |

- `paramSourceTeam`: Target Team

- `paramStatusEffects`: Status Effects


## RelicEffectAddStatusEffectOnTurnStart

### Parameters

- `paramSourceTeam`: Target Team

- `paramStatusEffects`: Status Effects

- `paramCharacterSubtype`: Required Subtype

- `paramInt`: Turn Count

- `paramBool`: Do Not Animate?


## RelicEffectAddStatusEffectOnUnitMoved

### Parameters

- `paramInt`: Restrictions

  **Valid values:**

  | Value | Meaning |
  |---:|---|
  | 1 | AscendOnly |
  | 2 | DescendOnly |
  | 4 | ExcludeAttemptedMovement |
  | 8 | ExcludeNormalMovement |

- `paramExcludeCharacterSubtypes`: Excluded Subtypes

- `paramStatusEffects`: Status Effects^ - If more than one, a status will be selected at random

- `paramInt2`: Starting Position^ - Position target moved should start from

  **Valid values:**

  | Value | Meaning |
  |---:|---|
  | 0 | Any |
  | 1 | Front |
  | 2 | Back |

- `paramCardType`: Source Card Type^ - Card type that triggered move./n/nUse 'Invalid' for any type or card


## RelicEffectAddStatusEffectToTeamOnSpawn

### Parameters

- `paramSourceTeam`: Target Team

- `paramInt`: Restrict to Room Index

- `paramBool`: Restrict to Room?

- `paramString`: NoCard / OnlyFromCard^ - NoCard = The status effect is only added to characters that aren't summoned from a card. OnlyFromCard = The status effect is only added to characters that are summoned from a card.

- `paramCharacterSubtype`: Required Subtype

- `paramExcludeCharacterSubtypes`: Excluded Subtypes

- `paramStatusEffects`: Status Effects


## RelicEffectAddStatusOnUnitMovedUpDown

### Parameters

- `paramInt`: Restrictions

  **Valid values:**

  | Value | Meaning |
  |---:|---|
  | 1 | AscendOnly |
  | 2 | DescendOnly |
  | 4 | ExcludeAttemptedMovement |
  | 8 | ExcludeNormalMovement |

- `paramExcludeCharacterSubtypes`: Excluded Subtypes

- `paramStatusEffects`: Status Effects^ - If more than one, a status will be selected at random


## RelicEffectAddTempSoloUnitUpgradeStartOfTurn

### Parameters

- `paramSourceTeam`: Source Team

- `paramCharacterSubtype`: Subtype

- `paramCardEffects`: Card Effects

- `paramCardUpgradeData`: Temp Upgrade

- `paramBool`: Upgrade is Removable^ - Manages upgraded units when team size increases:<br><br>TRUE - Remove upgrade at start of turn.<br>FALSE - Leave as-is


## RelicEffectAddTempUpgrade

### Parameters

- `paramSourceTeam`: Source Team

- `paramCardUpgradeData`: Temp Upgrade

- `paramBool`: Apply to Cardless Spawns


## RelicEffectAddTempUpgradeOnGoldThreshold

### Parameters

- `paramInt`: Gold Threshold

- `paramCardType`: Card Type

- `paramCharacterSubtype`: Required Subtype

- `paramCardUpgradeData`: Temp Upgrade


## RelicEffectAddTempUpgradePerRelic

### Parameters

- `paramSourceTeam`: Source Team

- `paramCardUpgradeData`: Temp Upgrade

- `relicScalingCount`: Scaling Count


## RelicEffectAddTempUpgradeToCardsInHandIfCheaper

### Parameters

- `paramCardType`: Card Type

- `paramCardUpgradeData`: Card Upgrade


## RelicEffectAddTempUpgradeToRandomCardInHand

### Parameters

- `paramCardType`: Card Type

- `paramInt`: Num Cards to Upgrade

- `paramCardUpgradeData`: Temp Upgrade


## RelicEffectAddTrainRoomAttachmentOnMoonPhase

### Parameters

- `paramSourceTeam`: Target Team

- `paramCardUpgradeData`: Upgrade to Apply

- `paramInt`: Starting Moon Phase^ - Set Moon Phase on start of combat.

  **Valid values:**

  | Value | Meaning |
  |---:|---|
  | 1 | New |
  | 2 | Full |
  | 4 | None |

- `paramInt2`: Active Moon Phases^ - Phases when attachmemt is applied.

  **Valid values:**

  | Value | Meaning |
  |---:|---|
  | 1 | New |
  | 2 | Full |
  | 4 | None |

- `paramBool`: Allowed in Pyre Room


## RelicEffectAddTrainRoomAttachmentOnStartOfCombat

### Parameters

- `paramSourceTeam`: Target Team

- `paramCardUpgradeData`: Upgrade to Apply

- `paramInt`: Train Room Index^ - Train room to apply upgrade to on start of combat.

- `paramInt2`: Attachment Type^ - Default = 1 per Room, Swappable<br>Embedded = 1 per Room, not Swappable<br>Unused = ?

  **Valid values:**

  | Value | Meaning |
  |---:|---|
  | 0 | Default |
  | 1 | Embedded |


## RelicEffectAddTrait

### Parameters

- `paramCardType`: Card Type

- `paramSourceTeam`: Team

- `traits`: Traits

- `excludedTraits`: Excluded Traits


## RelicEffectAddTraitToHand

### Parameters

- `paramCardType`: Card Type

- `paramSourceTeam`: Source Team

- `traits`: Traits

- `excludedTraits`: Excluded Traits


## RelicEffectAddTrigger

### Parameters

- `paramSourceTeam`: Source Team

- `paramCharacterSubtype`: Required Subtype

- `triggers`: Triggers

- `paramBool`: No Count Modifiers Allowed^ - Added trigger ignores effects from artifacts that amplify trigger counts

- `paramCharacters`: Character Filter


## RelicEffectAddTriggerOnEnemySpawn

### Parameters

- `triggers`: Triggers

- `paramBool`: No Count Modifiers Allowed^ - Added trigger ignores effects from artifacts that amplify trigger counts

- `paramSourceTeam`: Source Team

- `paramExcludeCharacterSubtypes`: Exclude Character Subtypes


## RelicEffectAddUnitUpgradeOnMoonPhase

### Parameters

- `paramSourceTeam`: Target Team

- `paramCharacterSubtype`: Required Subtype

- `paramCardUpgradeData`: Upgrade to Apply

- `paramInt2`: Active Moon Phases^ - Phases when upgrade is applied.

  **Valid values:**

  | Value | Meaning |
  |---:|---|
  | 1 | New |
  | 2 | Full |
  | 4 | None |

- `paramBool`: Require Equipment?


## RelicEffectAddUnitUpgradePerPile

### Parameters

- `paramMinInt`: Target Card Pile^ - Pile to Count cards from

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

- `paramMaxInt`: Pile Count Threshold^ - Ex: 10 = Add One Upgrade every 10 cards

- `paramSourceTeam`: Target Team

- `paramCharacterSubtype`: Required Subtype

- `paramCardUpgradeData`: Upgrade to Apply


## RelicEffectAddUnitUpgradeSlot

### Parameters

- `paramCharacterSubtype`: Subtype^ - Optional: Only for this subtype


## RelicEffectAddUnitUpgradeTillEndCombatOnMooncycle

### Parameters

- `paramSourceTeam`: Target Team

- `paramCharacterSubtype`: Required Subtype

- `paramCardUpgradeData`: Upgrade to Apply

- `paramBool`: Require Equipment?


## RelicEffectAdditionalDrawDuringRelentless

### Parameters

- `paramInt`: Cards to Draw


## RelicEffectAdditionalDrawForEnemyOccupiedFloors

_This class has no documented parameters._



## RelicEffectAdditionalDrawOnTowerFullHealth

### Parameters

- `paramInt`: Additional Cards to Draw


## RelicEffectAdditionalDrawPerCardType

### Parameters

- `paramCardType`: Card Type

- `paramInt`: Number of Cards of Type Per +1 Draw^ - If this is 3, then if you have 8 cards of the type in your deck, you will have +2 draw.


## RelicEffectAdditionalForgePoints

### Parameters

- `paramInt`: Additional Forge Points


## RelicEffectAdditionalSmeltEmber

### Parameters

- `paramInt`: Additional Smelt Ember


## RelicEffectAdjustAttackByStatusEffect

### Parameters

- `paramSourceTeam`: Source Team

- `paramStatusEffects`: Status Effect^ - Only uses the first status effect

- `paramInt`: Multiplier


## RelicEffectAdjustMixAmount

### Parameters

- `paramInt`: Add or Remove Amount^ - Whenever mix is performed, the number for the mix will be adjusted by this amount.

- `paramInt2`: Additional Mixes^ - Whenever a mix is performed, follow-up mixes may happen.

- `paramMinInt`: Mix amounts for additional mixes^ - For additional mixexs, how much to mix.


## RelicEffectAllDamageIsPiercing

_This class has no documented parameters._



## RelicEffectApplyCardUpgradeOnCardTraitAdded

### Parameters

- `traits`: Trigger On Traits Added

- `paramCardUpgradeData`: Card Upgrade

- `paramBool`: Remove On Discard


## RelicEffectApplyCardUpgradeToHandEndOfTurn

### Parameters

- `traits`: Upgrade Cards That Have These Traits

- `paramCardUpgradeData`: Card Upgrade

- `paramBool`: Remove On Discard


## RelicEffectApplyCardUpgradeToHandEndOfTurnOnMoon

### Parameters

- `paramCardUpgradeData`: Card Upgrade

- `paramBool`: Remove On Discard

- `paramInt2`: Active Moon Phases^ - Phases when status effect is applied

  **Valid values:**

  | Value | Meaning |
  |---:|---|
  | 1 | New |
  | 2 | Full |
  | 4 | None |


## RelicEffectApplyExtraPyreDamage

### Parameters

- `paramInt`: Damage Amount


## RelicEffectAutoselectTrainPath

_This class has no documented parameters._



## RelicEffectBalatroBananaShake

_This class has no documented parameters._



## RelicEffectBlockRoomSummon

### Parameters

- `paramBool`: Only During Deployment Phase

- `paramInt`: Rooms

  **Valid values:**

  | Value | Meaning |
  |---:|---|
  | 1 | Bottom |
  | 2 | Middle |
  | 4 | Top |


## RelicEffectBuffPyreForBossKill

### Parameters

- `paramInt`: Attack

- `paramInt2`: Health

- `paramBool`: Only Minibosses


## RelicEffectBumpOnTurnEnd

### Parameters

- `paramInt`: Bump Direction

- `paramSourceTeam`: Afflicted Team


## RelicEffectCardDrawOnCardDraw

### Parameters

- `paramInt`: Num Cards To Draw


## RelicEffectCardDrawOnCardPlay

### Parameters

- `paramInt`: Num Cards To Draw

- `paramCharacterSubtype`: Character Subtype^ - If card played spawns a unit, the unit must be of this subtype.

- `paramCardType`: Card Type^ - If a type is specified, card played must be of this type.

- `traits`: Optional Traits^ - If a trait is specified, card played must have that trait.


## RelicEffectCardDrawOnHeal

### Parameters

- `paramSourceTeam`: Source Team

- `paramInt`: Num Cards To Draw


## RelicEffectCardDrawPerPileStartOfTurn

### Parameters

- `paramMinInt`: Target Card Pile^ - Pile to Count cards from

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

- `paramMaxInt`: Pile Count Threshold^ - Ex: 10 = draw extra card for every 10 in pile


## RelicEffectCardDuplicator

### Parameters

- `paramInt`: Number of Copies

- `paramBool`: Remove Original

- `paramCardFilter`: Card Upgrade Mask

- `paramCardUpgradeData`: Card Upgrade


## RelicEffectCardUpgrade

### Parameters

- `paramCardUpgradeData`: Card Upgrade

- `paramCardType`: Applicable Card Type

- `paramCharacterSubtype`: Applicable Card Character Subtype

- `paramUseIntRange`: Filter By Cost Range

- `paramMinInt`: Min Cost

- `paramMaxInt`: Max Cost


## RelicEffectCardUpgradeRandomCardsInDeck

### Parameters

- `paramInt`: Count of Upgrades to Apply

- `paramCardUpgradePool`: Upgrade Pool

- `paramCardUpgradeMaskData`: Upgrade Mask (optional) - see tooltip^ - Note: Mask on the individual upgrades from the upgrade pool are ignored. Make sure this mask completely covers your needs.


## RelicEffectCardsFromHandToDeck

_This class has no documented parameters._



## RelicEffectChanceAddEffectAfterSpawn

### Parameters

- `paramInt`: Percent Chance

- `paramInt2`: Room Restriction^ - Special case handling for triggering by room per turn

  **Valid values:**

  | Value | Meaning |
  |---:|---|
  | 0 | None |
  | 1 | OncePerRoom |

- `paramSourceTeam`: Target Team

- `paramCharacterSubtype`: Character Subtype

- `paramExcludeCharacterSubtypes`: Exclude Character Subtypes

- `paramCardEffects`: Card Effects


## RelicEffectChanceAddEffectOnDamageCardPlayed

### Parameters

- `paramInt`: % Chance (out of 100)

- `paramCardEffects`: Card Effects


## RelicEffectChanceAddEffectOnSpawn

### Parameters

- `paramInt`: Percent Chance

- `paramInt2`: Room Restriction^ - Special case handling for triggering by room per turn

  **Valid values:**

  | Value | Meaning |
  |---:|---|
  | 0 | None |
  | 1 | OncePerRoom |

- `paramSourceTeam`: Target Team

- `paramCharacterSubtype`: Character Subtype

- `paramExcludeCharacterSubtypes`: Exclude Character Subtypes

- `paramCardEffects`: Card Effects


## RelicEffectChanceBackToFrontOnTrigger

### Parameters

- `paramInt`: Percent Chance

- `appliedVfx`: Applied VFX


## RelicEffectChanceToDestroySelf

### Parameters

- `paramInt`: Percent Chance To Destroy Relic (0-100)


## RelicEffectChangeFloorCapacity

### Parameters

- `paramInt`: Additional Floor Capacity


## RelicEffectChangeGoldReward

### Parameters

- `paramFloat`: Gold Reward Multiplier


## RelicEffectChangeHeroSpawnRoom

### Parameters

- `paramInt2`: Heroes Starter Room

  **Valid values:**

  | Value | Meaning |
  |---:|---|
  | 0 | FirstFloor |
  | 1 | SecondFloor |
  | 2 | ThirdFloor |


## RelicEffectChangeNumCardsToApplyRandomDraftEnhancerTo

### Parameters

- `paramInt`: Additional Enhanced Cards


## RelicEffectChangeSingleFloorCapacity

### Parameters

- `paramFloat`: Floor Index

- `paramInt`: Capacity Amount


## RelicEffectChangeStartingHandSize

### Parameters

- `paramInt`: Increase Or Decrease To Starting Hand Size


## RelicEffectChangeTraitCorruption

### Parameters

- `paramInt`: Corruption Amount


## RelicEffectChangeTreasureUnitCount

### Parameters

- `paramInt`: Additional Unit Count


## RelicEffectChooseDiscardsDrawReplacementsOnPostOpeningDraw

_This class has no documented parameters._



## RelicEffectConserveEnergyEndOfTurn

_This class has no documented parameters._



## RelicEffectConserveEnergyEndOfTurnFlatAmount

### Parameters

- `paramInt`: Flat Amount To Conserve Across Turns


## RelicEffectConserveEnergyStartOfTurn

_This class has no documented parameters._



## RelicEffectConserveForgePoints

### Parameters

- `paramInt`: Conserved Amount^ - FlatMaxAmount - value used as cap<br><br>PercentOfCurrent - value [0 - 100]%

- `paramInt2`: ConserveMode

  **Valid values:**

  | Value | Meaning |
  |---:|---|
  | 0 | FlatMaxAmount |
  | 1 | PercentOfCurrent |


## RelicEffectCopyCardOnCardPlay

### Parameters

- `paramCardType`: Card Type

- `paramCardUpgradeData`: Card Upgrade^ - Applied to copied card

- `traits`: Required Traits

- `paramInt`: Number of Copies

- `paramBool`: Copy is Permanent

- `paramBool2`: Exclude Champions^ - If turned on, champions do not get bonus attack.


## RelicEffectCopyRandomCardFromDeckEndOfBattle

### Parameters

- `paramCardFilter`: Card Filter


## RelicEffectCorruptionOnCorruptRestrictedPlayed

### Parameters

- `paramInt`: Corruption Amount


## RelicEffectCurrencyForPyreDamage

### Parameters

- `paramBool`: DEPRECATED MT1 DLC - IGNORE

- `paramInt`: Currency Amount


## RelicEffectDamageEnemyOnAscend

### Parameters

- `paramInt`: Damage Amount

- `appliedVfx`: Applied VFX


## RelicEffectDamageEnemyOnDescend

### Parameters

- `paramInt`: Damage Amount

- `appliedVfx`: Applied VFX


## RelicEffectDamageEnemyOnFriendlyTrigger

### Parameters

- `paramTrigger`: Trigger

- `paramSourceTeam`: Source Team

- `paramInt`: Damage Amount

- `paramStatusEffects`: Status Effects

- `paramCharacterSubtype`: Character Subtype

- `paramTargetMode`: Target Mode

- `appliedVfx`: Applied VFX


## RelicEffectDamageEnemyOnHeal

### Parameters

- `paramSourceTeam`: Source Team

- `paramInt`: Heal To Damage Multiplier

- `appliedVfx`: Applied VFX


## RelicEffectDamageForNumCardsStartOfBattle

### Parameters

- `paramInt`: Num cards^ - You will take damage for each card under this many cards in your deck at the start of battle.

- `paramInt2`: Damage amount^ - You will take this much damage for each card under Num Cards in your deck at the start of battle.


## RelicEffectDamageOnCardPlayed

### Parameters

- `paramInt`: Damage

- `paramCardType`: Card Type

- `paramSourceTeam`: Team

- `paramTargetMode`: Target Mode

- `traits`: Required Traits

- `appliedVfx`: Applied VFX

- `paramInt2`: Required Moon Phase


## RelicEffectDamageOnCorruptionAdded

### Parameters

- `paramInt`: Damage Amount

- `paramSourceTeam`: Target Team

- `paramTargetMode`: Target Mode

- `appliedVfx`: Applied VFX


## RelicEffectDamageOnExhaust

### Parameters

- `paramInt`: Damage

- `paramSourceTeam`: Target Team

- `paramTargetMode`: Target Mode

- `appliedVfx`: Applied VFX


## RelicEffectDamageOnMonsterSummoned

### Parameters

- `paramInt`: Damage

- `paramSourceTeam`: Team

- `paramTargetMode`: Target Mode

- `appliedVfx`: Applied VFX


## RelicEffectDamageOnUnitAbility

### Parameters

- `paramInt`: Damage Amount


## RelicEffectDamageOrHealUnitsEndOfTurn

### Parameters

- `paramSourceTeam`: Source Team (NONE for ALL)

- `paramInt`: HP Delta

- `paramBool`: Is Heal?

- `appliedVfx`: Applied VFX


## RelicEffectDamagePyreOnMerchantPurchase

### Parameters

- `paramInt`: Damage Amount


## RelicEffectDamagePyreStartOfRun

### Parameters

- `paramInt`: Damage Amount

- `paramBool`: Percent


## RelicEffectDisableCharacterDespawns

_This class has no documented parameters._



## RelicEffectDisableRoomPreview

_This class has no documented parameters._



## RelicEffectDisableShards

_This class has no documented parameters._



## RelicEffectDisableTowerHealing

_This class has no documented parameters._



## RelicEffectDisableUndo

_This class has no documented parameters._



## RelicEffectDisableUnitAbilities

_This class has no documented parameters._



## RelicEffectDrawCardAfterEachClanPlayed

### Parameters

- `paramInt2`: Num Cards to Draw

- `paramBool`: Draw Card Next Turn


## RelicEffectDrawCardAndGainEmberOnDrawType

### Parameters

- `paramCardFilter`: Card Trigger Type Filter

- `paramCardFilterSecondary`: Card Draw Type Filter

- `paramInt`: Ember Amount

- `paramInt2`: Num Cards to Draw


## RelicEffectDrawOnCardPurged

### Parameters

- `paramInt`: Num Cards To Draw

- `paramCardType`: Purged Card Type Filter


## RelicEffectDrawOnCorruptionAdded

### Parameters

- `paramInt`: Num Cards


## RelicEffectDrawOnPreOpeningDraw

### Parameters

- `paramInt`: Num Card Type 1 To Draw

- `paramInt2`: Num Card Type 2 To Draw

- `paramCardFilter`: Card Type 1 Filter^ - If no filter is specified, any card can be drawn

- `paramCardFilterSecondary`: Card Type 2 Filter^ - If no filter is specified, any card can be drawn

- `paramBool`: Expand Opening Draw Count^ - If TRUE, opening hand card count expands to 'normal count' + 'bonus count'

- `paramCardUpgradeData`: Card Upgrade^ - Optional upgrade to apply to drawn cards


## RelicEffectDrawOnPreOpeningDrawCascade

### Parameters

- `paramInt`: Num Card Type 1 To Draw

- `paramInt2`: Num Card Type 2 To Draw

- `paramCardFilter`: Card Type 1 Filter^ - If no filter is specified, any card can be drawn

- `paramCardFilterSecondary`: Card Type 2 Filter^ - If no filter is specified, any card can be drawn

- `paramBool`: Expand Opening Draw Count^ - If TRUE, opening hand card count expands to 'normal count' + 'bonus count'

- `paramCardUpgradeData`: Card Upgrade^ - Optional upgrade to apply to drawn cards


## RelicEffectDrawOnTrigger

### Parameters

- `paramInt`: Num Cards

- `paramTrigger`: Trigger

- `paramSourceTeam`: Source Team

- `paramStatusEffects`: Status Effects

- `paramBool`: Hide Character Notification


## RelicEffectDrawToMaxStartOfCombat

### Parameters

- `paramInt`: Not actually used for anything for the substitution


## RelicEffectEatMorselOnMorselPlayed

_This class has no documented parameters._



## RelicEffectEmberOnUnitTrigger

### Parameters

- `paramInt`: Ember Amount

- `paramTrigger`: Trigger

- `paramSourceTeam`: Source Team

- `paramCharacterSubtype`: Subtype


## RelicEffectEnableSpecialCharacters

### Parameters

- `paramSpecialCharacterType`: Special Character Type


## RelicEffectEndlessScalingOnSpawn

### Parameters

- `paramExcludeCharacterSubtypes`: Excluded Subtypes


## RelicEffectEnergyAndCardDrawOnCardPlaySequence

### Parameters

- `paramInt`: Energy Amount

- `paramInt2`: Card Draw Count


## RelicEffectEnergyAndCardDrawOnUnitSpawned

### Parameters

- `paramInt`: Energy

- `paramSourceTeam`: Team Filter


## RelicEffectEnergyOnCardEarlyDiscard

### Parameters

- `paramInt`: Energy


## RelicEffectEnergyOnCardPlay

### Parameters

- `paramInt`: Energy Amount

- `paramCardType`: Played Card Type Filter


## RelicEffectEnergyOnCardPurged

### Parameters

- `paramInt`: Energy Amount

- `paramCardType`: Purged Card Type Filter


## RelicEffectEnergyOnCorruptRestrictedPlayed

### Parameters

- `paramInt`: Energy Amount


## RelicEffectEnergyOnUnitSpawned

### Parameters

- `paramInt`: Energy

- `paramSourceTeam`: Team Filter


## RelicEffectEnhanceOnCardDiscarded

### Parameters

- `paramCardUpgradeData`: Card Upgrade

- `paramCardType`: Discarded Card Type Filter


## RelicEffectEnhanceOnMonsterExhausted

### Parameters

- `paramCardUpgradeData`: Card Upgrade


## RelicEffectExtraChampionUpgrades

_This class has no documented parameters._



## RelicEffectExtraSpawnsFirstUnitPerTurn

### Parameters

- `paramInt`: Num Extra Spawns

- `paramSourceTeam`: Team Filter


## RelicEffectFirstRoomCardIsPlayedOnAllFloors

### Parameters

- `paramInt2`: Attachment Type^ - Default = 1 per Room, Swappable<br>Embedded = 1 per Room, not Swappable<br>Unused = ?

  **Valid values:**

  | Value | Meaning |
  |---:|---|
  | 0 | Default |
  | 1 | Embedded |


## RelicEffectForceBonusEnemyCovenant

### Parameters

- `paramCovenant`: Covenant


## RelicEffectForgeEndOfTurn

### Parameters

- `paramInt`: Forge Count^ - Number of times to apply the Forge Upgrade

- `paramCardUpgradeData`: Forge Upgrade

- `paramCardFilter`: Optional Card Filter^ - Used to filter out Forge card targets.<br><br>Filters on the Forge upgrade itself will also be checked.

- `paramInt2`: Forge Target Mode^ - How valid Hand/Deck Pile cards should be targeted

  **Valid values:**

  | Value | Meaning |
  |---:|---|
  | 0 | ChooseFromHand |
  | 1 | RandomFromHand |
  | 2 | AllInHand |
  | 3 | RandomFromHandOrDeck |
  | 4 | AllInHandAndDeck |
  | 5 | AdjustForgePoints |

- `paramInt3`: Upgrade Lifetime

  **Valid values:**

  | Value | Meaning |
  |---:|---|
  | 0 | TemporaryUntilEndOfBattle |
  | 1 | Permanent |


## RelicEffectForgeEndOfTurnPerEmber

### Parameters

- `paramInt`: Forge Count^ - Number of times to Forge, scaled by Energy

- `paramCardUpgradeData`: Forge Upgrade

- `paramCardFilter`: Optional Card Filter^ - Used to filter out Forge card targets.<br><br>Filters on the Forge upgrade itself will also be checked.

- `paramInt2`: Forge Target Mode^ - How valid Hand/Deck Pile cards should be targeted

  **Valid values:**

  | Value | Meaning |
  |---:|---|
  | 0 | ChooseFromHand |
  | 1 | RandomFromHand |
  | 2 | AllInHand |
  | 3 | RandomFromHandOrDeck |
  | 4 | AllInHandAndDeck |
  | 5 | AdjustForgePoints |

- `paramInt3`: Upgrade Lifetime

  **Valid values:**

  | Value | Meaning |
  |---:|---|
  | 0 | TemporaryUntilEndOfBattle |
  | 1 | Permanent |


## RelicEffectFreezeRandomCards

### Parameters

- `paramInt`: Num Cards


## RelicEffectGainEmberAfterEachClanPlayed

### Parameters

- `paramInt`: Ember Amount


## RelicEffectGetCardCopiesOnDeck

### Parameters

- `paramInt`: Num Card Copies When Added To Deck


## RelicEffectGoldForPyreHealthOnDeparture

### Parameters

- `paramInt`: Gold for Above Health


## RelicEffectGoldOnTrigger

### Parameters

- `paramInt`: Gold Amount

- `paramTrigger`: Trigger

- `paramSourceTeam`: Source Team

- `paramStatusEffects`: Status Effects

- `appliedVfx`: Applied VFX


## RelicEffectGoldOnTriggerScaledByStatusCount

### Parameters

- `paramInt`: Gold Amount Multiplier

- `paramTrigger`: Trigger

- `paramSourceTeam`: Source Team

- `paramStatusEffects`: Status Effects

- `appliedVfx`: Applied VFX


## RelicEffectGrantRewardStartOfRun

### Parameters

- `paramGrantableReward`: Reward


## RelicEffectHealEnemyOnAscend

### Parameters

- `paramInt`: Heal Amount

- `paramExcludeCharacterSubtypes`: Exclude Character Subtypes


## RelicEffectHealEnemyOnDescend

### Parameters

- `paramInt`: Heal Amount

- `paramExcludeCharacterSubtypes`: Exclude Character Subtypes


## RelicEffectHealOnMoonPhase

### Parameters

- `paramSourceTeam`: Target Team

- `paramTargetMode`: Target Mode

- `paramCharacterSubtype`: Required Subtype

- `paramInt`: Health Amount

- `paramInt2`: Active Moon Phases^ - Phases when healing is applied

  **Valid values:**

  | Value | Meaning |
  |---:|---|
  | 1 | New |
  | 2 | Full |
  | 4 | None |


## RelicEffectHealStartOfTurn

### Parameters

- `paramInt`: Max Turns To Heal

- `paramInt2`: Healing Behavior^ - How Much Heal Applied

  **Valid values:**

  | Value | Meaning |
  |---:|---|
  | 0 | HealToFull |
  | 1 | ApplyHealingAmount |

- `paramFloat`: Healing Amount^ - Only used if Behavior = ApplyHealingAmount

- `paramSourceTeam`: Target Team

- `paramCharacterSubtype`: Target Subtype


## RelicEffectHealTrainOnPyreKill

### Parameters

- `paramInt`: HP Change

- `appliedVfx`: Applied VFX


## RelicEffectHealthChangeOnExhaust

### Parameters

- `paramInt`: HP Change


## RelicEffectIncantTriggeredByUnitAbilities

_This class has no documented parameters._



## RelicEffectIncreasePyreAttack

### Parameters

- `paramInt2`: Pyre Attack Upgrade Index

- `paramMutatorData`: Required Mutator


## RelicEffectIncreasePyreAttackFlat

### Parameters

- `paramInt`: Attack


## RelicEffectIncreasePyreHealth

### Parameters

- `paramInt2`: Pyre Health Upgrade Index

- `paramMutatorData`: Required Mutator


## RelicEffectIncreasePyreHealthFlat

### Parameters

- `paramInt`: Health


## RelicEffectModifyBackInRoomCharacterMaxAttackEachTurn

### Parameters

- `paramInt`: Attack Modifier


## RelicEffectModifyCardAttack

### Parameters

- `paramString`: CardData Asset Name^ - If non-empty, the card must be this asset name.

- `paramCharacterSubtype`: Character Subtype^ - If specified, the card must spawn a monster of this subtype.

- `paramInt`: Attack Modifier^ - How much to add to the card's attack. Can only use without the attack multiplier.

- `paramFloat`: Attack Multiplier^ - How much to multiply the card's attack. Can only use without the attack modifier.

- `paramInt2`: Unmodified Attack Multiplier^ - How much to multiply the card's base attack. Can only use without the attack modifier.

- `paramCardType`: Card Type^ - If asset name and subtype aren't specified, the card must be this type.

- `paramBool`: Multiply by Upgrade Count^ - Multiplies the amount by the number of permanent upgrades on the card.

- `paramBool2`: Multiply by Relic Count^ - Multiplies the amount by the number of collected relics.

- `paramBool3`: Exclude Champions^ - If turned on, champions do not get bonus attack.

- `paramBool4`: Exclude Starter Relics^ - If turned on, starter relics will not be counted.

- `paramCardFilter`: Card Filter^ - Optional filter applied before all other checks on target cards


## RelicEffectModifyCardCostIfNoUpgrades

### Parameters

- `paramInt`: Cost Change Amount

- `paramCardType`: Exclusive Card Type^ - Optional Filter for Specific Card Type


## RelicEffectModifyCardDraftRarity

### Parameters

- `paramRarityTicketType`: Rarity Lists^ - The rarity lists to apply these multipliers to.

- `paramRarityMultipliers`: Rarity Multipliers^ - How much to multiply the BalanceData value of this rarity type.


## RelicEffectModifyCardHealingPower

### Parameters

- `paramInt`: Healing Modifier


## RelicEffectModifyCardHealth

### Parameters

- `paramString`: CardData Asset Name^ - If non-empty, the card must be this asset name.

- `paramCharacterSubtype`: Character Subtype^ - If specified, the card must spawn a monster of this subtype.

- `paramInt`: Health Modifier^ - How much to add to the card's HP. Can only use without the health multiplier.

- `paramInt2`: Health Multiplier^ - How much to multiply the card's HP. Can only use without the health modifier.

- `paramCardType`: Card Type^ - If asset name and subtype aren't specified, the card must be this type.

- `paramBool`: Multiply by Upgrade Count^ - Multiplies the amount by the number of permanent upgrades on the card.


## RelicEffectModifyCardHealthPerRarityType

### Parameters

- `paramInt`: Scaling Amount^ - Amount Health to add per card of the specified rarity type.

- `paramCardType`: Applicable Card Type^ - If asset name and subtype aren't specified, the card must be this type.

- `paramCardRarityType`: Card Rarity Filter^ - The type of card that scales with rarity.


## RelicEffectModifyCardMagicPowerOnCardPlayed

### Parameters

- `paramInt`: Power Modifier

- `traits`: Required Traits^ - A card with this trait will get more power when it's played.


## RelicEffectModifyCardMagicalPower

### Parameters

- `paramInt`: Power Modifier


## RelicEffectModifyCardMagicalPowerScaling

### Parameters

- `paramInt`: Power Multiplier

- `paramCardType`: Card Type^ - Multiplies power by the number of this type of card you have in your deck.


## RelicEffectModifyCardPlayedCostStat

### Parameters

- `paramInt`: Modifier Amount


## RelicEffectModifyCardTypeCost

### Parameters

- `paramInt`: Cost Modifier

- `paramCardType`: Card Type

- `paramBool`: No Restrictions^ - TRUE - Apply cost mod regardless of the card type<br><br>FALSE - If applying to Monsters, Champs will only accept reductions

- `paramCharacterSubtype`: Character Subtype^ - Optional, only applies if Card Type is 'Monster'


## RelicEffectModifyCharacterAttackDamage

### Parameters

- `paramSourceTeam`: Source Team

- `paramCharacterSubtype`: Required Subtype

- `paramExcludeCharacterSubtypes`: Excluded Subtypes

- `paramInt`: Damage Amount

- `paramTrigger`: Trigger

- `paramCardType`: Card Type

- `paramBool`: Use Upgrade Data?

- `paramCardUpgradeData`: Card Upgrade

- `paramMutatorData`: Required Mutator


## RelicEffectModifyCharacterAttackOrHealthPercentage

### Parameters

- `paramSourceTeam`: Source Team

- `paramInt`: % Modification, e.g. 10 for +10%

- `paramBool`: Apply to Health?

- `paramCharacterSubtype`: Character subtype

- `paramMutatorData`: Required Mutator


## RelicEffectModifyCharacterMaxHealth

### Parameters

- `paramSourceTeam`: Source Team

- `paramCharacterSubtype`: Character Subtype

- `paramInt`: Heal Amount

- `paramTrigger`: Trigger

- `paramMutatorData`: Required Mutator


## RelicEffectModifyCharacterMaxHealthPerRarityType

### Parameters

- `paramSourceTeam`: Applicable Unit Type

- `paramInt`: Scaling Amount

- `paramCardRarityType`: Card Rarity Filter^ - The type of card that scales with rarity.


## RelicEffectModifyCharacterMaxHealthPerRarityTypeTrigger

### Parameters

- `paramSourceTeam`: Applicable Unit Type

- `paramInt`: Scaling Amount

- `paramCardRarityType`: Card Rarity Filter^ - The type of card that scales with rarity.

- `paramTrigger`: Trigger


## RelicEffectModifyCharacterMaxHealthPercentage

### Parameters

- `paramSourceTeam`: Source Team

- `paramCharacterSubtype`: Character Subtype

- `paramInt`: % Modification, e.g. 10 for +10%

- `paramTrigger`: Trigger


## RelicEffectModifyCorruptionOnCardPlayed

### Parameters

- `paramInt`: Corruption Modifier

- `traits`: Required Traits


## RelicEffectModifyCorruptionStartOfCombat

### Parameters

- `paramInt`: Corruption Modifier


## RelicEffectModifyDraftSkip

### Parameters

- `paramBool`: Hide Skip Button

- `paramBool2`: Costs Pyre Health Instead of Gold

- `paramInt`: Gold For Skipping

- `paramInt2`: Pyre Health For Skipping


## RelicEffectModifyDragonsHoardCap

### Parameters

- `paramInt`: Adjust Dragons Hoard Cap


## RelicEffectModifyDragonsHoardEndOfBattle

### Parameters

- `paramInt`: Dragons Hoard Amount

- `paramBool`: Require No Pyre Damage?


## RelicEffectModifyDragonsHoardStartOfCombat

### Parameters

- `paramInt`: Dragons Hoard Amount


## RelicEffectModifyEnergy

### Parameters

- `paramInt`: Energy


## RelicEffectModifyEnergyDuringDeployment

### Parameters

- `paramInt`: Energy Amount


## RelicEffectModifyEnergyOnMoonPhase

### Parameters

- `paramInt`: Energy

- `paramInt2`: Active Moon Phases^ - Phases when energy is modified.

  **Valid values:**

  | Value | Meaning |
  |---:|---|
  | 1 | New |
  | 2 | Full |
  | 4 | None |


## RelicEffectModifyEnergyReducingEveryTurn

### Parameters

- `paramInt`: Initial Energy

- `paramInt2`: Reduction Per Turn

- `paramBool`: Allow During Deployment Phase


## RelicEffectModifyEnergyScaling

### Parameters

- `paramInt`: Cards Per Energy

- `paramBool`: Round Down

- `paramCardType`: Card Type


## RelicEffectModifyEnergyStartOfCombat

### Parameters

- `paramInt`: Energy Amount


## RelicEffectModifyEnergyWhenFloorsOccupied

### Parameters

- `paramMinInt`: Bonus All Floors Occupied

- `paramMaxInt`: Capacity Threshold

- `paramInt`: Bonus at Capacity Threshold


## RelicEffectModifyFirstCardCostPerPile

### Parameters

- `paramMinInt`: Target Card Pile^ - Pile to Count cards from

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

- `paramMaxInt`: Pile Count Threshold^ - Ex: 10 = cost mod for every 10 cards

- `paramCardType`: Card Type


## RelicEffectModifyFloorCapacityByTowerHealth

### Parameters

- `paramInt`: Capacity Amount

- `paramInt2`: Floor Index

- `paramFloat`: Pyre Health Percentage


## RelicEffectModifyForgeUpgrade

### Parameters

- `paramCardUpgradeData`: Forge Upgrade Mod^ - Upgrade applied additively to the default Forge Upgrade (and scaled by Forge Points)


## RelicEffectModifyFrontInRoomCharacterMaxHealthEachTurn

### Parameters

- `paramCardUpgradeData`: Card Upgrade


## RelicEffectModifyGoldEndOfBattle

### Parameters

- `paramInt`: Gold Amount

- `paramBool`: Require No Pyre Damage?


## RelicEffectModifyMagicPowerPerGold

### Parameters

- `paramInt`: Additional Dmg per Gold Divisor

- `paramInt2`: Gold Divisor


## RelicEffectModifyMaxCorruption

### Parameters

- `paramInt`: Corruption Amount


## RelicEffectModifyMerchantAddGoods

### Parameters

- `paramReward`: Reward To Add

- `paramMerchantList`: Valid Merchants

- `paramBool`: Once Per Visit


## RelicEffectModifyMerchantAllCosts

### Parameters

- `paramFloat`: Additional Cost Multiplier


## RelicEffectModifyMerchantBlessingCosts

### Parameters

- `paramFloat`: Additional Cost Multiplier


## RelicEffectModifyMerchantFrontlineCosts

### Parameters

- `paramFloat`: Additional Cost Multiplier


## RelicEffectModifyMerchantHealingCosts

### Parameters

- `paramFloat`: Additional Cost Multiplier


## RelicEffectModifyMerchantPurgeCosts

### Parameters

- `paramFloat`: Additional Cost Multiplier

- `paramBool`: Activate Secondary Costs


## RelicEffectModifyMerchantReplaceGoods

### Parameters

- `paramReward`: What To Replace

- `paramReward2`: Replacement


## RelicEffectModifyMerchantRerollCosts

### Parameters

- `paramFloat`: Additional Cost Multiplier


## RelicEffectModifyMonsterCapacity

### Parameters

- `paramInt`: Capacity Modifier

- `paramString`: Monster Name (Optional)

- `paramCharacterSubtype`: Character Subtype

- `paramBool`: Modify All?


## RelicEffectModifyMonsterCost

### Parameters

- `paramString`: CardData asset name^ - If specified, the card has to be the one with this asset name.

- `paramCharacterSubtype`: Character Subtype^ - If card asset name not specified, the card has to be a monster card with this character subtype.

- `paramInt`: Cost Modifier


## RelicEffectModifyPlayCountForExhaust

### Parameters

- `paramInt`: Play Count For Exhaust Modifier


## RelicEffectModifyRandomRoomCapacity

### Parameters

- `paramInt`: Capacity Amount


## RelicEffectModifyRandomRoomCapacityAfterBattle

### Parameters

- `paramInt`: Capacity Amount


## RelicEffectModifyRoomCapacityOnCardPlay

### Parameters

- `paramInt`: Capacity Amount

- `paramCardType`: Played Card Type Filter


## RelicEffectModifyStatusMagnitude

### Parameters

- `paramStatusEffects`: Status Effect^ - Only considers the first status effect. This is the status effect that gets modified.

- `paramSourceTeam`: Source Team^ - Only modifies the status effect for this team. If None, modifies both teams.

- `paramInt`: Modifier Amount


## RelicEffectModifyTargetsRandom

### Parameters

- `paramCardFilter`: Card Filter


## RelicEffectModifyTowerMaxHealth

### Parameters

- `paramInt`: Health Amount


## RelicEffectModifyTrainRoomCardCostIfNoUnitsOnFloor

### Parameters

- `paramInt`: Cost Reduction


## RelicEffectModifyTrait

### Parameters

- `paramCardFilter`: Card Filter

- `paramCardFilterSecondary`: Card Filter 2

- `sourceCardTraitParam`: Source Card Trait

- `targetCardTraitParam`: Target Card Trait


## RelicEffectModifyTrial

### Parameters

- `paramBool`: Force Trial On


## RelicEffectModifyTrialGoldRewards

### Parameters

- `paramInt`: Additional Gold Percent


## RelicEffectModifyTriggerCount

### Parameters

- `paramInt`: Count Modifier

- `paramTrigger`: Trigger

- `paramBool`: All Triggers?

- `paramBool2`: Can Apply to Hero Team?^ - Count Mods normally only apply to Monsters, but if a Hero has on certain Equipment, we may want to give them extra trigger counts too.

- `cardTriggers`: Excluded Card Triggers


## RelicEffectModifyUnitAbilityCooldown

### Parameters

- `paramInt`: New Cooldown

- `paramInt2`: Applicable Unit Types

  **Valid values:**

  | Value | Meaning |
  |---:|---|
  | 1 | RegularUnits |
  | 2 | PyreHeart |


## RelicEffectMonsterSpellSingleToTeamTargeting

_This class has no documented parameters._



## RelicEffectMonstersAreAllSubtypes

_This class has no documented parameters._



## RelicEffectMoonPhaseAlwaysActive

### Parameters

- `paramInt`: Moon Phase Active

  **Valid values:**

  | Value | Meaning |
  |---:|---|
  | 1 | New |
  | 2 | Full |
  | 4 | None |


## RelicEffectMultiplyAttackLate

### Parameters

- `paramSourceTeam`: Source Team

- `paramFloat`: Multiplier

- `paramBool`: Ignore Champion


## RelicEffectMultiplyMagicPower

### Parameters

- `paramInt`: Power Multiplier


## RelicEffectNoRespiteWaves

_This class has no documented parameters._



## RelicEffectNull

### Parameters

- `paramInt`: Not actually used for anything, just for the substitution text.


## RelicEffectOnSpawnHeroSubstitution

### Parameters

- `paramCharacterSubstitution`: Substitution


## RelicEffectOnlyTooltips

### Parameters

- `paramCharacters`: Tooltip Character


## RelicEffectOverrideCardDraftClassType

### Parameters

- `paramInt`: Replace Type

  **Valid values:**

  | Value | Meaning |
  |---:|---|
  | 1 | MainClass |
  | 2 | SubClass |
  | 4 | NonClass |

- `paramInt2`: Override With Type

  **Valid values:**

  | Value | Meaning |
  |---:|---|
  | 1 | MainClass |
  | 2 | SubClass |
  | 4 | NonClass |


## RelicEffectOverrideCardDraftRarity

### Parameters

- `paramCardRarityType`: Rarity Override^ - The rarity level to force on drafts


## RelicEffectOverridePyreHeart

### Parameters

- `paramCharacters`: Replacement pyre heart


## RelicEffectPayCardCostWithPyreHealth

### Parameters

- `paramInt`: Health for Energy Cost Scale^ - e.g. Scale=3 means if it costs 1 Ember, it takes 3 Pyre Health


## RelicEffectPaySkipCostWithPyreHealth

_This class has no documented parameters._



## RelicEffectPersistMonsterHp

### Parameters

- `paramCharacterSubtype`: Required Subtype


## RelicEffectPreventMonstersDamagingHeroes

_This class has no documented parameters._



## RelicEffectPreventStatusEffectDecay

### Parameters

- `paramSourceTeam`: Target Team

- `paramStatusEffects`: Status Effects


## RelicEffectPurgeCards

### Parameters

- `paramInt`: Num Cards To Purge


## RelicEffectPurgeCardsUntilDeckLimitMet

### Parameters

- `paramInt`: Grant Bonus After Purge Count

- `paramInt2`: Repeat Bonus Count


## RelicEffectPurgeChampion

_This class has no documented parameters._



## RelicEffectPurgeEquipmentExhaustedMonsterCard

_This class has no documented parameters._



## RelicEffectPurgeExhaustedMonsterCard

_This class has no documented parameters._



## RelicEffectPurgeStarterDeck

_This class has no documented parameters._



## RelicEffectPurgeStarterDeckMatchingFilter

### Parameters

- `paramCardFilter`: Cards To Purge

- `paramCardFilterSecondary`: Cards To Purge 2^ - If a card matches either filter, it will be purged


## RelicEffectPurgeToExhaustUpgrade

_This class has no documented parameters._



## RelicEffectPurify

### Parameters

- `paramCardFilter`: Card Mask

- `paramCardUpgradeData`: Card Upgrade


## RelicEffectPyreHeartResurrection

### Parameters

- `paramFloat`: Health Restore Percentage^ - A value between 0 and 1 (0.5 is 50%)


## RelicEffectRandomCardCostOnDraw

### Parameters

- `paramMinInt`: Min Cost

- `paramMaxInt`: Max Cost

- `paramBool`: Special Volatile Gauge Bias^ - If using special Volatile Guage bias, make values 1 and 2 twice as likely as the other numbers


## RelicEffectRandomUpgrade

### Parameters

- `paramInt`: Num Cards

- `paramCardType`: Card Type

- `paramCardUpgradeData`: Card Upgrade


## RelicEffectRandomizeWaveOrder

_This class has no documented parameters._



## RelicEffectRebalanceUnstable

### Parameters

- `paramInt`: Additional Proc Damage Per Stack

- `paramInt2`: Additional Explosion Damage Per Stack

- `paramMinInt`: Growth Rate

- `paramSourceTeam`: Team

- `paramBool`: Require Only One Unit to Have Unstable on Team


## RelicEffectRebalanceValor

### Parameters

- `triggers`: Triggers

- `paramMinInt`: Attack Increase

- `paramMaxInt`: Armor Increase


## RelicEffectRemoveSelf

### Parameters

- `paramInt`: Battle Count


## RelicEffectRemoveSpellUpgradeSlot

_This class has no documented parameters._



## RelicEffectRemoveStatusEffectOnSpawn

### Parameters

- `paramSourceTeam`: Team^ - The status effect is only added to characters that are in this team.

- `paramStatusEffects`: Status Effects^ - Chooses one of these status effects at random.

- `paramCharacterSubtype`: Character Subtype^ - If specified, the status effect is only added to characters of this subtype.

- `paramExcludeCharacterSubtypes`: Exclude Character Subtypes^ - The status effect isn't added to characters with any of these subtypes.

- `paramBool`: Ristrict To Room^ - The status effect is only added to characters that are in the Restricted Room Index room.

- `paramInt`: Ristricted Room Index^ - Room Index 0 is the bottom floor.

- `paramString`: NoCard / OnlyFromCard^ - NoCard = The status effect is only removed from characters that aren't summoned from a card. OnlyFromCard = The status effect is only removed from characters that are summoned from a card.


## RelicEffectRemoveTempTraitFromHandAfterPlay

### Parameters

- `paramCardType`: Card Type

- `paramSourceTeam`: Team

- `traits`: Traits

- `paramBool`: Remove if Card has Non Temp Trait

- `excludedTraits`: Additional Traits that Trigger


## RelicEffectRemoveTempTraitPostDiscard

### Parameters

- `paramCardType`: Card Type

- `paramSourceTeam`: Source Team

- `traits`: Traits


## RelicEffectRemoveUnitUpgradeSlot

_This class has no documented parameters._



## RelicEffectReplaceChampion

### Parameters

- `paramCardPool`: Champion Pool


## RelicEffectRoomMonsterCapacityModifier

### Parameters

- `paramInt`: New Capacity


## RelicEffectScaleStatusApplicationsOnSpawn

### Parameters

- `paramExcludeCharacterSubtypes`: Excluded Subtypes

- `paramFloat`: Scale Multiplier

- `paramBool`: Scale Starting Statuses

- `paramBool2`: Scale Statuses Applied

- `paramBool3`: Only Scale Statuses in List

- `paramStatusEffects`: Statuses to Scale

- `paramMutatorData`: Required Mutator


## RelicEffectSetPyreHealthOnDeparture

### Parameters

- `paramInt`: Health Amount


## RelicEffectShowtime

### Parameters

- `paramInt`: Num Rooms

- `paramCardUpgradeData`: Hidden Train Room


## RelicEffectShuffleUnitsEndOfTurn

_This class has no documented parameters._



## RelicEffectSortDrawPileByDrawOrder

_This class has no documented parameters._



## RelicEffectSpawnMonsterOnTurnStart

### Parameters

- `paramCharacters`: Characters


## RelicEffectSpawnRandomUnitStartOfCombat

### Parameters

- `paramInt`: Room Index

- `paramSourceTeam`: Team^ - Must specify either Heroes or Monsters.

- `paramCardPool`: Monster Card Pool^ - If team is Monsters, chooses a random card from this list. All cards must be monster cards.

- `paramCharacters`: Hero Characters^ - If team is Heroes, chooses a random character from this list.


## RelicEffectSpawnUnitFromDeck

### Parameters

- `paramInt`: Room Index


## RelicEffectSpawnUnitStartOfCombat

### Parameters

- `paramInt`: Room Index

- `paramSourceTeam`: Target Team

- `paramCharacters`: Characters


## RelicEffectSubstituteTreasureUnitOnSpawn

### Parameters

- `paramCharacterSubstitution`: Substitution


## RelicEffectSuppressExhaust

### Parameters

- `paramInt`: % Chance

- `paramCardType`: Card Type


## RelicEffectSuppressHandDiscard

_This class has no documented parameters._



## RelicEffectTowerDamageDealtGoldScaling

### Parameters

- `paramInt`: Gold Per Damage^ - Pyre will add gold divided by this amount to its attack.


## RelicEffectTowerDamageDealtModified

### Parameters

- `paramInt`: Damage Modifier^ - Pyre will add this amount to the damage it's dealing.


## RelicEffectTrainHealOnCardPlay

### Parameters

- `paramInt`: Heal Amount

- `paramCharacterSubtype`: Character Subtype

- `paramCardType`: Card Type


## RelicEffectTrainRoomAttachmentsAlwaysEmbedded

_This class has no documented parameters._



## RelicEffectUnlockTrialSins

_This class has no documented parameters._



## RelicEffectUpgradeCardOnGain

### Parameters

- `paramCardUpgradeData`: Upgrade


## RelicEffectUpgradeCardOnPurchasingUpgrade

### Parameters

- `paramCardUpgradeData`: Upgrade


## RelicEffectUpgradeMatchingCards

### Parameters

- `paramCardUpgradeData`: Card Upgrade

- `paramCardPool`: Card Pool

- `paramBool`: Upgrade New Cards
