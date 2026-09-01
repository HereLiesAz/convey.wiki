//[convey](../../../index.md)/[compose.conveyance.foundation](../index.md)/[ConveyDesignSolvedLine](index.md)

# ConveyDesignSolvedLine

[common]\
@[Immutable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Immutable.html)

data class [ConveyDesignSolvedLine](index.md)(val line: [ConveyDesignLine](../-convey-design-line/index.md), val axes: [ConveyDesignAxes](../-convey-design-axes/index.md), val naturalWidth: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html), val column: [ConveyDesignColumn](../-convey-design-column/index.md), val mirrored: [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html))

## Constructors

| | |
|---|---|
| [ConveyDesignSolvedLine](-convey-design-solved-line.md) | [common]<br>constructor(line: [ConveyDesignLine](../-convey-design-line/index.md), axes: [ConveyDesignAxes](../-convey-design-axes/index.md), naturalWidth: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html), column: [ConveyDesignColumn](../-convey-design-column/index.md), mirrored: [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html)) |

## Properties

| Name | Summary |
|---|---|
| [axes](axes.md) | [common]<br>val [axes](axes.md): [ConveyDesignAxes](../-convey-design-axes/index.md) |
| [column](column.md) | [common]<br>val [column](column.md): [ConveyDesignColumn](../-convey-design-column/index.md) |
| [line](line.md) | [common]<br>val [line](line.md): [ConveyDesignLine](../-convey-design-line/index.md) |
| [mirrored](mirrored.md) | [common]<br>val [mirrored](mirrored.md): [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html)<br>True when the mirror-fallback rule (§11.6, or its block-level promotion, §11.7) fired for this line. |
| [naturalWidth](natural-width.md) | [common]<br>val [naturalWidth](natural-width.md): [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html) |