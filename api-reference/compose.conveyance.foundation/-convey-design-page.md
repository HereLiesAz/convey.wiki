//[convey](../../index.md)/[compose.conveyance.foundation](index.md)/[ConveyDesignPage](-convey-design-page.md)

# ConveyDesignPage

[common]\

@[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)

fun [ConveyDesignPage](-convey-design-page.md)(blocks: [List](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.collections/-list/index.html)&lt;[List](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.collections/-list/index.html)&lt;[ConveyDesignLine](-convey-design-line/index.md)&gt;&gt;, fullWidthSp: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html), modifier: [Modifier](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.html) = Modifier, color: [Color](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Color.html) = ConveyColor.OnSurface, baseSizeSp: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html) = ConveyDesignSolver.DEFAULT_BASE_SIZE_SP, ratio: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html) = ConveyDesignSolver.DEFAULT_RATIO, blockSpacing: [Dp](https://developer.android.com/reference/kotlin/androidx/compose/ui/unit/Dp.html) = 24.dp, measure: [ConveyDesignMeasure](-convey-design-measure/index.md) = rememberConveyDesignMeasure())

Renders multiple [ConveyDesign](-convey-design.md) blocks as one page/screen, solved together per §11.7 — see [ConveyDesignSolver.solvePage](-convey-design-solver/solve-page.md).