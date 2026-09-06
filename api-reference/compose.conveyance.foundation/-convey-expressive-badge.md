//[convey](../../index.md)/[compose.conveyance.foundation](index.md)/[ConveyExpressiveBadge](-convey-expressive-badge.md)

# ConveyExpressiveBadge

[expressiveShape]\
fun [ConveyExpressiveBadge](-convey-expressive-badge.md)(label: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html), shapeName: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html), modifier: ERROR CLASS: Symbol not found for Modifier = Modifier, weight: [ConveyWeight](../compose.conveyance/-convey-weight/index.md) = ConveyWeight.Secondary, size: ERROR CLASS: Symbol not found for androidx.compose.ui.unit.Dp = 64.dp, onClick: () -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html)? = null)

A static [ConveyExpressiveShape](../compose.conveyance.tokens/-convey-expressive-shape/index.md)-clipped badge, colored by [weight](-convey-expressive-badge.md) — the polygon-shape counterpart to ConveyBadge's circular dot/count indicator. Ported from [conveyance-expressive](https://github.com/HereLiesAz/conveyance-expressive)'s own `ShapeBadge` template (`expressive.badge.shape`), re-parametrized against this library's own [ConveyWeight](../compose.conveyance/-convey-weight/index.md)/[ConveyColor](../compose.conveyance.tokens/-convey-color/index.md) vocabulary rather than the `ComposableRequest`/`rank`-string indirection that library's `.azp` composable-manifest system calls for — convey composables take direct Kotlin parameters, not a generic request object.

#### Parameters

expressiveShape

| | |
|---|---|
| shapeName | A name [ConveyExpressiveShape.byName](../compose.conveyance.tokens/-convey-expressive-shape/by-name.md) resolves (`"cookie9Sided"`, `"heart"`, ...). Falls back to `circle` for an unrecognized name. |