//[convey](../../index.md)/[compose.conveyance.foundation](index.md)/[ConveyFab](-convey-fab.md)

# ConveyFab

[common]\

@[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)

fun [ConveyFab](-convey-fab.md)(expanded: [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html), onToggle: () -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html), color: [Color](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Color.html) = ConveyColor.Primary, contentColor: [Color](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Color.html) = ConveyColor.OnPrimary, collapsedSize: [Dp](https://developer.android.com/reference/kotlin/androidx/compose/ui/unit/Dp.html) = ConveySize.Component.Fab, expandedWidth: [Dp](https://developer.android.com/reference/kotlin/androidx/compose/ui/unit/Dp.html) = 240.dp, expandedHeight: [Dp](https://developer.android.com/reference/kotlin/androidx/compose/ui/unit/Dp.html) = Dp.Unspecified, collapsedShape: [Shape](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Shape.html) = ConveyShape.Circle, expandedShape: [Shape](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Shape.html) = ConveyShape.ExtraLarge, grammar: [ConveyGrammar](../compose.conveyance/-convey-grammar/index.md) = LocalConveyGrammar.current, modifier: [Modifier](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.html) = Modifier, collapsedIcon: @[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)() -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html), actions: [List](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.collections/-list/index.html)&lt;[ConveyFabAction](-convey-fab-action/index.md)&gt; = emptyList())

The morphing FAB — the canonical Conveyance hero element.

The Manifesto's central example: &quot;A FAB expanding into a menu doesn't just look alive — it shows you what just happened and where to go next.&quot;

[ConveyFab](-convey-fab.md) is not a FAB that spawns a bottom sheet. It IS the bottom sheet. When expanded, the FAB's own bounds grow to contain the actions. The user sees one element that contains different amounts of information. The expansion teaches: &quot;everything you saw is still here, and there is more.&quot;

This is the difference between Conveyance and conventional modal overlays: a modal replaces the surface. The ConveyFab extends it. The user never loses track of where they were. The element teaches its own range.

Implementation:

- 
   Collapsed: Circle, [collapsedSize](-convey-fab.md), shows [collapsedIcon](-convey-fab.md)
- 
   Expanded: [expandedShape](-convey-fab.md), [expandedWidth](-convey-fab.md) × [expandedHeight](-convey-fab.md), shows [actions](-convey-fab.md)
- 
   Morphs use the &quot;morph&quot; grammar meaning between these two states
- 
   Icon rotates to signal state (+ → × or custom)

```kotlin
var fabExpanded by remember { mutableStateOf(false) }

ConveyFab(
    expanded = fabExpanded,
    onToggle = { fabExpanded = !fabExpanded },
    color = ConveyColor.Primary,
    contentColor = ConveyColor.OnPrimary,
    actions = listOf(
        ConveyFabAction("New note",    Icons.Default.Edit,     { createNote() }),
        ConveyFabAction("New folder",  Icons.Default.Folder,   { createFolder() }),
        ConveyFabAction("Import file", Icons.Default.Upload,   { importFile() }),
    ),
)
```