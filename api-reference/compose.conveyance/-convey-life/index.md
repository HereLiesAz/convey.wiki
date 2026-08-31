//[convey](../../../index.md)/[compose.conveyance](../index.md)/[ConveyLife](index.md)

# ConveyLife

sealed interface [ConveyLife](index.md)

Continuous idle motion for chrome that should never look inert.

[ConveyAffordance](../-convey-affordance/index.md) teaches once, then stops — that is correct for a control the user is about to touch. But some elements are not controls. A live counter, a status badge, a presence indicator: these are not teaching interactivity, they are reporting that the system is alive right now. [ConveyLife](index.md) is that second category, made structural.

The Manifesto's physics-first stance applies here too: idle motion is not a canned &quot;pulse&quot; you bolt onto anything. Each profile below has a distinct amplitude/period signature so that two different [ConveyLife](index.md) profiles never read as the same thing moving. If you need a new idle behavior, add a profile — do not tune an existing one until it means something else.

Unlike [ConveyAffordance](../-convey-affordance/index.md), [ConveyLife](index.md) never stops on its own. Stop it explicitly (e.g. by removing the modifier, or driving enabled to false) when the thing it represents actually goes quiet — a badge that breathes forever after its subject has gone offline is a lie the UI is telling.

```kotlin
Badge(
    modifier = Modifier.conveyLife(ConveyLife.Breathe(period = 2600L)),
) { Text("LIVE") }
```

#### Inheritors

| |
|---|
| [None](-none/index.md) |
| [Breathe](-breathe/index.md) |
| [Twinkle](-twinkle/index.md) |
| [Wobble](-wobble/index.md) |
| [Burst](-burst/index.md) |

## Types

| Name | Summary |
|---|---|
| [Breathe](-breathe/index.md) | [common]<br>data class [Breathe](-breathe/index.md)(val period: [Long](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-long/index.html) = 2600, val peakScale: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html) = 1.12f, val minOpacity: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html) = 0.82f) : [ConveyLife](index.md)<br>Gentle scale/opacity breathing. Communicates: &quot;present, unhurried.&quot; |
| [Burst](-burst/index.md) | [common]<br>data class [Burst](-burst/index.md)(val meaning: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html) = &quot;delight&quot;) : [ConveyLife](index.md)<br>A one-shot amplified motion, played on demand via [Modifier.conveyLifeBurst](../convey-life-burst.md) rather than continuously — for the &quot;delight&quot; moment when a living element is deliberately struck (tapped, achieved, completed). Composes on top of any idle [ConveyLife](index.md) profile. |
| [None](-none/index.md) | [common]<br>data object [None](-none/index.md) : [ConveyLife](index.md)<br>No idle motion. The element is chrome, not a living indicator. |
| [Twinkle](-twinkle/index.md) | [common]<br>data class [Twinkle](-twinkle/index.md)(val period: [Long](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-long/index.html) = 2200, val minOpacity: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html) = 0.5f) : [ConveyLife](index.md)<br>Opacity + glow flicker, non-uniform. Communicates: &quot;distant, still transmitting.&quot; |
| [Wobble](-wobble/index.md) | [common]<br>data class [Wobble](-wobble/index.md)(val period: [Long](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-long/index.html) = 4500, val skewDegrees: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html) = 4.0f) : [ConveyLife](index.md)<br>Skew/scaleY tension, never settling fully. Communicates: &quot;under pressure, held.&quot; |