//[convey](../../../index.md)/[compose.conveyance.foundation](../index.md)/[ConveyOfferPhase](index.md)

# ConveyOfferPhase

[common]\
enum [ConveyOfferPhase](index.md) : [Enum](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-enum/index.html)&lt;[ConveyOfferPhase](index.md)&gt; 

The states an offered act moves through. One element renders all of them, via [ConveyStateHost](../-convey-state-host.md) — there is no separate spinner spawned for [Progress](-progress/index.md), no separate toast for [Success](-success/index.md).

## Entries

| | |
|---|---|
| [Invite](-invite/index.md) | [common]<br>[Invite](-invite/index.md)<br>Waiting to be invoked. |
| [Progress](-progress/index.md) | [common]<br>[Progress](-progress/index.md)<br>Engaged; the underlying work is in flight. Pair with [ConveyYield](../-convey-yield/index.md) inside content for the deformation itself — [ConveyOffer](../-convey-offer.md) only owns which phase is showing, not how it looks. |
| [Success](-success/index.md) | [common]<br>[Success](-success/index.md)<br>The act completed. |
| [Failure](-failure/index.md) | [common]<br>[Failure](-failure/index.md)<br>The act failed. Re-invocable, same as [Invite](-invite/index.md). |
| [Interrupted](-interrupted/index.md) | [common]<br>[Interrupted](-interrupted/index.md)<br>The act was cancelled mid-[Progress](-progress/index.md) via [ConveyOffer](../-convey-offer.md)'s `onInterrupt`. |

## Properties

| Name | Summary |
|---|---|
| [entries](entries.md) | [common]<br>val [entries](entries.md): [EnumEntries](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.enums/-enum-entries/index.html)&lt;[ConveyOfferPhase](index.md)&gt;<br>Returns a representation of an immutable list of all enum entries, in the order they're declared. |
| [name](../-convey-parallax-direction/-vertical/index.md#-372974862%2FProperties%2F1943965043) | [common]<br>expect val [name](../-convey-parallax-direction/-vertical/index.md#-372974862%2FProperties%2F1943965043): [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html) |
| [ordinal](../-convey-parallax-direction/-vertical/index.md#-739389684%2FProperties%2F1943965043) | [common]<br>expect val [ordinal](../-convey-parallax-direction/-vertical/index.md#-739389684%2FProperties%2F1943965043): [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html) |

## Functions

| Name | Summary |
|---|---|
| [valueOf](value-of.md) | [common]<br>fun [valueOf](value-of.md)(value: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html)): [ConveyOfferPhase](index.md)<br>Returns the enum constant of this type with the specified name. The string must match exactly an identifier used to declare an enum constant in this type. (Extraneous whitespace characters are not permitted.) |
| [values](values.md) | [common]<br>fun [values](values.md)(): [Array](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-array/index.html)&lt;[ConveyOfferPhase](index.md)&gt;<br>Returns an array containing the constants of this enum type, in the order they're declared. |