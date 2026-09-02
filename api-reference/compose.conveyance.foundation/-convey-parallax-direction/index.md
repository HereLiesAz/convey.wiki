//[convey](../../../index.md)/[compose.conveyance.foundation](../index.md)/[ConveyParallaxDirection](index.md)

# ConveyParallaxDirection

[common]\
enum [ConveyParallaxDirection](index.md) : [Enum](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-enum/index.html)&lt;[ConveyParallaxDirection](index.md)&gt; 

The scroll-linked-animation infrastructure Part XII (§12.5, &quot;The Body Block&quot;) of the Conveyance Manifesto calls for — neither Compose nor this library has a native primitive for continuously mapping scroll position to a transform (the closest analog CSS has, `scroll-timeline`, has no Compose counterpart). This is genuinely new infrastructure, not a wrapper over something that already existed.

Which axis a [conveyScrollParallax](../convey-scroll-parallax.md) entrance travels along, per §12.5's role-directed rule (a `Paragraph` enters horizontally, a `Quote` vertically).

## Entries

| | |
|---|---|
| [Horizontal](-horizontal/index.md) | [common]<br>[Horizontal](-horizontal/index.md) |
| [Vertical](-vertical/index.md) | [common]<br>[Vertical](-vertical/index.md) |

## Properties

| Name | Summary |
|---|---|
| [entries](entries.md) | [common]<br>val [entries](entries.md): [EnumEntries](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.enums/-enum-entries/index.html)&lt;[ConveyParallaxDirection](index.md)&gt;<br>Returns a representation of an immutable list of all enum entries, in the order they're declared. |
| [name](-vertical/index.md#-372974862%2FProperties%2F1943965043) | [common]<br>expect val [name](-vertical/index.md#-372974862%2FProperties%2F1943965043): [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html) |
| [ordinal](-vertical/index.md#-739389684%2FProperties%2F1943965043) | [common]<br>expect val [ordinal](-vertical/index.md#-739389684%2FProperties%2F1943965043): [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html) |

## Functions

| Name | Summary |
|---|---|
| [valueOf](value-of.md) | [common]<br>fun [valueOf](value-of.md)(value: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html)): [ConveyParallaxDirection](index.md)<br>Returns the enum constant of this type with the specified name. The string must match exactly an identifier used to declare an enum constant in this type. (Extraneous whitespace characters are not permitted.) |
| [values](values.md) | [common]<br>fun [values](values.md)(): [Array](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-array/index.html)&lt;[ConveyParallaxDirection](index.md)&gt;<br>Returns an array containing the constants of this enum type, in the order they're declared. |