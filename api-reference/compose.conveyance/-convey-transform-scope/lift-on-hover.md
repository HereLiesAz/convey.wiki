//[convey](../../../index.md)/[compose.conveyance](../index.md)/[ConveyTransformScope](index.md)/[liftOnHover](lift-on-hover.md)

# liftOnHover

[common]\

@[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)

fun [Modifier](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.html).[liftOnHover](lift-on-hover.md)(elevation: [Dp](https://developer.android.com/reference/kotlin/androidx/compose/ui/unit/Dp.html) = 8.dp, scaleUp: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html) = 1.03f, meaning: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html) = &quot;reveal&quot;): [Modifier](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.html)

Translate upward and increase shadow on pointer hover.

Physical lift communicates that the element is above the surface and can be engaged. This is the digital equivalent of a card rising from a table.

#### Parameters

common

| | |
|---|---|
| elevation | How many dp to translate upward at peak hover. |
| scaleUp | How much to scale up at peak hover. |
| meaning | Grammar entry for the lift animation. |