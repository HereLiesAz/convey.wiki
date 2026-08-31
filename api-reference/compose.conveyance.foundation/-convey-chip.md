//[convey](../../index.md)/[compose.conveyance.foundation](index.md)/[ConveyChip](-convey-chip.md)

# ConveyChip

[common]\

@[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)

fun [ConveyChip](-convey-chip.md)(label: @[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)() -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html), modifier: [Modifier](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.html) = Modifier, selected: [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html) = false, leading: @[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)() -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html)? = null, grammar: [ConveyGrammar](../compose.conveyance/-convey-grammar/index.md) = LocalConveyGrammar.current, onClick: () -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html)? = null, onRemove: () -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html)? = null)

A compact, selectable tag. Selected/unselected is a morph (background and content color), the same &quot;the element IS its state&quot; principle as [ConveyStateHost](-convey-state-host.md) rather than a swapped background drawable.

Removal is a plain [onRemove](-convey-chip.md) callback, deliberately not wired to [ConveyReversal](-convey-reversal.md) itself -- a single chip doesn't know whether its removal should be reversible; compose it inside a [ConveyReversal](-convey-reversal.md) yourself if it should be:

```kotlin
ConveyReversal(item = tag, state = reversalState) {
    ConveyChip(label = { Text(tag.name) }, onRemove = { reversalState.destroy(tag) })
}
```

#### Parameters

common

| | |
|---|---|
| selected | Morphs the chip's colors between selected and unselected. |
| leading | Optional content before [label](-convey-chip.md) — typically a small icon or a [ConveyAvatar](-convey-avatar.md). |
| onClick | If set, the chip body is pressable (ripple + press-scale). |
| onRemove | If set, shows a trailing dismiss control that calls this directly. |