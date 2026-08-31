//[convey](../../../index.md)/[compose.conveyance](../index.md)/[ConveyTransformScope](index.md)/[slideIn](slide-in.md)

# slideIn

[common]\

@[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)

fun [Modifier](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.html).[slideIn](slide-in.md)(offsetDp: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html) = 32.0f, horizontal: [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html) = false, meaning: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html) = &quot;navigate&quot;): [Modifier](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.html)

Translate in from [offsetDp](slide-in.md) on the specified axis.

Content that slides in carries spatial information: it came from somewhere. &quot;Navigate&quot; transitions use this — the new screen slides in from the direction of the navigation hierarchy.

#### Parameters

common

| | |
|---|---|
| offsetDp | Starting translation. Positive = from right (horizontal) or bottom (vertical). |
| horizontal | If true, translates along X. If false, along Y. |
| meaning | Grammar entry. Should be &quot;navigate&quot; for navigation transitions. |