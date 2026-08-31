//[convey](../../index.md)/[compose.conveyance](index.md)/[conveyLongPress](convey-long-press.md)

# conveyLongPress

[common]\
fun [Modifier](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.html).[conveyLongPress](convey-long-press.md)(durationMs: [Long](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-long/index.html) = 600, initiationDelay: [Long](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-long/index.html) = 120, progressColor: [Color](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Color.html) = Color.White.copy(alpha = 0.7f), onLongPress: () -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html)): [Modifier](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.html)

Long press with progressive disclosure.

The Manifesto's construction zone analogy: a well-placed indicator does more than miles of text labels. The progress arc on a long-press button tells the user exactly how much longer to hold — no tooltip, no label, no text.

The progress is drawn as an arc around the element's center. It appears only after [initiationDelay](convey-long-press.md) — the first few milliseconds feel like a normal tap, so accidental long-presses don't trigger the affordance.

#### Parameters

common

| | |
|---|---|
| durationMs | How long the user must hold before [onLongPress](convey-long-press.md) fires. |
| initiationDelay | How long before the progress arc appears. Prevents flicker on taps. |
| progressColor | Color of the progress arc. |
| onLongPress | Called when the user holds for [durationMs](convey-long-press.md) milliseconds. |