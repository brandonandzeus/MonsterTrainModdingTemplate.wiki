## Documentation
- [Harmony](https://harmony.pardeike.net/articles/intro.html)
- [BepInEx](https://bepinex.github.io/bepinex_docs/master/)
- [MonsterTrainModdingAPI](https://github.com/KittenAqua/MonsterTrainModdingAPI/wiki)

## IDEs
- [Visual Studio](https://visualstudio.microsoft.com/)
- [Rider](https://www.jetbrains.com/rider/)
- [Resharper](https://www.jetbrains.com/resharper/)

Used for writing, creating and debugging your own plugins. Unless you have a JetBrains license or a lot of money, Visual Studio is recommended. If you have a JetBrains license, Rider is recommended over Resharper. Resharper requires an installation of Visual Studio to run.

## Modloader
- [BepInEx](https://github.com/BepInEx/BepInEx/releases)

Used to sideload plugins, API's, patchers and other custom code alongside Monster Train. Needs to be installed to play or write mods. Comes pre-packaged with Harmony, which is used for runtime patching.

## Decompilers
- [dotPeek](https://www.jetbrains.com/decompiler/)
- [dnSpy](https://github.com/0xd4d/dnSpy/releases)
- [ILSpy](https://github.com/icsharpcode/ILSpy/releases)

Allows you to decompile Monster Train's source code into C#. dotPeek is recommended, as dnSpy and ILSpy can have some issues decompiling certain classes that contain a lot of lambdas and/or circular references.

## Libraries
- [MonsterTrainModdingAPI](https://github.com/KittenAqua/MonsterTrainModdingAPI/releases)

An in-development API that will simplify the environment for modding monster train by providing hooks into base game behavior.

## Asset Tools
- [AssetStudio](https://github.com/Perfare/AssetStudio/releases)
- [uTinyRipper](https://github.com/mafaca/UtinyRipper)

Used to extract, browse and export Unity assets from Monster Train.

## Debugging

- [RuntimeUnityEditor](https://github.com/ManlyMarco/RuntimeUnityEditor)

Useful for debugging Monster Train and custom BepInEx plugins while the game is actually running.