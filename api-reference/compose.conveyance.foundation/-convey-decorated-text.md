//[convey](../../index.md)/[compose.conveyance.foundation](index.md)/[ConveyDecoratedText](-convey-decorated-text.md)

# ConveyDecoratedText

[common]\

@[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)

fun [ConveyDecoratedText](-convey-decorated-text.md)(text: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html), modifier: [Modifier](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.html) = Modifier, style: [TextStyle](https://developer.android.com/reference/kotlin/androidx/compose/ui/text/TextStyle.html) = TextStyle.Default)

Static Decoration only, no Tell — for a text Act rendered inside a context (like [compose.conveyance.foundation.ConveyDesign](-convey-design.md)) that already drives its own motion. Never used for plain, non-interactive text; that would be exactly the borrowed-emphasis failure §4.2 warns against.