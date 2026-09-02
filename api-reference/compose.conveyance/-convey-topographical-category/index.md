//[convey](../../../index.md)/[compose.conveyance](../index.md)/[ConveyTopographicalCategory](index.md)

# ConveyTopographicalCategory

[common]\
enum [ConveyTopographicalCategory](index.md) : [Enum](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-enum/index.html)&lt;[ConveyTopographicalCategory](index.md)&gt; 

A procedural static-layout shape a sentence's own verb can suggest — see [ConveyVerbLexicon.topographicalCategory](../-convey-verb-lexicon/topographical-category.md) for how a word resolves to one of these, and [compose.conveyance.foundation.ConveyTopographicalPaths](../../compose.conveyance.foundation/-convey-topographical-paths/index.md) for the geometry each one drives.

## Entries

| | |
|---|---|
| [Descent](-descent/index.md) | [common]<br>[Descent](-descent/index.md)<br>e.g. fall, descend, sink, plunge. Report's own worked example: a downward staircase. |
| [Ascent](-ascent/index.md) | [common]<br>[Ascent](-ascent/index.md)<br>e.g. rise, climb, soar, ascend. The mirror of [Descent](-descent/index.md): an upward staircase. |
| [Scatter](-scatter/index.md) | [common]<br>[Scatter](-scatter/index.md)<br>e.g. scatter, disperse, spread. Words moving apart from a shared origin. |
| [Encircle](-encircle/index.md) | [common]<br>[Encircle](-encircle/index.md)<br>e.g. circle, surround, orbit. Words arranged around a shared center. |

## Properties

| Name | Summary |
|---|---|
| [entries](entries.md) | [common]<br>val [entries](entries.md): [EnumEntries](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.enums/-enum-entries/index.html)&lt;[ConveyTopographicalCategory](index.md)&gt;<br>Returns a representation of an immutable list of all enum entries, in the order they're declared. |
| [name](../../compose.conveyance.foundation/-convey-parallax-direction/-vertical/index.md#-372974862%2FProperties%2F1943965043) | [common]<br>expect val [name](../../compose.conveyance.foundation/-convey-parallax-direction/-vertical/index.md#-372974862%2FProperties%2F1943965043): [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html) |
| [ordinal](../../compose.conveyance.foundation/-convey-parallax-direction/-vertical/index.md#-739389684%2FProperties%2F1943965043) | [common]<br>expect val [ordinal](../../compose.conveyance.foundation/-convey-parallax-direction/-vertical/index.md#-739389684%2FProperties%2F1943965043): [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html) |

## Functions

| Name | Summary |
|---|---|
| [valueOf](value-of.md) | [common]<br>fun [valueOf](value-of.md)(value: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html)): [ConveyTopographicalCategory](index.md)<br>Returns the enum constant of this type with the specified name. The string must match exactly an identifier used to declare an enum constant in this type. (Extraneous whitespace characters are not permitted.) |
| [values](values.md) | [common]<br>fun [values](values.md)(): [Array](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-array/index.html)&lt;[ConveyTopographicalCategory](index.md)&gt;<br>Returns an array containing the constants of this enum type, in the order they're declared. |