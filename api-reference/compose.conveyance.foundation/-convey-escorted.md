//[convey](../../index.md)/[compose.conveyance.foundation](index.md)/[ConveyEscorted](-convey-escorted.md)

# ConveyEscorted

[common]\

@[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)

fun [ConveyEscorted](-convey-escorted.md)(gate: [ConveyGate](-convey-gate/index.md), onClick: () -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html), registry: [ConveyEscortRegistry](-convey-escort-registry/index.md) = LocalConveyEscortRegistry.current, grammar: [ConveyGrammar](../compose.conveyance/-convey-grammar/index.md) = LocalConveyGrammar.current, modifier: [Modifier](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.html) = Modifier, content: @[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)(satisfied: [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html)) -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html))

Wraps an act's control with [gate](-convey-escorted.md). While [ConveyGate.isSatisfied](-convey-gate/is-satisfied.md) is false, pressing performs the Refuse signature — a brief resistant shake — and escorts the surface to the gate's registered location, rather than doing nothing or rendering a disabled appearance. While satisfied, pressing invokes [onClick](-convey-escorted.md) normally.

[content](-convey-escorted.md) receives whether the gate is currently satisfied; most content should look identical either way — an escorted control stays visually alive, never greyed out, because a genuinely dead control and a gated one are different things (see [compose.conveyance.ConveyWeight.Ghost](../compose.conveyance/-convey-weight/-ghost/index.md) for the former).