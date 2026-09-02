//[convey](../../../index.md)/[compose.conveyance.foundation](../index.md)/[ConveyScrollParallax](index.md)

# ConveyScrollParallax

[common]\
object [ConveyScrollParallax](index.md)

Pure, platform-independent math for §12.5's scroll-linked entrance. Kept free of any Composable/UI dependency so it is directly unit-testable, the same discipline [ConveyDesignSolver](../-convey-design-solver/index.md) follows.

## Properties

| Name | Summary |
|---|---|
| [DEFAULT_ENTRANCE_ZONE_FRACTION](-d-e-f-a-u-l-t_-e-n-t-r-a-n-c-e_-z-o-n-e_-f-r-a-c-t-i-o-n.md) | [common]<br>const val [DEFAULT_ENTRANCE_ZONE_FRACTION](-d-e-f-a-u-l-t_-e-n-t-r-a-n-c-e_-z-o-n-e_-f-r-a-c-t-i-o-n.md): [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html) = 0.5f<br>How much of the viewport's own height counts as the &quot;entering&quot; zone, measured up from its bottom edge. |

## Functions

| Name | Summary |
|---|---|
| [entranceProgress](entrance-progress.md) | [common]<br>fun [entranceProgress](entrance-progress.md)(itemTopInViewport: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html), viewportHeight: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html), entranceZoneFraction: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html) = DEFAULT_ENTRANCE_ZONE_FRACTION): [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html)<br>0 when [itemTopInViewport](entrance-progress.md) sits at or below the bottom of the entrance zone (not yet entered), 1 once it has crossed entirely into the settled zone above it, linear in between. Linear, not eased — matches the rest of the framework's preference for a legible, literal relationship between the input (scroll position) and the output (progress) over a stylized curve. [itemTopInViewport](entrance-progress.md) is the item's top edge measured downward from the viewport's own top edge (negative once the item has scrolled above the viewport entirely). |
| [translation](translation.md) | [common]<br>fun [translation](translation.md)(progress: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html), distance: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html)): [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html)<br>The entrance transform's magnitude at [progress](translation.md) — [distance](translation.md) at progress 0, 0 at progress 1. |