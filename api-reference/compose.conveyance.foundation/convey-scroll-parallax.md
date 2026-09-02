//[convey](../../index.md)/[compose.conveyance.foundation](index.md)/[conveyScrollParallax](convey-scroll-parallax.md)

# conveyScrollParallax

[common]\
fun [Modifier](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.html).[conveyScrollParallax](convey-scroll-parallax.md)(direction: [ConveyParallaxDirection](-convey-parallax-direction/index.md), viewportCoordinates: () -&gt; [LayoutCoordinates](https://developer.android.com/reference/kotlin/androidx/compose/ui/layout/LayoutCoordinates.html)?, distancePx: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html), entranceZoneFraction: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html) = ConveyScrollParallax.DEFAULT_ENTRANCE_ZONE_FRACTION): [Modifier](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.html)

Applies §12.5's scroll-linked entrance: as this element's live position (tracked via [onGloballyPositioned](https://developer.android.com/reference/kotlin/androidx/compose/ui/layout/package-summary.html), which Compose re-invokes on every scroll-driven layout pass) crosses into [viewportCoordinates](convey-scroll-parallax.md)'s entrance zone, it translates in from [distancePx](convey-scroll-parallax.md) along [direction](convey-scroll-parallax.md) and settles to identity. The position reads happen inside [androidx.compose.ui.graphics.graphicsLayer](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/package-summary.html)'s draw-phase lambda rather than the composable's own body, so a scroll gesture re-layers the affected elements without recomposing them — the standard Compose pattern for a smooth, per-frame scroll-linked visual effect.

#### Parameters

common

| | |
|---|---|
| viewportCoordinates | the scrolling container's own [LayoutCoordinates](https://developer.android.com/reference/kotlin/androidx/compose/ui/layout/LayoutCoordinates.html) (captured via its own `onGloballyPositioned`, outside the scrolled content) — not the item's own coordinates. |