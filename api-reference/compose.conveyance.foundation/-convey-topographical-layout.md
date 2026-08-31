//[convey](../../index.md)/[compose.conveyance.foundation](index.md)/[ConveyTopographicalLayout](-convey-topographical-layout.md)

# ConveyTopographicalLayout

[common]\

@[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)

fun [ConveyTopographicalLayout](-convey-topographical-layout.md)(text: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html), path: [ConveyTopographicalPath](-convey-topographical-path/index.md), style: [TextStyle](https://developer.android.com/reference/kotlin/androidx/compose/ui/text/TextStyle.html) = TextStyle.Default, modifier: [Modifier](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.html) = Modifier)

A sentence laid out by a procedural [ConveyTopographicalPath](-convey-topographical-path/index.md) instead of ordinary text flow — static, non-animated positioning where the sentence's own physical arrangement on the page IS the meaning, exactly as concrete poetry uses layout instead of motion.

This overload takes the shape explicitly. For a sentence that should pick its own shape from its own verb, use the other [ConveyTopographicalLayout](-convey-topographical-layout.md) overload below.

#### Parameters

common

| | |
|---|---|
| text | The sentence. Split on whitespace; each word is placed independently by [path](-convey-topographical-layout.md). |

[common]\

@[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)

fun [ConveyTopographicalLayout](-convey-topographical-layout.md)(text: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html), style: [TextStyle](https://developer.android.com/reference/kotlin/androidx/compose/ui/text/TextStyle.html) = TextStyle.Default, modifier: [Modifier](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.html) = Modifier)

The procedural version: [text](-convey-topographical-layout.md)'s own verb is looked up ([ConveyVerbLexicon.topographicalCategory](../compose.conveyance/-convey-verb-lexicon/topographical-category.md), with [text](-convey-topographical-layout.md) itself as disambiguating context) to pick a [ConveyTopographicalPaths](-convey-topographical-paths/index.md) shape automatically. A sentence whose verb suggests no category (most sentences) renders as ordinary flowing [Text](https://developer.android.com/reference/kotlin/androidx/compose/material3/package-summary.html) instead — this composable decides for itself whether the sentence's own geometry deserves a shape; it does not apply one blindly.

```kotlin
ConveyTopographicalLayout("The leaves fell to the ground")   // -> descent staircase
ConveyTopographicalLayout("The crowd scattered in panic")    // -> outward spiral
ConveyTopographicalLayout("The wolves surrounded the camp")  // -> a ring
ConveyTopographicalLayout("She walked to the store")         // -> ordinary text; no category
```