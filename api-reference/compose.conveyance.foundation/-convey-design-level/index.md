//[convey](../../../index.md)/[compose.conveyance.foundation](../index.md)/[ConveyDesignLevel](index.md)

# ConveyDesignLevel

[common]\
enum [ConveyDesignLevel](index.md) : [Enum](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-enum/index.html)&lt;[ConveyDesignLevel](index.md)&gt; 

The framework's automatic-composition primitive — Part XI of the Conveyance Manifesto, &quot;The Design Block&quot; (`docs/CONVEYANCE-FRAMEWORK.md`).

A [ConveyDesign](../-convey-design.md) is a container of [ConveyDesignLine](../-convey-design-line/index.md)s, each carrying a semantic [ConveyDesignLevel](index.md) (`Title`/`Header1`/`Header2`/`Header3`/`Body`, analogous to an HTML heading level) and an alignment. [ConveyDesignSolver](../-convey-design-solver/index.md) adjusts size, weight, condensation, and tracking across the block so its silhouette reads as an intentionally balanced — not necessarily symmetric — composition: a freestanding line takes its nominal, modular-scale size (hierarchy-balance mode, §11.4); a line that inherits a column carved by an earlier line's natural width resizes to fill it (column-fill mode); a line whose inherited column is too narrow to hold it reasonably mirrors the earlier line's whole shape to the opposite edge instead of forcing an unreadable fit (the mirror-fallback rule, §11.6).

[ConveyDesignPage](../-convey-design-page.md) promotes the same rules one level, §11.7: multiple `DESIGN` blocks on one page relate to each other the way lines within one block do (a block that doesn't span the full width becomes the measure the next block balances against; a shorter block's height pulls toward the accumulated height of the blocks before it), reusing the exact same column-targeting and mirror-fallback logic rather than a separate mechanism.

**Implementation status:** the solver ([ConveyDesignSolver](../-convey-design-solver/index.md)) is pure, platform-independent math and defaults everywhere to [ConveyDesignSolver.naturalWidth](../-convey-design-solver/natural-width.md)'s fixed per-character advance-width approximation — unchanged for `ConveyDesignSolverTest`'s own direct calls, which have no [androidx.compose.ui.text.TextMeasurer](https://developer.android.com/reference/kotlin/androidx/compose/ui/text/TextMeasurer.html) to measure against. [ConveyDesign](../-convey-design.md)/ [ConveyDesignPage](../-convey-design-page.md) instead measure against a real [rememberConveyDesignMeasure](../remember-convey-design-measure.md): a `TextMeasurer` bound to Azrienoch at `wdth=100`, varying only `fontSize`/`letterSpacing` per call (both cheap — no new [FontFamily](https://developer.android.com/reference/kotlin/androidx/compose/ui/text/font/FontFamily.html) instance needed) for the size lever's binary search, with the condensation lever applied as a linear scale correction on top rather than a second real measurement. That's a genuine, honestly scoped limitation, not an oversight: rebuilding a `FontFamily` at a different `wdth` per candidate would need `conveyTypeFontFamily`'s underlying `Font()` resolved fresh each time, which is `@Composable`/async-loaded and cannot run synchronously inside a solver's binary search. See [rememberConveyDesignMeasure](../remember-convey-design-measure.md)'s own doc for the full accounting. Condensation and weight render through real Azrienoch variable-font axes (`wdth`/`wght`, via [conveyTypeFontFamily](../../compose.conveyance.tokens/convey-type-font-family.md)) rather than a `graphicsLayer` approximation, now that `ConveyType`'s Azrienoch integration has landed.

**Motion (§4.2 of the manifesto):** every [ConveyDesignLine](../-convey-design-line/index.md) defaults to [ConveyDesignMotion.None](../-convey-design-motion/-none/index.md) — static, solved layout only. A line may opt into [ConveyDesignMotion.Kinetic](../-convey-design-motion/-kinetic/index.md) (per-glyph, via [ConveyKineticText](../../compose.conveyance/-convey-kinetic-text.md)) or [ConveyDesignMotion.Sentence](../-convey-design-motion/-sentence/index.md) (per-word, verb-driven, via [ConveyKineticSentence](../../compose.conveyance/-convey-kinetic-sentence.md)); this block never picks a motion for a line on its own. Solved size/weight/condensation/tracking apply identically regardless of motion — motion is layered on top of the solve, never a substitute for it. A line with [ConveyDesignLine.isAct](../-convey-design-line/is-act.md) set ignores `motion` and always renders through [ConveyActText](../-convey-act-text.md) instead — the persistent Decoration channel plus a one-time Tell burst, per §4.2 (&quot;text as an Act&quot;), rather than a developer having to pick a motion that happens to also look like a link.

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
| [name](../-convey-parallax-direction/-vertical/index.md#-372974862%2FProperties%2F1943965043) | [common]<br>expect val [name](../-convey-parallax-direction/-vertical/index.md#-372974862%2FProperties%2F1943965043): [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html) |
| [ordinal](../-convey-parallax-direction/-vertical/index.md#-739389684%2FProperties%2F1943965043) | [common]<br>expect val [ordinal](../-convey-parallax-direction/-vertical/index.md#-739389684%2FProperties%2F1943965043): [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html) |

## Functions

| Name | Summary |
|---|---|
| [valueOf](value-of.md) | [common]<br>fun [valueOf](value-of.md)(value: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html)): [ConveyDesignLevel](index.md)<br>Returns the enum constant of this type with the specified name. The string must match exactly an identifier used to declare an enum constant in this type. (Extraneous whitespace characters are not permitted.) |
| [values](values.md) | [common]<br>fun [values](values.md)(): [Array](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-array/index.html)&lt;[ConveyDesignLevel](index.md)&gt;<br>Returns an array containing the constants of this enum type, in the order they're declared. |