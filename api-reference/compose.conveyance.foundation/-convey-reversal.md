//[convey](../../index.md)/[compose.conveyance.foundation](index.md)/[ConveyReversal](-convey-reversal.md)

# ConveyReversal

[common]\

@[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)

fun &lt;[T](-convey-reversal.md)&gt; [ConveyReversal](-convey-reversal.md)(item: [T](-convey-reversal.md), state: [ConveyReversalState](-convey-reversal-state/index.md)&lt;[T](-convey-reversal.md)&gt;, windowMillis: [Long](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-long/index.html) = 4000, residueHeight: [Dp](https://developer.android.com/reference/kotlin/androidx/compose/ui/unit/Dp.html) = 40.dp, residueShape: [Shape](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Shape.html) = ConveyShape.Small, grammar: [ConveyGrammar](../compose.conveyance/-convey-grammar/index.md) = LocalConveyGrammar.current, modifier: [Modifier](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.html) = Modifier, residueContent: @[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)() -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html) = { ConveyReversalDefaultResidue() }, content: @[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)() -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html))

Wraps a single item's display. When [item](-convey-reversal.md) is [ConveyReversalState.pending](-convey-reversal-state/pending.md) in [state](-convey-reversal.md), this collapses to [residueContent](-convey-reversal.md) (a compact, tappable &quot;undo&quot; residue) for [windowMillis](-convey-reversal.md); letting that window elapse without a tap commits the destruction via [ConveyReversalState.commit](-convey-reversal-state/commit.md). Tapping the residue restores the item via [ConveyReversalState.restore](-convey-reversal-state/restore.md).

#### Parameters

common

| | |
|---|---|
| windowMillis | How long the residue stays reversible. The framework's guidance is that this should scale with the weight of what was destroyed — a single message is quick to reconsider, a whole conversation deserves longer — so callers of this composable choose it per call rather than this defaulting to one fixed value everywhere. |
| residueHeight | The collapsed height while showing [residueContent](-convey-reversal.md). |
| residueShape | The collapsed shape while showing [residueContent](-convey-reversal.md). |