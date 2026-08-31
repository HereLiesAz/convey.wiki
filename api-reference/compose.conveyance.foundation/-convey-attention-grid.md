//[convey](../../index.md)/[compose.conveyance.foundation](index.md)/[ConveyAttentionGrid](-convey-attention-grid.md)

# ConveyAttentionGrid

[common]\

@[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)

fun &lt;[T](-convey-attention-grid.md)&gt; [ConveyAttentionGrid](-convey-attention-grid.md)(items: [List](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.collections/-list/index.html)&lt;[T](-convey-attention-grid.md)&gt;, modifier: [Modifier](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.html) = Modifier, columns: [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html) = 4, spanFor: ([T](-convey-attention-grid.md)) -&gt; [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html) = { 1 }, expandedPadding: [Dp](https://developer.android.com/reference/kotlin/androidx/compose/ui/unit/Dp.html) = ConveySize.XLarge, grammar: [ConveyGrammar](../compose.conveyance/-convey-grammar/index.md) = LocalConveyGrammar.current, content: @[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)(item: [T](-convey-attention-grid.md), isAttended: [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html), expand: () -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html)) -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html), expandedContent: @[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)(item: [T](-convey-attention-grid.md), collapse: () -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html)) -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html))

A grid where attention IS Primary status — temporarily, structurally, and honestly.

[ConveyWeight](../compose.conveyance/-convey-weight/index.md) says exactly one element is Hero and only a handful are Primary at a time. A staggered grid of many equally-important-looking tiles violates that on its face — until you notice that on a real surface, the user's cursor or focus already tells you which tile is &quot;primary&quot; right now. [ConveyAttentionGrid](-convey-attention-grid.md) makes that structural: the item under the pointer promotes itself, everything else demotes, and the promotion is undone the instant attention moves on. No tile owns Primary permanently. That is the point — Primary was never supposed to be a fixed label, only a fixed COUNT at any one instant.

Selecting a tile escalates it past Primary to Hero — not by opening a dialog over the grid, but by growing the tile itself, from exactly where it sat, until it fills the surface. The Manifesto's core claim about morphing applies here at the layout level, not just to shape and color: the grid item and the fullscreen detail view are the same element, continuous through the whole transition. Nothing is spawned. The user's eye never has to find a new thing.

```kotlin
ConveyAttentionGrid(
    items = tiles,
    grammar = grammar,
) { tile, isAttended, expand ->
    TileContent(
        tile = tile,
        modifier = Modifier
            .conveyWeight(if (isAttended) ConveyWeight.Primary else ConveyWeight.Secondary)
            .clickable(onClick = expand),
    )
}
```

#### Parameters

common

| | |
|---|---|
| items | The tiles. Order is preserved; [spanFor](-convey-attention-grid.md) controls each tile's grid span for a staggered (non-uniform) layout — uniform spans are a valid, boring special case, not an error. |
| columns | Fixed column count for the underlying grid. |
| spanFor | Optional per-item row span. Defaults to 1 (uniform). Vary it to stagger. |
| expandedPadding | Inset of the expanded (Hero) surface from the screen edges. |
| content | Rendered per tile, given the item, whether it currently holds attention, and a callback that escalates it to the expanded Hero surface. |
| expandedContent | Rendered for whichever item is currently expanded, at full surface size. Receives the same item and a callback to collapse back into the grid. |