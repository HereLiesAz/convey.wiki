//[convey](../../index.md)/[compose.conveyance.foundation](index.md)/[ConveyMigration](-convey-migration.md)

# ConveyMigration

[common]\

@[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)

fun [ConveyMigration](-convey-migration.md)(isEmpty: [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html), modifier: [Modifier](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.html) = Modifier, cornerAlignment: [Alignment](https://developer.android.com/reference/kotlin/androidx/compose/ui/Alignment.html) = Alignment.BottomEnd, fullSize: [Dp](https://developer.android.com/reference/kotlin/androidx/compose/ui/unit/Dp.html) = 96.dp, compactSize: [Dp](https://developer.android.com/reference/kotlin/androidx/compose/ui/unit/Dp.html) = ConveySize.Component.Fab, contentPadding: [Dp](https://developer.android.com/reference/kotlin/androidx/compose/ui/unit/Dp.html) = 16.dp, grammar: [ConveyGrammar](../compose.conveyance/-convey-grammar/index.md) = LocalConveyGrammar.current, content: @[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)[BoxScope](https://developer.android.com/reference/kotlin/androidx/compose/foundation/layout/BoxScope.html).() -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html), creationControl: @[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)(size: [Dp](https://developer.android.com/reference/kotlin/androidx/compose/ui/unit/Dp.html)) -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html))

The framework's replacement for empty-state illustrations and their explanatory paragraphs.

An empty collection does not display a message about being empty. It displays its creation control, at full size, in the center of the space the collection will occupy. When the first subject is created, that control performs `Create` — and then travels to the corner position where it will live from now on, and shrinks into it.

In one motion, with no words, a person learns: what this space is for, how to fill it, and where the button will be for the rest of their life with this product. One element does the job of an illustration, a paragraph, and a FAB — because it is the same element throughout, not three things swapped for each other.

```kotlin
ConveyMigration(
    isEmpty = notes.isEmpty(),
    cornerAlignment = Alignment.BottomEnd,
    content = {
        LazyColumn { items(notes, key = { it.id }) { NoteRow(it) } }
    },
    creationControl = { size ->
        FloatingActionButton(onClick = { createNote() }, modifier = Modifier.size(size)) {
            Icon(Icons.Default.Add, contentDescription = null)
        }
    },
)
```

#### Parameters

common

| | |
|---|---|
| isEmpty | Whether the collection currently has zero subjects. `true` keeps [creationControl](-convey-migration.md) centered and full-size; `false` relocates it to [cornerAlignment](-convey-migration.md) at [compactSize](-convey-migration.md) and shows [content](-convey-migration.md). |
| cornerAlignment | Where [creationControl](-convey-migration.md) lives once the collection has content — its permanent position, e.g. [Alignment.BottomEnd](https://developer.android.com/reference/kotlin/androidx/compose/ui/Alignment.Companion.html#bottomend) for a FAB-style corner. |
| fullSize | [creationControl](-convey-migration.md)'s size while the collection is empty. |
| compactSize | [creationControl](-convey-migration.md)'s size once it has relocated. |
| grammar | Motion vocabulary. Uses the &quot;navigate&quot; meaning for the relocation — it IS a move to a new place — and &quot;morph&quot; for the size change. |
| content | The collection itself, shown once [isEmpty](-convey-migration.md) is false. |
| creationControl | The single element that is both the empty-state invitation and the permanent creation affordance. Receives the currently animated size to apply via its own `Modifier.size`. |