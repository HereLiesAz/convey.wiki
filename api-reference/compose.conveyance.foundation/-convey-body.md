//[convey](../../index.md)/[compose.conveyance.foundation](index.md)/[ConveyBody](-convey-body.md)

# ConveyBody

[common]\

@[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)

fun [ConveyBody](-convey-body.md)(lines: [List](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.collections/-list/index.html)&lt;[ConveyBodyLine](-convey-body-line/index.md)&gt;, modifier: [Modifier](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.html) = Modifier, color: [Color](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Color.html) = ConveyColor.OnSurface, baseSizeSp: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html) = 16.0f, parallaxDistance: [Dp](https://developer.android.com/reference/kotlin/androidx/compose/ui/unit/Dp.html) = 48.dp, entranceZoneFraction: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html) = ConveyScrollParallax.DEFAULT_ENTRANCE_ZONE_FRACTION)

Renders a `CONVEY BODY` block: a self-scrolling column of [ConveyBodyLine](-convey-body-line/index.md)s, each classified word-by-word and each line entering per §12.5 as it scrolls into view.