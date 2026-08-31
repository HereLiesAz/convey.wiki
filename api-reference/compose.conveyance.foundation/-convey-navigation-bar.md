//[convey](../../index.md)/[compose.conveyance.foundation](index.md)/[ConveyNavigationBar](-convey-navigation-bar.md)

# ConveyNavigationBar

[common]\

@[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)

fun &lt;[T](-convey-navigation-bar.md)&gt; [ConveyNavigationBar](-convey-navigation-bar.md)(destinations: [List](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.collections/-list/index.html)&lt;[T](-convey-navigation-bar.md)&gt;, selected: [T](-convey-navigation-bar.md), onSelect: ([T](-convey-navigation-bar.md)) -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html), modifier: [Modifier](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.html) = Modifier, grammar: [ConveyGrammar](../compose.conveyance/-convey-grammar/index.md) = LocalConveyGrammar.current, height: [Dp](https://developer.android.com/reference/kotlin/androidx/compose/ui/unit/Dp.html) = ConveySize.Component.NavigationBar, color: [Color](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Color.html) = ConveyColor.SurfaceContainer, icon: @[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)(destination: [T](-convey-navigation-bar.md), selected: [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html)) -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html), label: @[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)(destination: [T](-convey-navigation-bar.md), selected: [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html)) -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html))

Bottom (or rail) navigation among a small, fixed set of destinations, with the same sliding- indicator principle as [ConveySegmentedControl](-convey-segmented-control.md): which destination is current is shown by one persistent pill moving to sit behind the selected icon, not by separately recoloring each destination in place.

```kotlin
ConveyNavigationBar(
    destinations = Destination.entries,
    selected = current,
    onSelect = { current = it },
    icon = { dest, selected -> Icon(dest.icon, contentDescription = null,
        tint = if (selected) ConveyColor.OnSecondaryContainer else ConveyColor.OnSurfaceVariant) },
    label = { dest, _ -> Text(dest.label, style = MaterialTheme.typography.labelSmall) },
)
```