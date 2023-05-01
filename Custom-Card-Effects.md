# Custom Card Effects

## Overview
So now we dive into our first custom card effect. All CardEffects are subclasses of `CardEffectBase`. CardEffects can be a bit tricky to implement as you now have to worry about the Combat State, whether or not the CardEffect is being played as a preview or for real. The preview system is rather finicky, and you don't want to do anything to break it. Otherwise, that makes for a poorer user experience playing your mod!

I find that the base game's CardEffects cover just about 99.99% of all use cases, but if you are doing something out of the park, then Custom CardEffects become necessary. Again this should be a last resort if none of the existing card effects work for your use case.

Coming soon.