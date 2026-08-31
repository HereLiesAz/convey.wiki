//[convey](../../../index.md)/[compose.conveyance](../index.md)/[ConveyTransformScope](index.md)/[rotateOnHover](rotate-on-hover.md)

# rotateOnHover

[common]\

@[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)

fun [Modifier](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.html).[rotateOnHover](rotate-on-hover.md)(degrees: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html) = 8.0f, meaning: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html) = &quot;reveal&quot;): [Modifier](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.html)

Rotate by [degrees](rotate-on-hover.md) when the pointer enters.

Useful for icon buttons, directional indicators, and decorative accents that should respond to proximity. The rotation implies directionality or liveliness.

#### Parameters

common

| | |
|---|---|
| degrees | Rotation at peak hover. Positive = clockwise. |
| meaning | Grammar entry for the rotation animation. |