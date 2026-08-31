//[convey](../../../index.md)/[compose.conveyance](../index.md)/[ConveyTransformScope](index.md)

# ConveyTransformScope

[common]\
@[Stable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Stable.html)

class [ConveyTransformScope](index.md)(grammar: [ConveyGrammar](../-convey-grammar/index.md))

## Constructors

| | |
|---|---|
| [ConveyTransformScope](-convey-transform-scope.md) | [common]<br>constructor(grammar: [ConveyGrammar](../-convey-grammar/index.md)) |

## Functions

| Name | Summary |
|---|---|
| [liftOnHover](lift-on-hover.md) | [common]<br>@[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)<br>fun [Modifier](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.html).[liftOnHover](lift-on-hover.md)(elevation: [Dp](https://developer.android.com/reference/kotlin/androidx/compose/ui/unit/Dp.html) = 8.dp, scaleUp: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html) = 1.03f, meaning: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html) = &quot;reveal&quot;): [Modifier](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.html)<br>Translate upward and increase shadow on pointer hover. |
| [rotateOnHover](rotate-on-hover.md) | [common]<br>@[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)<br>fun [Modifier](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.html).[rotateOnHover](rotate-on-hover.md)(degrees: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html) = 8.0f, meaning: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html) = &quot;reveal&quot;): [Modifier](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.html)<br>Rotate by [degrees](rotate-on-hover.md) when the pointer enters. |
| [scaleIn](scale-in.md) | [common]<br>@[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)<br>fun [Modifier](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.html).[scaleIn](scale-in.md)(initialScale: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html) = 0.85f, initialAlpha: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html) = 0.0f, meaning: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html) = &quot;reveal&quot;): [Modifier](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.html)<br>Scale and fade in from [initialScale](scale-in.md) to 1f on first composition. |
| [scaleOnPress](scale-on-press.md) | [common]<br>@[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)<br>fun [Modifier](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.html).[scaleOnPress](scale-on-press.md)(pressedScale: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html) = 0.94f, recoveryMeaning: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html) = &quot;confirm&quot;): [Modifier](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.html)<br>Scale down on press, recover with spring on release. |
| [slideIn](slide-in.md) | [common]<br>@[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)<br>fun [Modifier](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.html).[slideIn](slide-in.md)(offsetDp: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html) = 32.0f, horizontal: [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html) = false, meaning: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html) = &quot;navigate&quot;): [Modifier](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.html)<br>Translate in from [offsetDp](slide-in.md) on the specified axis. |