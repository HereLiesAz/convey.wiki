//[convey](../../index.md)/[compose.conveyance.foundation](index.md)/[ConveyDesign](-convey-design.md)

# ConveyDesign

[common]\

@[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)

fun [ConveyDesign](-convey-design.md)(lines: [List](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.collections/-list/index.html)&lt;[ConveyDesignLine](-convey-design-line/index.md)&gt;, fullWidthSp: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html), modifier: [Modifier](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.html) = Modifier, color: [Color](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Color.html) = ConveyColor.OnSurface, baseSizeSp: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html) = ConveyDesignSolver.DEFAULT_BASE_SIZE_SP, ratio: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html) = ConveyDesignSolver.DEFAULT_RATIO, measure: [ConveyDesignMeasure](-convey-design-measure/index.md) = rememberConveyDesignMeasure())

Renders a [ConveyDesign](-convey-design.md) block. See this file's top-level doc comment for what `fullWidthSp` means today and what it should become once real glyph-metric measurement is wired in.