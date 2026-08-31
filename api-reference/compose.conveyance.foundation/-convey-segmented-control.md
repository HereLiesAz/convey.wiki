//[convey](../../index.md)/[compose.conveyance.foundation](index.md)/[ConveySegmentedControl](-convey-segmented-control.md)

# ConveySegmentedControl

[common]\

@[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)

fun &lt;[T](-convey-segmented-control.md)&gt; [ConveySegmentedControl](-convey-segmented-control.md)(options: [List](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.collections/-list/index.html)&lt;[T](-convey-segmented-control.md)&gt;, selected: [T](-convey-segmented-control.md), onSelect: ([T](-convey-segmented-control.md)) -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html), modifier: [Modifier](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.html) = Modifier, grammar: [ConveyGrammar](../compose.conveyance/-convey-grammar/index.md) = LocalConveyGrammar.current, label: @[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)(option: [T](-convey-segmented-control.md), selected: [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html)) -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html))

Selection among a small, fixed set of options via one persistent, sliding indicator, instead of separately highlighting/unhighlighting each option in place. The indicator IS the selection -- the same &quot;one element across states&quot; principle as [ConveyStateHost](-convey-state-host.md), applied to &quot;which of these&quot; rather than &quot;what state is this.&quot;

Segments are equal-width; for options whose natural widths differ a lot, consider [ConveyChip](-convey-chip.md)s with [ConveyChip](-convey-chip.md)'s own selected state instead -- this component's sliding indicator assumes uniform segments to avoid the per-item measurement machinery a variable-width indicator would need.

```kotlin
var period by remember { mutableStateOf(Period.Week) }
ConveySegmentedControl(
    options = Period.entries,
    selected = period,
    onSelect = { period = it },
) { option, selected ->
    Text(option.label, color = if (selected) ConveyColor.OnPrimary else ConveyColor.OnSurfaceVariant)
}
```