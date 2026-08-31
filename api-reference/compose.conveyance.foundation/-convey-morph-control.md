//[convey](../../index.md)/[compose.conveyance.foundation](index.md)/[ConveyMorphControl](-convey-morph-control.md)

# ConveyMorphControl

[common]\

@[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)

fun [ConveyMorphControl](-convey-morph-control.md)(expanded: [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html), onToggle: () -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html), onCollapse: () -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html), value: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html), onValueChange: ([Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html)) -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html), valueRange: [ClosedFloatingPointRange](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.ranges/-closed-floating-point-range/index.html)&lt;[Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html)&gt; = 0f..100f, color: [Color](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Color.html) = ConveyColor.Primary, contentColor: [Color](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Color.html) = ConveyColor.OnPrimary, collapsedWidth: [Dp](https://developer.android.com/reference/kotlin/androidx/compose/ui/unit/Dp.html) = 150.dp, expandedWidth: [Dp](https://developer.android.com/reference/kotlin/androidx/compose/ui/unit/Dp.html) = 230.dp, height: [Dp](https://developer.android.com/reference/kotlin/androidx/compose/ui/unit/Dp.html) = 44.dp, collapsedShape: [Shape](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Shape.html) = ConveyShape.Squircle, grammar: [ConveyGrammar](../compose.conveyance/-convey-grammar/index.md) = LocalConveyGrammar.current, modifier: [Modifier](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.html) = Modifier, collapsedLabel: @[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)() -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html), valueBadge: @[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)([Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html)) -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html))

Persistent identity across DIFFERENT KINDS of control, not just different states of the same one.

[ConveyStateHost](-convey-state-host.md) proved a button can become a spinner can become a checkmark — three moments of one control. [ConveyMorphControl](-convey-morph-control.md) takes the same premise one step further: the element can become a structurally different control entirely. A compact button that sets a value becomes, on demand, the slider that sets it precisely. Nothing is spawned and nothing is dismissed. The button IS the slider's collapsed form.

This matters because the two representations are not really different features — a button that opens &quot;a slider dialog&quot; and a button that BECOMES a slider tell the user two different things about their relationship to the value. The first says &quot;elsewhere.&quot; The second says &quot;here, now, more precisely.&quot; Conveyance is the second one, always.

```kotlin
var expanded by remember { mutableStateOf(false) }
var volume by remember { mutableFloatStateOf(50f) }

ConveyMorphControl(
    expanded = expanded,
    onToggle = { expanded = !expanded },
    value = volume,
    onValueChange = { volume = it },
    color = ConveyColor.Primary,
    collapsedLabel = { Text("Set volume") },
    valueBadge = { v -> Text("${v.toInt()}%") },
)
```

#### Parameters

common

| | |
|---|---|
| expanded | Whether this control is currently its slider form. |
| onToggle | Called when the collapsed (button) form is tapped. Not called while expanded — collapsing back is the caller's decision (see [onCollapse](-convey-morph-control.md)), because unlike a FAB, a slider mid-drag should never be one stray tap away from disappearing. |
| onCollapse | Called by the built-in &quot;collapse&quot; affordance once expanded. Kept separate from [onToggle](-convey-morph-control.md) so a caller can, for instance, snap the value to a step on collapse without doing so on every drag tick. |
| collapsedWidth | / [expandedWidth](-convey-morph-control.md) Width the control morphs between. Height is constant — only the control's kind changes, not its vertical footprint, so surrounding layout never reflows during the morph. |
| valueBadge | The floating value indicator shown beside the slider. Give it [compose.conveyance.ConveyLife.Breathe](../compose.conveyance/-convey-life/-breathe/index.md) via [Modifier.conveyLife](../compose.conveyance/convey-life.md) so the number reads as live, not static chrome bolted onto the thumb. |