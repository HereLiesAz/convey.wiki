//[convey](../../../index.md)/[compose.conveyance.foundation](../index.md)/[ConveyDesignLevel](index.md)

# ConveyDesignLevel

[common]\
enum [ConveyDesignLevel](index.md) : [Enum](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-enum/index.html)&lt;[ConveyDesignLevel](index.md)&gt; 

The framework's automatic-composition primitive — Part XI of the Conveyance Manifesto, &quot;The Design Block&quot; (`docs/CONVEYANCE-FRAMEWORK.md`).

A [ConveyDesign](../-convey-design.md) is a container of [ConveyDesignLine](../-convey-design-line/index.md)s, each carrying a semantic [ConveyDesignLevel](index.md) (`Title`/`Header1`/`Header2`/`Header3`/`Body`, analogous to an HTML heading level) and an alignment. [ConveyDesignSolver](../-convey-design-solver/index.md) adjusts size, weight, condensation, and tracking across the block so its silhouette reads as an intentionally balanced — not necessarily symmetric — composition: a freestanding line takes its nominal, modular-scale size (hierarchy-balance mode, §11.4); a line that inherits a column carved by an earlier line's natural width resizes to fill it (column-fill mode); a line whose inherited column is too narrow to hold it reasonably mirrors the earlier line's whole shape to the opposite edge instead of forcing an unreadable fit (the mirror-fallback rule, §11.6).

**Implementation status:** the solver ([ConveyDesignSolver](../-convey-design-solver/index.md)) is pure, platform-independent math and is exercised directly by `ConveyDesignSolverTest` — it does not depend on this file's Composable wrapper. The wrapper takes the block's available width as an explicit `fullWidthSp` parameter (in the same approximate &quot;advance-width units&quot; the solver's own [ConveyDesignSolver](../-convey-design-solver/index.md) uses) rather than measuring the actual rendered width of its content via a `TextMeasurer` — real glyph metrics per platform/font are real future work, not yet done here. Condensation is rendered as a horizontal `graphicsLayer` scale rather than a variable font's `wdth` axis, since `ConveyType`'s Azrienoch integration (`tokens/ConveyType.kt`) has not landed on this branch yet; wiring true `wdth`/`wght` axes through `conveyTypeFontFamily` once it does is the natural next step and should replace both approximations without changing this file's public API shape.

**Motion (§4.2 of the manifesto):** every [ConveyDesignLine](../-convey-design-line/index.md) defaults to [ConveyDesignMotion.None](../-convey-design-motion/-none/index.md) — static, solved layout only. A line may opt into [ConveyDesignMotion.Kinetic](../-convey-design-motion/-kinetic/index.md) (per-glyph, via [ConveyKineticText](../../compose.conveyance/-convey-kinetic-text.md)) or [ConveyDesignMotion.Sentence](../-convey-design-motion/-sentence/index.md) (per-word, verb-driven, via [ConveyKineticSentence](../../compose.conveyance/-convey-kinetic-sentence.md)); this block never picks a motion for a line on its own. Solved size/weight/condensation/tracking apply identically regardless of motion — motion is layered on top of the solve, never a substitute for it.

## Entries

| | |
|---|---|
| [Title](-title/index.md) | [common]<br>[Title](-title/index.md) |
| [Header1](-header1/index.md) | [common]<br>[Header1](-header1/index.md) |
| [Header2](-header2/index.md) | [common]<br>[Header2](-header2/index.md) |
| [Header3](-header3/index.md) | [common]<br>[Header3](-header3/index.md) |
| [Body](-body/index.md) | [common]<br>[Body](-body/index.md) |

## Properties

| Name | Summary |
|---|---|
| [entries](entries.md) | [common]<br>val [entries](entries.md): [EnumEntries](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.enums/-enum-entries/index.html)&lt;[ConveyDesignLevel](index.md)&gt;<br>Returns a representation of an immutable list of all enum entries, in the order they're declared. |
| [name](../-convey-offer-phase/-interrupted/index.md#-372974862%2FProperties%2F1943965043) | [common]<br>expect val [name](../-convey-offer-phase/-interrupted/index.md#-372974862%2FProperties%2F1943965043): [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html) |
| [ordinal](../-convey-offer-phase/-interrupted/index.md#-739389684%2FProperties%2F1943965043) | [common]<br>expect val [ordinal](../-convey-offer-phase/-interrupted/index.md#-739389684%2FProperties%2F1943965043): [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html) |

## Functions

| Name | Summary |
|---|---|
| [valueOf](value-of.md) | [common]<br>fun [valueOf](value-of.md)(value: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html)): [ConveyDesignLevel](index.md)<br>Returns the enum constant of this type with the specified name. The string must match exactly an identifier used to declare an enum constant in this type. (Extraneous whitespace characters are not permitted.) |
| [values](values.md) | [common]<br>fun [values](values.md)(): [Array](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-array/index.html)&lt;[ConveyDesignLevel](index.md)&gt;<br>Returns an array containing the constants of this enum type, in the order they're declared. |