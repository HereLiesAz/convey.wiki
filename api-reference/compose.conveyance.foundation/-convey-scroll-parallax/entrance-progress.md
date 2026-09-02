//[convey](../../../index.md)/[compose.conveyance.foundation](../index.md)/[ConveyScrollParallax](index.md)/[entranceProgress](entrance-progress.md)

# entranceProgress

[common]\
fun [entranceProgress](entrance-progress.md)(itemTopInViewport: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html), viewportHeight: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html), entranceZoneFraction: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html) = DEFAULT_ENTRANCE_ZONE_FRACTION): [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html)

0 when [itemTopInViewport](entrance-progress.md) sits at or below the bottom of the entrance zone (not yet entered), 1 once it has crossed entirely into the settled zone above it, linear in between. Linear, not eased — matches the rest of the framework's preference for a legible, literal relationship between the input (scroll position) and the output (progress) over a stylized curve. [itemTopInViewport](entrance-progress.md) is the item's top edge measured downward from the viewport's own top edge (negative once the item has scrolled above the viewport entirely).