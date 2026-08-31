//[convey](../../../index.md)/[compose.conveyance.foundation](../index.md)/[ConveyTopographicalPaths](index.md)

# ConveyTopographicalPaths

[common]\
object [ConveyTopographicalPaths](index.md)

The built-in procedural shapes, each grounded in a [ConveyTopographicalCategory](../../compose.conveyance/-convey-topographical-category/index.md) — see [ConveyVerbLexicon.topographicalCategory](../../compose.conveyance/-convey-verb-lexicon/topographical-category.md) for how a sentence's own verb resolves to one.

## Properties

| Name | Summary |
|---|---|
| [Ascent](-ascent.md) | [common]<br>val [Ascent](-ascent.md): [ConveyTopographicalPath](../-convey-topographical-path/index.md) |
| [Descent](-descent.md) | [common]<br>val [Descent](-descent.md): [ConveyTopographicalPath](../-convey-topographical-path/index.md) |
| [Encircle](-encircle.md) | [common]<br>val [Encircle](-encircle.md): [ConveyTopographicalPath](../-convey-topographical-path/index.md)<br>Words distributed evenly around a shared center, radius sized so the ring roughly fits the sentence's own total length — the visual reading of &quot;encircle&quot;: every word equidistant from one shared point, none ahead of another. |
| [Scatter](-scatter.md) | [common]<br>val [Scatter](-scatter.md): [ConveyTopographicalPath](../-convey-topographical-path/index.md)<br>Words spiral outward from a shared origin, growing farther apart as the sentence proceeds — the visual reading of &quot;scatter&quot;: nothing stays where it started. |

## Functions

| Name | Summary |
|---|---|
| [ascent](ascent.md) | [common]<br>fun [ascent](ascent.md)(extraLineGapPx: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html) = 0.0f): [ConveyTopographicalPath](../-convey-topographical-path/index.md)<br>[descent](descent.md)'s mirror: the same rightward continuation, but each line climbs upward. |
| [descent](descent.md) | [common]<br>fun [descent](descent.md)(extraLineGapPx: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html) = 0.0f): [ConveyTopographicalPath](../-convey-topographical-path/index.md)<br>The report's own worked example, verbatim: each word starts exactly where the previous word's own measured bounds ended — &quot;incrementally shifting the horizontal offset... rightward just beyond the end of the preceding word.&quot; |
| [forCategory](for-category.md) | [common]<br>fun [forCategory](for-category.md)(category: [ConveyTopographicalCategory](../../compose.conveyance/-convey-topographical-category/index.md)): [ConveyTopographicalPath](../-convey-topographical-path/index.md) |