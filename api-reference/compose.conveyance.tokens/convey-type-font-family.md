//[convey](../../index.md)/[compose.conveyance.tokens](index.md)/[conveyTypeFontFamily](convey-type-font-family.md)

# conveyTypeFontFamily

[common]\

@[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)

fun [conveyTypeFontFamily](convey-type-font-family.md)(variation: [ConveyTypeVariation](-convey-type-variation/index.md) = ConveyTypePreset.Regular): [FontFamily](https://developer.android.com/reference/kotlin/androidx/compose/ui/text/font/FontFamily.html)

Loads Azrienoch baked to `variation`'s exact axis point, as a [FontFamily](https://developer.android.com/reference/kotlin/androidx/compose/ui/text/font/FontFamily.html) ready for `TextStyle(fontFamily = ...)`. `wght` is expressed via [FontVariation.weight](https://developer.android.com/reference/kotlin/androidx/compose/ui/text/font/FontVariation.html#weight) (an [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html), per that API's own contract) and `wdth` via [FontVariation.width](https://developer.android.com/reference/kotlin/androidx/compose/ui/text/font/FontVariation.html#width) ([Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html)); `SERF`/`GRAD` have no standard Compose accessor, so they go through [FontVariation.Setting](https://developer.android.com/reference/kotlin/androidx/compose/ui/text/font/FontVariation.Setting.html)'s raw four-character-tag form. See [ConveyType](-convey-type/index.md)'s own doc comment for why this bakes a point rather than exposing a live continuous setting, and for the real per-platform caveat on `SERF`/`GRAD`.