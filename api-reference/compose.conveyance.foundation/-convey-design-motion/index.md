//[convey](../../../index.md)/[compose.conveyance.foundation](../index.md)/[ConveyDesignMotion](index.md)

# ConveyDesignMotion

[common]\
enum [ConveyDesignMotion](index.md) : [Enum](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-enum/index.html)&lt;[ConveyDesignMotion](index.md)&gt; 

A line's motion, chosen from the framework's existing kinetic-typography vocabulary rather than a bespoke gesture (§4.2: &quot;one motion grammar for text, not two&quot;). Offered, never assumed — every line defaults to [None](-none/index.md), and static `Body` text with nothing to teach or signal stays that way; picking a value here is a per-line choice a developer makes, not a default this block imposes on their behalf.

## Entries

| | |
|---|---|
| [None](-none/index.md) | [common]<br>[None](-none/index.md)<br>Plain, static text. The default for every line, [ConveyDesignLevel.Body](../-convey-design-level/-body/index.md) included. |
| [Kinetic](-kinetic/index.md) | [common]<br>[Kinetic](-kinetic/index.md)<br>Per-glyph motion via [ConveyKineticText](../../compose.conveyance/-convey-kinetic-text.md) — a Tell-scale gesture, suited to short lines. |
| [Sentence](-sentence/index.md) | [common]<br>[Sentence](-sentence/index.md)<br>Per-word, verb-driven motion via [ConveyKineticSentence](../../compose.conveyance/-convey-kinetic-sentence.md) — suited to sentence-length lines. |

## Properties

| Name | Summary |
|---|---|
| [entries](entries.md) | [common]<br>val [entries](entries.md): [EnumEntries](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.enums/-enum-entries/index.html)&lt;[ConveyDesignMotion](index.md)&gt;<br>Returns a representation of an immutable list of all enum entries, in the order they're declared. |
| [name](../-convey-parallax-direction/-vertical/index.md#-372974862%2FProperties%2F1943965043) | [common]<br>expect val [name](../-convey-parallax-direction/-vertical/index.md#-372974862%2FProperties%2F1943965043): [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html) |
| [ordinal](../-convey-parallax-direction/-vertical/index.md#-739389684%2FProperties%2F1943965043) | [common]<br>expect val [ordinal](../-convey-parallax-direction/-vertical/index.md#-739389684%2FProperties%2F1943965043): [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html) |

## Functions

| Name | Summary |
|---|---|
| [valueOf](value-of.md) | [common]<br>fun [valueOf](value-of.md)(value: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html)): [ConveyDesignMotion](index.md)<br>Returns the enum constant of this type with the specified name. The string must match exactly an identifier used to declare an enum constant in this type. (Extraneous whitespace characters are not permitted.) |
| [values](values.md) | [common]<br>fun [values](values.md)(): [Array](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-array/index.html)&lt;[ConveyDesignMotion](index.md)&gt;<br>Returns an array containing the constants of this enum type, in the order they're declared. |