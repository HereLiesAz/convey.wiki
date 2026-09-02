//[convey](../../../index.md)/[compose.conveyance](../index.md)/[ConveyJob](index.md)

# ConveyJob

[common]\
enum [ConveyJob](index.md) : [Enum](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-enum/index.html)&lt;[ConveyJob](index.md)&gt; 

The jobs an element can do, per Part IV (&quot;Channel Economy&quot;) of the Conveyance Manifesto framework spec — see [conveyEmployment](../convey-employment.md).

## Entries

| | |
|---|---|
| [Invite](-invite/index.md) | [common]<br>[Invite](-invite/index.md)<br>Offers an act. |
| [Locate](-locate/index.md) | [common]<br>[Locate](-locate/index.md)<br>Tells you where you are. |
| [Progress](-progress/index.md) | [common]<br>[Progress](-progress/index.md)<br>Shows work happening. |
| [Report](-report/index.md) | [common]<br>[Report](-report/index.md)<br>Shows current state. |
| [Identify](-identify/index.md) | [common]<br>[Identify](-identify/index.md)<br>Distinguishes one subject from another. |
| [Group](-group/index.md) | [common]<br>[Group](-group/index.md)<br>Binds things together. |
| [Separate](-separate/index.md) | [common]<br>[Separate](-separate/index.md)<br>Marks a boundary. |
| [Warn](-warn/index.md) | [common]<br>[Warn](-warn/index.md)<br>Shows risk. |
| [Confirm](-confirm/index.md) | [common]<br>[Confirm](-confirm/index.md)<br>Shows work completed. |
| [Navigate](-navigate/index.md) | [common]<br>[Navigate](-navigate/index.md)<br>Moves you. |
| [Interrupt](-interrupt/index.md) | [common]<br>[Interrupt](-interrupt/index.md)<br>Stops what it started. |

## Properties

| Name | Summary |
|---|---|
| [entries](entries.md) | [common]<br>val [entries](entries.md): [EnumEntries](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.enums/-enum-entries/index.html)&lt;[ConveyJob](index.md)&gt;<br>Returns a representation of an immutable list of all enum entries, in the order they're declared. |
| [name](../../compose.conveyance.foundation/-convey-parallax-direction/-vertical/index.md#-372974862%2FProperties%2F1943965043) | [common]<br>expect val [name](../../compose.conveyance.foundation/-convey-parallax-direction/-vertical/index.md#-372974862%2FProperties%2F1943965043): [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html) |
| [ordinal](../../compose.conveyance.foundation/-convey-parallax-direction/-vertical/index.md#-739389684%2FProperties%2F1943965043) | [common]<br>expect val [ordinal](../../compose.conveyance.foundation/-convey-parallax-direction/-vertical/index.md#-739389684%2FProperties%2F1943965043): [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html) |

## Functions

| Name | Summary |
|---|---|
| [valueOf](value-of.md) | [common]<br>fun [valueOf](value-of.md)(value: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html)): [ConveyJob](index.md)<br>Returns the enum constant of this type with the specified name. The string must match exactly an identifier used to declare an enum constant in this type. (Extraneous whitespace characters are not permitted.) |
| [values](values.md) | [common]<br>fun [values](values.md)(): [Array](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-array/index.html)&lt;[ConveyJob](index.md)&gt;<br>Returns an array containing the constants of this enum type, in the order they're declared. |