//[convey](../../index.md)/[compose.conveyance.foundation](index.md)/[ConveyCard](-convey-card.md)

# ConveyCard

[common]\

@[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)

fun [ConveyCard](-convey-card.md)(modifier: [Modifier](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.html) = Modifier, weight: [ConveyWeight](../compose.conveyance/-convey-weight/index.md) = ConveyWeight.Secondary, elevation: [Dp](https://developer.android.com/reference/kotlin/androidx/compose/ui/unit/Dp.html) = ConveySize.Elevation.XSmall, shape: [Shape](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Shape.html) = ConveyShape.Medium, color: [Color](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Color.html) = ConveyColor.SurfaceContainer, minHeight: [Dp](https://developer.android.com/reference/kotlin/androidx/compose/ui/unit/Dp.html) = ConveySize.Component.CardMinHeight, grammar: [ConveyGrammar](../compose.conveyance/-convey-grammar/index.md) = LocalConveyGrammar.current, onClick: () -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html)? = null, content: @[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)() -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html))

A weight-aware container surface.

Per the channel table (Part IV of the framework spec), elevation is not a taste choice here — it carries a specific meaning: &quot;things that float can be dismissed; things that are flush cannot.&quot; [elevation](-convey-card.md) should say something true about this card, not just look nice: a card the person can swipe away or that sits above a modal-free flow floats; a card that's a fixed, permanent part of the layout (a settings section, a form group) sits flush at [compose.conveyance.tokens.ConveySize.Elevation.None](../compose.conveyance.tokens/-convey-size/-elevation/-none.md).

```kotlin
ConveyCard(
    elevation = ConveySize.Elevation.Small, // reversible: this card can be dismissed
    onClick = { openDetails() },
) {
    ConveyListItem(title = { Text("Recent activity") })
}
```

#### Parameters

common

| | |
|---|---|
| weight | This card's position in the visual hierarchy. See [ConveyWeight](../compose.conveyance/-convey-weight/index.md). |
| elevation | Shadow depth — see the doc above for what it actually communicates. Use [compose.conveyance.tokens.ConveySize.Elevation](../compose.conveyance.tokens/-convey-size/-elevation/index.md)'s tokens, not an arbitrary value. |
| shape | Corner shape. See [compose.conveyance.tokens.ConveyShape](../compose.conveyance.tokens/-convey-shape/index.md). |
| color | Background fill. |
| minHeight | Minimum height. Defaults to [compose.conveyance.tokens.ConveySize.Component.CardMinHeight](../compose.conveyance.tokens/-convey-size/-component/-card-min-height.md). |
| onClick | If set, the card is pressable: ripple + press-scale feedback, same as [ConveyListItem](-convey-list-item.md). If null, the card is a static container. |
| content | The card's content, laid out in a [Box](https://developer.android.com/reference/kotlin/androidx/compose/foundation/layout/package-summary.html) with [ConveySize.Medium](../compose.conveyance.tokens/-convey-size/-medium.md) padding. |