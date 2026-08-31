//[convey](../../../index.md)/[compose.conveyance.foundation](../index.md)/[ConveyStateScope](index.md)

# ConveyStateScope

[common]\
@[Stable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Stable.html)

class [ConveyStateScope](index.md)(val grammar: [ConveyGrammar](../../compose.conveyance/-convey-grammar/index.md), val contentColor: [Color](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Color.html))

Scope available inside [ConveyStateHost](../-convey-state-host.md)'s content lambda.

Provides access to the current animated content color and the grammar, so content can use grammar-driven animations that stay in sync with the host.

## Constructors

| | |
|---|---|
| [ConveyStateScope](-convey-state-scope.md) | [common]<br>constructor(grammar: [ConveyGrammar](../../compose.conveyance/-convey-grammar/index.md), contentColor: [Color](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Color.html)) |

## Properties

| Name | Summary |
|---|---|
| [contentColor](content-color.md) | [common]<br>val [contentColor](content-color.md): [Color](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Color.html) |
| [grammar](grammar.md) | [common]<br>val [grammar](grammar.md): [ConveyGrammar](../../compose.conveyance/-convey-grammar/index.md) |

## Functions

| Name | Summary |
|---|---|
| [animateFloat](animate-float.md) | [common]<br>@[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)<br>fun [animateFloat](animate-float.md)(target: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html), meaning: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html) = &quot;morph&quot;): [State](https://developer.android.com/reference/kotlin/androidx/compose/runtime/State.html)&lt;[Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html)&gt;<br>Animate a float using a grammar-declared meaning. |