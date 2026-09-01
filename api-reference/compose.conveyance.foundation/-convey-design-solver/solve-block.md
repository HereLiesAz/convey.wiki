//[convey](../../../index.md)/[compose.conveyance.foundation](../index.md)/[ConveyDesignSolver](index.md)/[solveBlock](solve-block.md)

# solveBlock

[common]\
fun [solveBlock](solve-block.md)(lines: [List](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.collections/-list/index.html)&lt;[ConveyDesignLine](../-convey-design-line/index.md)&gt;, fullWidth: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html), baseSizeSp: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html) = DEFAULT_BASE_SIZE_SP, ratio: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html) = DEFAULT_RATIO): [List](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.collections/-list/index.html)&lt;[ConveyDesignSolvedLine](../-convey-design-solved-line/index.md)&gt;

Solves an entire block: the first line is the defining line (hierarchy-balance mode, nominal axes, carves the column grid from its own natural width + alignment); every other line without its own [ConveyDesignLine.explicitColumn](../-convey-design-line/explicit-column.md) inherits a target column from it (§11.5) and either fills it (column-fill mode) or, if too narrow even at every lever's extreme, mirrors the defining line's whole shape to the opposite edge (§11.6).