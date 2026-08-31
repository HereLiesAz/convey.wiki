//[convey](../../index.md)/[compose.conveyance.foundation](index.md)/[ConveySwitch](-convey-switch.md)

# ConveySwitch

[common]\

@[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)

fun [ConveySwitch](-convey-switch.md)(checked: [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html), onCheckedChange: ([Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html)) -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html), modifier: [Modifier](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.html) = Modifier, trackWidth: [Dp](https://developer.android.com/reference/kotlin/androidx/compose/ui/unit/Dp.html) = 52.dp, trackHeight: [Dp](https://developer.android.com/reference/kotlin/androidx/compose/ui/unit/Dp.html) = 32.dp, thumbSize: [Dp](https://developer.android.com/reference/kotlin/androidx/compose/ui/unit/Dp.html) = 24.dp, grammar: [ConveyGrammar](../compose.conveyance/-convey-grammar/index.md) = LocalConveyGrammar.current, affordance: [ConveyAffordance](../compose.conveyance/-convey-affordance/index.md) = ConveyAffordance.PressHint(scale = 0.9f))

A toggle. The thumb is one persistent element that slides between positions and morphs color — it is never replaced with a different drawable for on vs. off, the same &quot;one element is one thing across all its states&quot; principle as [ConveyStateHost](-convey-state-host.md).

```kotlin
var enabled by remember { mutableStateOf(false) }
ConveySwitch(checked = enabled, onCheckedChange = { enabled = it })
```

#### Parameters

common

| | |
|---|---|
| affordance | Self-teaching hint shown on first appearance — see [ConveyAffordance](../compose.conveyance/-convey-affordance/index.md). Pass [ConveyAffordance.None](../compose.conveyance/-convey-affordance/-none/index.md) to disable it (e.g. for a switch whose affordance is already obvious from context). |