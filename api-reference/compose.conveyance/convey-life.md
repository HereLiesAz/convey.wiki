//[convey](../../index.md)/[compose.conveyance](index.md)/[conveyLife](convey-life.md)

# conveyLife

[common]\

@[Stable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Stable.html)

fun [Modifier](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.html).[conveyLife](convey-life.md)(profile: [ConveyLife](-convey-life/index.md), phaseOffset: [Long](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-long/index.html) = 0, enabled: [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html) = true): [Modifier](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.html)

Applies continuous idle motion described by [profile](convey-life.md). No-op for [ConveyLife.None](-convey-life/-none/index.md).

[phaseOffset](convey-life.md) staggers multiple elements sharing one profile (e.g. each letter of a word, each item in a live list) so they don't move in unison — synchronized idle motion reads as one puppet, staggered idle motion reads as several living things.