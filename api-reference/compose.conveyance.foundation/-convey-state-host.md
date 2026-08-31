//[convey](../../index.md)/[compose.conveyance.foundation](index.md)/[ConveyStateHost](-convey-state-host.md)

# ConveyStateHost

[common]\

@[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)

fun &lt;[S](-convey-state-host.md) : [Any](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-any/index.html)&gt; [ConveyStateHost](-convey-state-host.md)(state: [S](-convey-state-host.md), targetShape: [Shape](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Shape.html) = ConveyShape.Medium, targetColor: [Color](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Color.html) = Color.Unspecified, targetContentColor: [Color](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Color.html) = Color.Unspecified, targetWidth: [Dp](https://developer.android.com/reference/kotlin/androidx/compose/ui/unit/Dp.html)? = null, targetHeight: [Dp](https://developer.android.com/reference/kotlin/androidx/compose/ui/unit/Dp.html)? = null, grammar: [ConveyGrammar](../compose.conveyance/-convey-grammar/index.md) = LocalConveyGrammar.current, modifier: [Modifier](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.html) = Modifier, content: @[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)[ConveyStateScope](-convey-state-scope/index.md).(state: [S](-convey-state-host.md)) -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html))

A single element that is multiple things over time.

This is the central primitive of Resourceful Minimalism: &quot;One element should transition through multiple states rather than using three separate components.&quot;

[ConveyStateHost](-convey-state-host.md) is not AnimatedContent. AnimatedContent swaps content. [ConveyStateHost](-convey-state-host.md) is one persistent entity that BECOMES different things. The user never sees a new element appear — they see the same element transform. That transformation communicates the relationship between states.

States are declared upfront as an enum. The host manages transitions between them. Each transition is a morph: shape changes, size changes, color changes, content changes — all driven by the grammar's &quot;morph&quot; meaning unless explicitly overridden.

The canonical example: a submit button.

```kotlin
enum class SubmitState { Idle, Loading, Success, Error }

ConveyStateHost(
    state = submitState,
    grammar = grammar,
) { state, scope ->
    when (state) {
        SubmitState.Idle -> scope.IdleButton(onClick = { submit() })
        SubmitState.Loading -> scope.Spinner()
        SubmitState.Success -> scope.Checkmark()
        SubmitState.Error -> scope.ErrorPulse()
    }
}
```

The button does not disappear when loading starts. THE BUTTON BECOMES THE SPINNER. The spinner does not disappear when success happens. THE SPINNER BECOMES THE CHECKMARK. The user's eye follows a single object through its journey. That is Conveyance.

#### Parameters

common

| | |
|---|---|
| state | The current state. Changes trigger morphs. |
| targetShape | Shape to morph toward. Can change with state. |
| targetColor | Background color to morph toward. |
| targetWidth | Width to morph toward. Null means wrap content. |
| targetHeight | Height to morph toward. Null means wrap content. |
| grammar | Motion vocabulary. Uses &quot;morph&quot; meaning for shape/color/size transitions. |
| content | Content for the current state, provided with a [ConveyStateScope](-convey-state-scope/index.md). |