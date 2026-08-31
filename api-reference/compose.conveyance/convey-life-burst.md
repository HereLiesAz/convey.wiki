//[convey](../../index.md)/[compose.conveyance](index.md)/[conveyLifeBurst](convey-life-burst.md)

# conveyLifeBurst

[common]\

@[Stable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Stable.html)

fun [Modifier](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.html).[conveyLifeBurst](convey-life-burst.md)(trigger: [Any](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-any/index.html), peakScale: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html) = 1.35f, grammar: [ConveyGrammar](-convey-grammar/index.md) = ConveyGrammar.Default, meaning: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html) = &quot;delight&quot;): [Modifier](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.html)

Plays [ConveyLife.Burst](-convey-life/-burst/index.md)'s declared grammar meaning once, driven by [trigger](convey-life-burst.md) changing. Compose this after [conveyLife](convey-life.md) so the burst reads as an amplification of the idle motion, not a replacement for it.

```kotlin
var pulses by remember { mutableStateOf(0) }
Modifier
    .conveyLife(ConveyLife.Breathe())
    .conveyLifeBurst(trigger = pulses, peakScale = 1.4f)
```