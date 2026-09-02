//[convey](../../../index.md)/[compose.conveyance.foundation](../index.md)/[ConveyBodyRole](index.md)

# ConveyBodyRole

[common]\
enum [ConveyBodyRole](index.md) : [Enum](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-enum/index.html)&lt;[ConveyBodyRole](index.md)&gt; 

`DESIGN`'s (Part XI) sibling for body-level prose — Part XII of the Conveyance Manifesto, &quot;The Body Block&quot; (`docs/CONVEYANCE-FRAMEWORK.md`). Where `DESIGN` composes the small number of dominant, occasional lines that establish a page's hierarchy, `CONVEY BODY` is for the prose read at length beneath them: `Paragraph`, `Quote`, and whatever other body-level role a platform needs.

`CONVEY BODY` never chooses a paragraph's semantic role or touches its place in the accessibility tree — it is strictly additive, layering motion and weight on top of a role that was already there. Unlike `DESIGN`'s per-line `motion` (offered, never assumed — §4.2), every effect here applies to everything inside the block, uniformly: prose read at length that sometimes moves and sometimes doesn't reads as broken in a way an occasional heading does not.

**One classification, two outputs (§12.2).**[ConveyBodyClassifier](../-convey-body-classifier/index.md) runs the same verb/noun classification already built for kinetic typography ([ConveyVerbLexicon](../../compose.conveyance/-convey-verb-lexicon/index.md)/[ConveyNounLexicon](../../compose.conveyance/-convey-noun-lexicon/index.md)) once per word, and that single result drives both the emotive motion (§12.3, via the existing [toConveyLife](../../compose.conveyance/to-convey-life.md) mapping [compose.conveyance.ConveyKineticSentence](../../compose.conveyance/-convey-kinetic-sentence.md) already uses) and a fluid font weight (§12.4) — no longer fixed per semantic level the way `DESIGN`'s `Title`/`Body` weights are.

**Mandatory scroll-linked entrance (§12.5).** Every line performs an entrance transform as it scrolls into view, direction keyed to its role: `Paragraph` enters horizontally, `Quote` vertically. [ConveyBody](../-convey-body.md) owns its own scroll container (a `verticalScroll``Column`) rather than reading an externally supplied scroll state, per the spec's own reasoning: the transform needs authoritative, unshared knowledge of exactly where every line sits relative to the viewport.

**Implementation status:** condensation/weight render through real Azrienoch `wght` axes via [conveyTypeFontFamily](../../compose.conveyance.tokens/convey-type-font-family.md), one `FontFamily` resolution per word's fluid weight (consistent with [ConveyDesign](../-convey-design.md)'s own per-line resolution — see that file's doc comment for the general caveat on this project's Azrienoch integration). The weight-delta mapping in [ConveyBodyClassifier](../-convey-body-classifier/index.md) is a ratio tool in the same spirit as [ConveyDesignSolver.inkScore](../-convey-design-solver/ink-score.md) — a deliberate, documented judgment call about which verb classes should read as &quot;heavier,&quot; not an empirically validated scale.

## Entries

| | |
|---|---|
| [Paragraph](-paragraph/index.md) | [common]<br>[Paragraph](-paragraph/index.md) |
| [Quote](-quote/index.md) | [common]<br>[Quote](-quote/index.md) |

## Properties

| Name | Summary |
|---|---|
| [entries](entries.md) | [common]<br>val [entries](entries.md): [EnumEntries](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.enums/-enum-entries/index.html)&lt;[ConveyBodyRole](index.md)&gt;<br>Returns a representation of an immutable list of all enum entries, in the order they're declared. |
| [name](../-convey-parallax-direction/-vertical/index.md#-372974862%2FProperties%2F1943965043) | [common]<br>expect val [name](../-convey-parallax-direction/-vertical/index.md#-372974862%2FProperties%2F1943965043): [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html) |
| [ordinal](../-convey-parallax-direction/-vertical/index.md#-739389684%2FProperties%2F1943965043) | [common]<br>expect val [ordinal](../-convey-parallax-direction/-vertical/index.md#-739389684%2FProperties%2F1943965043): [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html) |

## Functions

| Name | Summary |
|---|---|
| [valueOf](value-of.md) | [common]<br>fun [valueOf](value-of.md)(value: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html)): [ConveyBodyRole](index.md)<br>Returns the enum constant of this type with the specified name. The string must match exactly an identifier used to declare an enum constant in this type. (Extraneous whitespace characters are not permitted.) |
| [values](values.md) | [common]<br>fun [values](values.md)(): [Array](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-array/index.html)&lt;[ConveyBodyRole](index.md)&gt;<br>Returns an array containing the constants of this enum type, in the order they're declared. |