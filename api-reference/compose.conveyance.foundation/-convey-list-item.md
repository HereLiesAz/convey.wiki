//[convey](../../index.md)/[compose.conveyance.foundation](index.md)/[ConveyListItem](-convey-list-item.md)

# ConveyListItem

[common]\

@[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)

fun [ConveyListItem](-convey-list-item.md)(title: @[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)() -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html), modifier: [Modifier](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.html) = Modifier, subtitle: @[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)() -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html)? = null, leading: @[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)() -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html)? = null, trailing: @[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)() -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html)? = null, weight: [ConveyWeight](../compose.conveyance/-convey-weight/index.md) = ConveyWeight.Secondary, minHeight: [Dp](https://developer.android.com/reference/kotlin/androidx/compose/ui/unit/Dp.html) = ConveySize.Component.ListItem, grammar: [ConveyGrammar](../compose.conveyance/-convey-grammar/index.md) = LocalConveyGrammar.current, onClick: () -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html)? = null)

A single row: the most common visual object in any product. One element carrying a leading slot (icon/avatar), a title, an optional subtitle, and a trailing slot (icon/action/value) -- weight-aware and grammar-driven, the same way every other Convey element is, rather than a bare `Row` a product has to re-assemble by hand on every screen.

```kotlin
ConveyListItem(
    title = { Text("Invoice #4021") },
    subtitle = { Text("Due in 3 days") },
    leading = { ConveyAvatar(name = "Acme Co") },
    trailing = { Text("$412.00") },
    onClick = { openInvoice() },
)
```

#### Parameters

common

| | |
|---|---|
| title | The item's primary label. Rendered at [compose.conveyance.tokens.ConveyColor.OnSurface](../compose.conveyance.tokens/-convey-color/-on-surface.md). |
| subtitle | Secondary detail beneath [title](-convey-list-item.md), if any. Rendered at [compose.conveyance.tokens.ConveyColor.OnSurfaceVariant](../compose.conveyance.tokens/-convey-color/-on-surface-variant.md). |
| leading | Content before the text column -- typically a [ConveyAvatar](-convey-avatar.md) or an icon. |
| trailing | Content after the text column -- typically a value, an icon, or a small control. |
| weight | This row's position in the visual hierarchy. See [compose.conveyance.ConveyWeight](../compose.conveyance/-convey-weight/index.md). |
| minHeight | The row's minimum height. Defaults to [ConveySize.Component.ListItem](../compose.conveyance.tokens/-convey-size/-component/-list-item.md); use [ConveySize.Component.ListItemSmall](../compose.conveyance.tokens/-convey-size/-component/-list-item-small.md)/`Large`/`XLarge` for denser or roomier lists. |
| onClick | If set, the row is pressable: ripple + press-scale feedback via [compose.conveyance.conveyRipple](../compose.conveyance/convey-ripple.md)/[compose.conveyance.conveyPress](../compose.conveyance/convey-press.md). If null, the row is inert -- caller is still responsible for [compose.conveyance.conveyInert](../compose.conveyance/convey-inert.md) if that's deliberate, per the audit story in [compose.conveyance.ConveyAffordance](../compose.conveyance/-convey-affordance/index.md). |