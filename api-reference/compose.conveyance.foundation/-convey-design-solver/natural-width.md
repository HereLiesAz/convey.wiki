//[convey](../../../index.md)/[compose.conveyance.foundation](../index.md)/[ConveyDesignSolver](index.md)/[naturalWidth](natural-width.md)

# naturalWidth

[common]\
fun [naturalWidth](natural-width.md)(text: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html), fontSizeSp: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html), condensation: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html) = 100.0f, trackingSp: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html) = 0.0f): [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html)

A line's rendered width at the given axes. Weight does not appear here: in this model, weight changes a glyph's ink (stroke mass, §11.3) but not its advance width, so the column-fill solve (below) skips straight from size to condensation, exactly as the priority order in §11.4 allows once a lever stops moving the measured quantity.