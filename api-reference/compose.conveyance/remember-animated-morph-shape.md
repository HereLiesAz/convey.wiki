//[convey](../../index.md)/[compose.conveyance](index.md)/[rememberAnimatedMorphShape](remember-animated-morph-shape.md)

# rememberAnimatedMorphShape

[common]\

@[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)

fun [rememberAnimatedMorphShape](remember-animated-morph-shape.md)(targetShape: [Shape](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Shape.html), spec: [AnimationSpec](https://developer.android.com/reference/kotlin/androidx/compose/animation/core/AnimationSpec.html)&lt;[Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html)&gt; = LocalConveyGrammar.current[&quot;morph&quot;]): [Shape](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Shape.html)

A shape that interpolates between two [Shape](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Shape.html) instances via a progress float.

This is the low-level primitive. [ConveyMorph](-convey-morph.md) uses this internally. Use directly when you need explicit control over morph progress — for instance, when the morph is driven by a gesture rather than a state toggle.

#### Parameters

common

| | |
|---|---|
| progress | 0f = fully fromShape, 1f = fully toShape |