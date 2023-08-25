# Modifying an Existing Card

Surprisingly, modifying existing content is actually *more difficult* than adding new content, but understanding how it works will make it easier to add your own cards later on.

First, a quick primer: Monster Train has two classes, `CardData` and `CardState`. Think of CardData as the template (a Class) for the card and CardState as the instance. There can be many CardStates (you can have five Frozen Lances in your deck), but each card will only ever have *one* CardData. We want to modify the Data for Frozen Lance so that we can apply only one change, and all Frozen Lance cards that are ever created will parrot it. Most types in the Monster Train codebase follow this Data/State convention, so be sure to make note of this.

Create a new method named `ModifyFrozenLance()`, and call it from your plugin's `Initialize()` method.

```
private void ModifyFrozenLance()
{
}
```

## Getting the CardData

The first thing we need to do is find the FrozenLance CardData. Add a new using statement for `TrainworksModdingTools.Managers`. Instead of using Harmony to fetch it, we'll make the framework do it.

First, we need to get Frozen Lance's ID. You could find this in-game or via AssetStudio, but the framework defines a number of constants for us, so we'll use those instead. Add another using statement for `TrainworksModdingTools.ConstantsV2`.

To get the ID:
`string frozenLanceID = VanillaCardIDs.FrozenLance;`

Then to get the card data:
`var frozenLanceData = CustomCardManager.GetCardDataByID(frozenLanceID);`

Now that we have Frozen Lance's CardData, let's make some adjustments.

By far the most annoying thing about modifying existing cards is how just about every field is private. Ordinarily, this means you'd need to use Reflection to access them, but Harmony provides two much more convenient ways: AccessTools and Traverse. AccessTools is (slightly) faster and Traverse is easier, so use Traverse when speed isn't a concern. In this example, this code is run exactly once on startup, so we don't mind the (very) minor performance hit.

With that out of the way, let's talk about goals. We want to do three things:

- Add Piercing to Frozen Lance
- Change its damage to 12
- Make it apply 327 Frostbite on hit

Let's get started.

## Adding Piercing

Piercing is what's known as a CardTrait. CardTraits modify the behavior of a Card. Some examples of CardTraits are Offering, Consume, Infused, Holdover, and Permafrost. Piercing, in particular, is a very easy CardTrait to add since the data for this particular CardTrait doesn't use any of the fields from the `CardTraitData` class. All we need to do is create a new `CardTraitData`, set its `traitStateName` field via a call to `Setup` for the Piercing CardTrait, and add it to Frozen Lance's CardTraits list. The associated CardTrait type name for Piercing is `CardTraitIgnoreArmor`. You can look this class up in your C# decompiler, but it isn't interesting.

```
var piercingTrait = new CardTraitData();
piercingTrait.Setup("CardTraitIgnoreArmor");
frozenLanceData.GetTraits().Add(piercingTrait);
```

As mentioned above, Piercing is nice because adding this particular trait doesn't require reflection. Other traits can be a bit tougher, but they will be plenty doable once we cover the basics of using Harmony to set private fields.

## Modifying damage

Modifying damage is a bit more involved.  First, we need to reach into Frozen Lance and get its damage effect. This requires us to know how Frozen Lance is set up. To help with this, we're going to look up Frozen Lance's data in AssetStudio.

Sometimes the game assets don't match the card's actual name. We need to know Frozen Lance's asset name. Go back to where we got `frozenLanceID` and hover over `VanillaCardIDs.FrozenLance`. Visual Studio should tell us that the asset name is, in fact, `StarterIceSpear`. Remember that you can either mouse over the constant to find the Asset Name or look it up inside Visual Studio. Now, let's search for `StarterIceSpear` in AssetStudio.

Click it. Make sure to select the Managed folder at the prompt, and you should see Frozen Lance's card data on the right side. We're particularly interested in the CardEffects. We see that the first effect in the list is the damaging effect and the amount of damage dealt is determined by the `paramInt` field. Now we can write the rest.

First, get the `CardEffect`:

`CardEffectData frozenLanceDamageEffect = frozenLanceData.GetEffects()[0];`

Unfortunately, `paramInt` is a private field, like just about everything in Monster Train. It has a getter but no setter, so to change it, we need to use Reflection. As discussed before, we'll be using Harmony's Traverse.

`Traverse.Create(frozenLanceDamageEffect).Field("paramInt").SetValue(12);`

Now Frozen Lance deals 12 damage. You'll note that the card text has already been updated to match, as it did with Piercing.

## Adding Frostbite

Adding status effects to existing cards is a bit more challenging, so this is going to get quite involved. Buckle in.

First, we need to create the `CardEffectData` that'll add the Frostbite. You can find this CardEffect by searching another Frostbite card in AssetStudio, but I'll spare you the trouble and tell you that it's a `CardEffectAddStatusEffect` effect. Cards' effects are expressed with a `CardEffectData` object specifying the effect and its parameters.

To save some trouble with using reflection to create the data we want, the framework have various Builder classes for each GameData object present in the game. `CardEffectData` can be created with a `CardEffectDataBuilder`. These Builder classes are designed to easily create the GameData object and ensure all required fields are set to prevent errors.

Note that the above example with adding Piercing to Frozen Lance could have also been done with a Builder, specifically `CardTraitDataBuilder`.

```
CardEffectData frostbiteEffect = new CardEffectDataBuilder
{
    EffectStateType = typeof(CardEffectAddStatusEffect),
    TargetMode = TargetMode.LastTargetedCharacters,
    TargetTeamType = Team.Type.Heroes,
    ParamStatusEffects =
    {
        new StatusEffectStackData {statusId = VanillaStatusEffectIDs.Frostbite, count = 327 },
    }
}.Build();
```

This is a lot to take in, so an explanation of what's going on.

1. `EffectStateType` specifies the CardEffect class that gets instantiated. In this case, the effect we want is `CardEffectAddStatusEffect`, so we use the typeof operator to get that for us.
2. `TargetMode` specifies what the CardEffect is going to target. Again, you can find this in AssetStudio. We want to target the last targeted character.
3. `TargetTeamType` specifies which team to target. Heroes, Monsters, or Both. We want to target Heroes. This, combined with `TargetMode` will specify the last targeted hero. Note that Heroes here means the Enemies and Monsters mean our units.
4. `ParamStatusEffects` specifies status effect parameters to the card effect. In this case, `CardEffectAddStatusEffect` determines what status effects to add through `ParamStatusEffects`. `ParamStatusEffects` wants a list of `StatusEffectStackData`, so we create a list with one item specifying Frostbite and 327 stacks of it.

Last but not least, we need to add this entire effect to the Frozen Lance CardData's effects list:

`frozenLanceData.GetEffects().Add(frostbiteEffect);`

If you boot up the game, you'll notice that Frozen Lance pierces, deals 12 damage, and inflicts 327 frostbite. But, strangely enough, the frostbite isn't in the description. Descriptions are explained more in the custom localization tutorial, but the short version:

- Traits add themselves to card text.
- Effects do not; they are displayed as part of the card's description, which is stored in the game assets.
- To modify the card's description, we would have to either write a Harmony patch or replace it entirely. In the [custom localization tutorial](Adding-Custom-Localization), we will replace it entirely.

## Wrapping up
So now you should have all of the information needed to modify existing cards and if you wish to just modify cards in your mod, this should be sufficient. However, it is still recommended to continue as with the next few tutorials; we will cover other parts of cards, clans, units, and relics and how the framework can help build those for you without Reflection.

A few on-your-own exercises.
1. How would you add Permafrost instead of Piercing to Frozen Lance instead? Hint: There are a few Stygian Guard cards with this Trait.
2. How would you modify Frozen Lance to Attack the front-friendly (Monster) unit instead? Or How would you change the card to attack the Back Enemy (Hero) unit instead?
3. Harder! How would you add Holdover to the Card `Spreading Spores`?
4. Harder! How would you modify `Frozen Lance` to also heal the front-friendly Monster unit for 20 health?

Next: [Custom Spell Cards](Custom-Spell-Cards)
