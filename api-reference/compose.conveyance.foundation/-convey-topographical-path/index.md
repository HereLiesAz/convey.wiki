//[convey](../../../index.md)/[compose.conveyance.foundation](../index.md)/[ConveyTopographicalPath](index.md)

# ConveyTopographicalPath

fun interface [ConveyTopographicalPath](index.md)

A procedural rule for placing successive words of a sentence in static 2D space (px, y-down) — the report's §&quot;Static Topographical Alignment and Concrete Poetry&quot; generalized from its one worked example (a downward staircase) into a pluggable shape, not a single hardcoded layout. [ConveyTopographicalPaths](../-convey-topographical-paths/index.md) supplies the built-in shapes; write your own for anything else — it is one function.

#### Return

This word's top-left placement, in the same coordinate space as previous.

#### Parameters

common

| | |
|---|---|
| index | This word's position in the sentence, 0-based. |
| total | Total word count in the sentence. |
| previous | The previous word's own resolved placement, or null for the first word. |
| size | This word's own measured size. |

## Functions

| Name | Summary |
|---|---|
| [next](next.md) | [common]<br>abstract fun [next](next.md)(index: [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html), total: [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html), previous: [PlacedWord](../-placed-word/index.md)?, size: [IntSize](https://developer.android.com/reference/kotlin/androidx/compose/ui/unit/IntSize.html)): [IntOffset](https://developer.android.com/reference/kotlin/androidx/compose/ui/unit/IntOffset.html) |