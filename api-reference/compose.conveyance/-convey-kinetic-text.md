//[convey](../../index.md)/[compose.conveyance](index.md)/[ConveyKineticText](-convey-kinetic-text.md)

# ConveyKineticText

[common]\

@[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)

fun [ConveyKineticText](-convey-kinetic-text.md)(text: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html), idle: [ConveyLife](-convey-life/index.md) = ConveyLife.None, staggerMs: [Long](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-long/index.html) = 90, triggerKey: [Any](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-any/index.html) = 0, burstMeaning: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html) = &quot;delight&quot;, peakBurstScale: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html) = 1.4f, grammar: [ConveyGrammar](-convey-grammar/index.md) = LocalConveyGrammar.current, style: [TextStyle](https://developer.android.com/reference/kotlin/androidx/compose/ui/text/TextStyle.html) = TextStyle.Default, modifier: [Modifier](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.html) = Modifier, onClick: () -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html)? = null)

Text is a composable, not a label.

Every other element in this library carries the grammar — shape, color, and hierarchy are never just &quot;styling,&quot; they are signals. Type has been the one exception: most Compose surfaces treat [Text](https://developer.android.com/reference/kotlin/androidx/compose/material3/package-summary.html) as inert content dropped into a layout. [ConveyKineticText](-convey-kinetic-text.md) closes that gap. A headline is not less alive than a FAB; it has simply never been asked to demonstrate it.

Each glyph gets its own [ConveyLife](-convey-life/index.md) via phasePerGlyph — a word breathing in unison is one puppet; a word whose letters breathe out of phase is a colony. That distinction is not decorative, it is the same &quot;resourceful minimalism&quot; argument the Manifesto makes for every other element: don't animate the container when animating the parts says more.

On onGlyphTrigger (typically a tap), each glyph plays its [ConveyLife.Burst](-convey-life/-burst/index.md) meaning staggered by [staggerMs](-convey-kinetic-text.md) — a wave passing left to right, not a simultaneous flash. That stagger IS the message for a burst: &quot;this word noticed you, one letter at a time.&quot;

```kotlin
var struck by remember { mutableStateOf(0) }

ConveyKineticText(
    text = "KINETIC",
    idle = ConveyLife.Wobble(period = 4500L),
    staggerMs = 90L,
    triggerKey = struck,
    onClick = { struck++ },
    style = MaterialTheme.typography.displayMedium,
)
```

#### Parameters

common

| | |
|---|---|
| text | The word or phrase. Each character becomes its own [conveyLife](convey-life.md) scope. |
| idle | The continuous per-glyph motion. [ConveyLife.None](-convey-life/-none/index.md) for text that should sit still until struck — stillness is itself a valid, deliberate signal (see LIBRARY.md: not every element must move to prove it's alive; some communicate by refusing to fidget). |
| staggerMs | Delay between each glyph's phase and, on trigger, its burst. 0 = unison. |
| triggerKey | Any value; changing it plays [burstMeaning](-convey-kinetic-text.md) across all glyphs, staggered. |
| burstMeaning | Grammar entry for the triggered burst. Defaults to &quot;delight&quot; — reserve it, per the grammar's own rule, for moments that deserve peak expressiveness. |
| onClick | Optional; when present the text becomes interactive chrome, not prose. |