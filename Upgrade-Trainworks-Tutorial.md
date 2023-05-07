# Switching from Trainworks V1 to Trainworks V2.

If you already have code written for Trainworks prior to May 2023 or already have a mod written for Monster Train using Trainworks Modding Tools this page is for you. There have been a number of improvements (speed and design wise) and bug fixes to the modding framework; however, switching isn't so simple. The upgrade is opt-in, meaning you will have to switch the following using statements in your code to use the newer Builders.

```
using Trainworks.Builders > using Trainworks.BuildersV2
using Trainworks.Constants > using Trainworks.ConstantsV2
```

However, API changes will break existing code, hence the newer namespaces. Most of the changes are to keep the framework consistent or prevent logic errors in code. Some Builders may require a unique ID where it did not previously. Here I will attempt to list all of the incompatible changes or renamed properties or inform of new properties to make the code more concise. **Bolded** changes are potentially breaking API changes.

## CardDataBuilder

* **Removed Property `LinkedClass`** Use `ClanID` instead. Having both was a confusing interface to indicate whether or not the card was clanless.
* **Removed functions `SetClan`** (Use `ClanID` property instead) **and `AddToCardPool`** (use `CardPoolIDs` property instead).**
* Added `InitialKeyboardTarget` and `RequireDLC`
* New property `StartingUpgradeBuilders` which is a convenience builder for `StartingUpgrades`

## CardEffectDataBuilder

* **Property `EffectStateName` is no longer settable.** Use Property `EffectStateType` instead. This is to prevent bugs like [this](https://github.com/KittenAqua/TrainworksModdingTools/issues/134) from occurring. The framework will now compute the appropriate class name from the Type info passed in. (Essentially, Vanilla Effects will output the class name, and Custom Effects will output the fully qualified class name with assembly info).
* **Property `ParamStatusEffects` is no longer an Array.** It is now a List. Setting the parameter is now less typing.
    <br>That is, instead of 
    ```
    ParamStatusEffects = new StatusEffectStackData[] {
       new StatusEffectStackData {...}
    }
    ```
    The code is now
    ```
    ParamStatusEffects = {
        new StatusEffectStackData {...}
    }
    ```
* **Property `AdditionalTooltips` is no longer an Array**, It too is now a list.
* **Property `ParamSubtype` now defaults to SubtypeData_None.** This was actually a required Param for many CardEffects to work and can not default to null or empty string.
* **Property `TargetCharacterSubtype` also defaults to SubtypeData_None.** for the same reasons above.
* **Removed function `AddStatusEffect`** You can simply append the status effect to the end of the list.
* New Property `ParamCardUpgradeDataBuilder` Convenience builder for `ParamCardUpgradeData`. If this is set, then it overrides the value of `ParamCardUpgradeData`
* New Property `ParamCharacterDataBuilder` for the same reasons as above.
* Added Property `ParamAdditionalCharacterData`, `ParamCharacterDataPool`, `ParamCharacterDataPoolBuilder`.

## CardPoolDataBuilder

* No changes

## CardTraitDataBuilder

* **Property `TraitStateName` is no longer settable.** Use `TraitStateType` instead, See: `EffectStateName` in `CardEffectDataBuilder` for details why.
* **Property `ParamStatusEffects` is a list now. See `CardEffectDataBuilder` for the reason.
* **Fixed Bug** CardTraits previously had their `ParamCardData` set to the `CardData` of where the trait was applied. This is a bug in Trainworks V1 that prevents Custom Cards with Traits that do something with `ParamCardData` not to work as expected.
* **Property `ParamSubtype` defaults to SubtypesData_None.**
* **Property `ParamTeamType` defaults to Team.Type.Heroes.**
* **Property `ParamFloat` defaults to 1f.**
* Added property `ParamCardUpgradeData` and convenience builder `ParamCardUpgradeDataBuilder`.
* Added property `TraitIsRemovable`.
* Added property `StackMode`.

## CardTriggerEffectDataBuilder
* **New required Property `TriggerID`.** This must be set to ensure unique localization keys are generated. If this is not set, an exception will be thrown. This is to prevent bugs [like this](https://github.com/KittenAqua/TrainworksModdingTools/issues/129) from happening.
* Added convenience static function `MakeCardTrigger`.

## CardUpgradeDataBuilder
* **New required Property `UpgradeID`.**. Previously `UpgradeTitle` was required; it no longer is since that property is not always required.
* **Renamed `UpgradeIconPath` to `AssetPath`. This keeps consistency with other Builders.
* Added new properties `IsUnique`, `LickedPactDuplicateRarity`, `SourceSynthesisUnit`, and `IsUnitSynthesisUpgrade` 

## CardUpgradeMaskDataBuilder
* **New required Property `CardUpgradeMaskID`.** Not a hard requirement to set this, but technically the object should have a name.

## ChampionCardDataBuilder
* **Property `StarterCardData` renamed to `StarterCardID`.** This is to keep properties across builders consistent.

## CharacterDataBuilder
* **Property `StartingStatusEffects` is now a list.**
* Added Property CharacterChatterDataBuilder.
* Added new properties `BlockVisualSizeIncrease`, `BypassPactCrystalsUpgradeDataList`, `PactCrystalsRequiredCount`, `PactCrystalsVariantData`, `RemoveTriggersOnRelentlessChange`, `ValidBossAttackPhase`,

## CharacterChatterDataBuilder
* **NEW**

## CharacterTriggerDataBuilder
* **New required Property `TriggerID`.** This must be set to ensure unique localization keys are generated. If this is not set, an exception will be thrown. This is to prevent bugs [like this](https://github.com/KittenAqua/TrainworksModdingTools/issues/129) from happening.

## ClassDataBuilder
* **Removed Properties `MainClassStartingCards` and SubClassStartingCards`**. These are unused in the Builder and in the Monster Train source code.
* Added new properties `CorruptionEnabled`, `StarterCardUpgrade`, `StarterCardUpgradeBuilder`, `RandomDraftEnhancerPool`, `RandomDraftEnhancerPoolBuilder`, 
