//[convey](../../../index.md)/[compose.conveyance](../index.md)/[ConveyNounAnimacy](index.md)

# ConveyNounAnimacy

[common]\
enum [ConveyNounAnimacy](index.md) : [Enum](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-enum/index.html)&lt;[ConveyNounAnimacy](index.md)&gt; 

The physical properties [ConveyNounLexicon](../-convey-noun-lexicon/index.md) resolves a noun to: whether the simulation should treat it as a living, self-propelled actor ([ConveyNounAnimacy](index.md)) and whether it should be treated as a single discrete body or a substance ([ConveyNounCountability](../-convey-noun-countability/index.md)). Together these pick the physical-animation strategy in `docs/Procedural Animation of Subject-Verb-Object Typography.md` (§&quot;Noun Ontology and Physical Affordances&quot;): an animate noun gets the gait-wobble approximation of [ConveySvoScene](../-convey-svo-scene.md)'s force simulator, and a mass noun gets its soft-body wobble on contact, rather than plain rigid-body sliding.

## Entries

| | |
|---|---|
| [Animate](-animate/index.md) | [common]<br>[Animate](-animate/index.md) |
| [Inanimate](-inanimate/index.md) | [common]<br>[Inanimate](-inanimate/index.md) |

## Properties

| Name | Summary |
|---|---|
| [entries](entries.md) | [common]<br>val [entries](entries.md): [EnumEntries](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.enums/-enum-entries/index.html)&lt;[ConveyNounAnimacy](index.md)&gt;<br>Returns a representation of an immutable list of all enum entries, in the order they're declared. |
| [name](../../compose.conveyance.foundation/-convey-parallax-direction/-vertical/index.md#-372974862%2FProperties%2F1943965043) | [common]<br>expect val [name](../../compose.conveyance.foundation/-convey-parallax-direction/-vertical/index.md#-372974862%2FProperties%2F1943965043): [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html) |
| [ordinal](../../compose.conveyance.foundation/-convey-parallax-direction/-vertical/index.md#-739389684%2FProperties%2F1943965043) | [common]<br>expect val [ordinal](../../compose.conveyance.foundation/-convey-parallax-direction/-vertical/index.md#-739389684%2FProperties%2F1943965043): [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html) |

## Functions

| Name | Summary |
|---|---|
| [valueOf](value-of.md) | [common]<br>fun [valueOf](value-of.md)(value: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html)): [ConveyNounAnimacy](index.md)<br>Returns the enum constant of this type with the specified name. The string must match exactly an identifier used to declare an enum constant in this type. (Extraneous whitespace characters are not permitted.) |
| [values](values.md) | [common]<br>fun [values](values.md)(): [Array](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-array/index.html)&lt;[ConveyNounAnimacy](index.md)&gt;<br>Returns an array containing the constants of this enum type, in the order they're declared. |