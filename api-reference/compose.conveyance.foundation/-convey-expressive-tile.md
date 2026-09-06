//[convey](../../index.md)/[compose.conveyance.foundation](index.md)/[ConveyExpressiveTile](-convey-expressive-tile.md)

# ConveyExpressiveTile

[expressiveShape]\
fun [ConveyExpressiveTile](-convey-expressive-tile.md)(label: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html), shapeName: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html), modifier: ERROR CLASS: Symbol not found for Modifier = Modifier, subtitle: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html)? = null, weight: [ConveyWeight](../compose.conveyance/-convey-weight/index.md) = ConveyWeight.Secondary, onClick: () -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html)? = null)

A rectangular [ConveyExpressiveShape](../compose.conveyance.tokens/-convey-expressive-shape/index.md)-clipped tile with [label](-convey-expressive-tile.md) and an optional [subtitle](-convey-expressive-tile.md) beneath it — the same title+detail two-line form `conveyance-h2g2`'s own record tile offers, in M3's real type scale. Ported from `conveyance-expressive`'s own `TitleTile` template (`expressive.tile.title`).