# Custom Clans

That's right. It's finally time.

A word of warning: this tutorial is quite long, and it assumes you've gone through all the previous tutorials. We need things to put in the clan-- that's what all the previous tutorials were for. Plus the knowledge gained from them is pretty much essential for understanding what happens here.

## Test Clan

For this tutorial, we will be creating the fantastically named "Test Clan." We're not doing it all in one step this time, though. First we're going to establish the absolute basics, and once that's up and running we'll come back to fill in the details.

First thing we need to do is make some sprites for the clan icon. Or rather, we would need to... if I hadn't already done it! Acquire the clan icon [here](https://i.postimg.cc/G4cXq1gD/testclan-large.png) and the silhouette icon [here.](https://i.postimg.cc/HV0SwLzH/testclan-silhouette.png) There are actually three different clan icon sizes, but the large one alone is sufficient; the game will handle the downsizing for us.

Usually when I post code examples I post the builder alone and let you figure out how you want to organize it, but this time it's important that we set the ID aside.

```
class TestClan
{
    public static readonly string ID = TestPlugin.GUID + "_TestClan";

    public static void BuildAndRegister()
    {
        new ClassDataBuilder
        {
            ClassID = ID,
            Name = "Test Clan",
            Description = "Test Clan Description",
            SubclassDescription = "Test Clan Sub Description",
            CardStyle = ClassCardStyle.Stygian,
            IconAssetPaths = new List<string>
            {
                "assets/testclan-small.png",  //It can be - or _ depending the name of the image you downloaded
                "assets/testclan-large.png",  //It can be - or _ depending the name of the image you downloaded
                "assets/testclan-large.png",  //It can be - or _ depending the name of the image you downloaded
                "assets/testclan-silhouette.png" //It can be - or _ depending the name of the image you downloaded
            },
            UiColor = new Color(0.1f, 0.8f, 0.8f, 1f),
            UiColorDark = new Color(0.05f, 0.5f, 0.5f, 1f),
        }.BuildAndRegister();
    }
}
```

Notice how before the builder, we create a static readonly string ID. As I said, we're setting it aside; we'll want to use it later. Onto the ClassDataBuilder! Let's go through it one line at a time.

- `ClassID`: Like the ID field of every other builder, this must be unique.
- `Name`: Like the name field of every other builder, this sets it for all languages. For localization support see the custom localization tutorial.
- `Description`: Displayed on the clan select screen if you're threatening to select it as your main clan.
- `SubclassDescription`: Displayed on the clan select screen if you're threatening to select it as your allied clan.
- `CardStyle`: Choose who you want your clan's cards to look like. We'll change this later, but for now let's just make our cards look like Stygian.
- `IconAssetPaths`: Always a list of size four. In order: small icon, medium icon, large icon, silhouette icon. Like I said, for this example  we're only using the large and silhouette icons.
- `UiColor` and `UiColorDark`: Used in a few places to highlight certain UI elements with a clan-specific flair.

And that's it! Clans sure are easy, right? So let's just boot up the game, start a run, and CRASH. Unfortunately clans require a bit more than just this to work. Let's move onto the next step.

## Test Clan Banner

If your clan has no associated banner, it will crash as soon as you click the play button, so we need to add one. That means more art assets! Prepare your eyes for the most hideous banner you'll hopefully ever see:

[Disabled sprite](https://i.postimg.cc/VNhS9PG0/Test-Clan-Banner-Disabled.png)  
[Disabled + Visited](https://i.postimg.cc/xTPcxzp2/Test-Clan-Banner-Visited-Disabled.png)  
[Enabled](https://i.postimg.cc/ZRyWVs27/Test-Clan-Banner-Enabled.png)  
[Frozen](https://i.postimg.cc/GhR4xQQK/Test-Clan-Banner-Frozen.png)  
[Glow](https://i.postimg.cc/MH7v8MW1/Test-Clan-Banner-Glow.png)  
[Minimap](https://i.postimg.cc/prbp7Yt2/Test-Clan-Banner-Minimap.png)

First we'll make a card pool for our banner:

```
CardPool cardPool = UnityEngine.ScriptableObject.CreateInstance<CardPool>();
var cardDataList = (Malee.ReorderableArray<CardData>)AccessTools.Field(typeof(CardPool), "cardDataList").GetValue(cardPool);
cardDataList.Add(CustomCardManager.GetCardDataByID(BlueEyesWhiteDragon.ID));
cardDataList.Add(CustomCardManager.GetCardDataByID(DragonCostume.ID));
```

You can add any number of cards to this `cardDataList`, and they'll get added to the pool for your banner. 

A banner is an example of a Reward Node. Reward Nodes hold RewardData, which in this case will be the "pick a unit from this pool" reward.

```
new RewardNodeDataBuilder()
{
    RewardNodeID = ID,
    MapNodePoolIDs = new List<string> 
    {
        VanillaMapNodePoolIDs.RandomChosenMainClassUnit,
        VanillaMapNodePoolIDs.RandomChosenSubClassUnit
    },
    Name = "Test Clan Banner",
    Description = "Offers units from the illustrious Test Clan",
    RequiredClass = CustomClassManager.GetClassDataByID(TestClan.ID),
    FrozenSpritePath = "assets/TestClanBanner_Frozen.png",
    EnabledSpritePath = "assets/TestClanBanner_Enabled.png",
    DisabledSpritePath = "assets/TestClanBanner_Disabled.png",
    DisabledVisitedSpritePath = "assets/TestClanBanner_Disabled_Visited.png",
    GlowSpritePath = "assets/TestClanBanner_Glow.png",
    MapIconPath = "assets/TestClanBanner_Enabled.png",
    MinimapIconPath = "assets/TestClanBanner_Minimap.png",
    SkipCheckInBattleMode = true,
    OverrideTooltipTitleBody = false,
    NodeSelectedSfxCue = "Node_Banner",
    RewardBuilders = new List<IRewardDataBuilder>
    {
        new DraftRewardDataBuilder()
        {
            DraftRewardID = RewardID,
            _RewardSpritePath = "assets/TestClanBanner_Enabled.png",
            _RewardTitleKey = "Test Clan Banner",
            _RewardDescriptionKey = "Choose a card!",
            Costs = new int[] { 100 },
            _IsServiceMerchantReward = false,
            DraftPool = cardPool,
            ClassType = (RunState.ClassType)7,
            DraftOptionsCount = 2,
            RarityFloorOverride = CollectableRarity.Uncommon
        }
    }
}.BuildAndRegister();
```

Skipping the obvious fields this time, since there are a lot of them.

- `MapNodePoolIDs`: The game pulls reward nodes from node pools. In actuality how it works is slightly different, but from our perspective it's easiest to think of it like that. These pools hold all the game's banners, and when the game goes to pick one, it chooses the one matching the current clan. If you were to register multiple banners for a single clan, they'd both be able to show up at these banner nodes.
- `RequiredClass`: Remember how I made a big deal out of us setting aside `TestClan.ID` earlier? This is only the first of many times we'll use it.
- `___SpritePath`: Banners have a ton of sprites to fill in. Frozen is for banners in future zones, enabled is for banners in your current zone, disabled is for when you choose the other path (at that point you can no longer choose it), and DisabledVisited is after you pick a unit from it. The glow's the highlight you get for hovering over it, the map icon is for the main map and the minimap icon is for the minimap.
- `SkipCheckInBattleMode`: When you click to start a battle, if you haven't yet visited this node, the game will bother you with a "hey you haven't visited here yet" alert. If this is set to true, it won't display that in Hell Rush. If you're not sure what to put, just know that for banners, this should be true. There's also a `SkipCheckIfFullHealth`, but since we want it to be false and it defaults to false we left it off here.
- For the other (non-textual) fields, what we set is the same across all banners.

Surely now we'll be able to start a run with our new clan, right? WRONG. Of course not. We don't have a champion yet!

## Test Clan Champion

For this tutorial we're going to create the minimum champion necessary to get us into a run. We'll flesh out its abilities more in the next one.

Champions are just monster cards with a few extra whistles. As far as art assets go, we need [card art](https://i.postimg.cc/Y9q57jQT/kaqua.png), [character art](https://i.postimg.cc/KcVs40n9/kaqua-character.png), and [a champion icon.](https://i.postimg.cc/NMJWjY4F/kaqua-icon.png) We're going to create this in two steps. First, the CharacterData:

```
var championCharacterBuilder = new CharacterDataBuilder
{
    CharacterID = CharID,
    Name = "K.Aqua",
    Size = 1,
    Health = 10,
    AttackDamage = 5,
    AssetPath = "assets/kaqua_character.png"
};
```

Like I said, as simple as we can make it. Notice how we aren't calling `BuildAndRegister()` on it. No harm if you do, but that'll happen implicitly when we build the next step, so no point in repeating work. Next let's do the card part of it. For champions, we use a special `ChampionCardDataBuilder`:

```
new ChampionCardDataBuilder()
{
    Champion = championCharacterBuilder,
    ChampionIconPath = "assets/kaqua.png",
    StarterCardData = CustomCardManager.GetCardDataByID(VanillaCardIDs.Torch),
    CardID = ID,
    Name = "K.Aqua",
    ClanID = TestClan.ID,
    AssetPath = "assets/kaqua.png"
}.BuildAndRegister();
```

A few things to point out here.

- `Champion`: This is a *builder,* not a full character. Specifically it's the CharacterDataBuilder for your champion's character which we just made two minutes ago.
- `ChampionIconPath`: Regular CardDataBuilders didn't have this field! Like all other asset paths, it's relative to your plugin dll.
- `StarterCardData`: The name says it all. Fun fact: as you can see in this example, the card doesn't need to be marked with a starter card rarity, and the clan doesn't matter.
- You may notice the omission of several fields. "Why, this is much simpler than Blue-Eyes White Dragon was!", you may exclaim. Because champion cards are guaranteed to be monster cards, the ChampionCardDataBuilder can handle the obvious parts for us. This is all that's needed to put our champion in the game.

This time, if you build, boot up the game, and start a run, you'll actually make it in! Don't visit any champ upgrade stations, though. We didn't give our champion any upgrade paths so it'll break the game. Again, we'll fill in that stuff next tutorial.

## Filling our clan with content

The clan's looking a tad empty right now. For our last act, we will go through the following pieces of content from past tutorials and change their clan ID to `TestClan.ID`:

- Not Horn Break
- Give Everyone Armor
- Play Other Cards
- Blue-Eyes White Dragon
- Dragon Costume
- Wimp-cicle

It's not nearly enough to fill out a clan, but we should get some options for card rewards now. One small gotcha: make sure to register the clan *before* any of these things. Can't have them relying on an ID that doesn't exist yet! At this point my plugin's `Initialize()` method looks like this:

```
public void Initialize()
{
    TestClan.BuildAndRegister();
    TestClanChampion.BuildAndRegister();
    ModifyFrozenLance.Modify();
    NotHornBreak.BuildAndRegister();
    GiveEveryoneArmor.BuildAndRegister();
    PlayOtherCards.BuildAndRegister();
    SubtypeDragon.BuildAndRegister();
    BlueEyesWhiteDragon.BuildAndRegister();
    DragonCostume.BuildAndRegister();
    AppleMorsel.BuildAndRegister();
    Wimpcicle.BuildAndRegister();
    TestClanBanner.BuildAndRegister();
}
```

There's a lot more to do with clans, but that's better saved for a future tutorial. The next one will discuss making our champion do things!

Next: [Fleshing Out a Champion](https://github.com/KittenAqua/TrainworksModdingTools/wiki/Fleshing-Out-a-Champion)