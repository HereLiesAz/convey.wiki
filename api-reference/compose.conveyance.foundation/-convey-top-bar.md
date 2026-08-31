//[convey](../../index.md)/[compose.conveyance.foundation](index.md)/[ConveyTopBar](-convey-top-bar.md)

# ConveyTopBar

[common]\

@[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)

fun [ConveyTopBar](-convey-top-bar.md)(title: @[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)() -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html), modifier: [Modifier](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.html) = Modifier, leading: @[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)() -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html)? = null, actions: @[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)[RowScope](https://developer.android.com/reference/kotlin/androidx/compose/foundation/layout/RowScope.html).() -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html) = {}, height: [Dp](https://developer.android.com/reference/kotlin/androidx/compose/ui/unit/Dp.html) = ConveySize.Component.TopAppBar, color: [Color](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Color.html) = ConveyColor.Surface, contentColor: [Color](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Color.html) = ConveyColor.OnSurface, titleWeight: [ConveyWeight](../compose.conveyance/-convey-weight/index.md) = ConveyWeight.Primary)

Structural chrome for a screen's top edge: a leading slot (typically back/menu), a weight-declared title, and a trailing action row. Deliberately thin — this is layout and hierarchy, not a new interaction pattern; the leading/action controls inside it should be ordinary pressable content (an icon button wired to [compose.conveyance.conveyPress](../compose.conveyance/convey-press.md), say), not something this composable invents its own version of.

```kotlin
ConveyTopBar(
    title = { Text("Inbox") },
    leading = { Icon(Icons.Default.Menu, contentDescription = null, modifier = Modifier.conveyPress(onClick = ::openDrawer)) },
    actions = { Icon(Icons.Default.Search, contentDescription = null, modifier = Modifier.conveyPress(onClick = ::search)) },
)
```

#### Parameters

common

| | |
|---|---|
| titleWeight | The title's position in the visual hierarchy. Defaults to [compose.conveyance.ConveyWeight.Primary](../compose.conveyance/-convey-weight/-primary/index.md) — a screen's title is rarely its Hero. |