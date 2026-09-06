//[convey](../../index.md)/[compose.conveyance.foundation](index.md)/[ConveyExpressiveCompoundBadge](-convey-expressive-compound-badge.md)

# ConveyExpressiveCompoundBadge

[expressiveShape]\
fun [ConveyExpressiveCompoundBadge](-convey-expressive-compound-badge.md)(label: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html), shapeName: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html), modifier: ERROR CLASS: Symbol not found for Modifier = Modifier, weight: [ConveyWeight](../compose.conveyance/-convey-weight/index.md) = ConveyWeight.Secondary)

A compound badge: a smaller accent [ConveyExpressiveShape](../compose.conveyance.tokens/-convey-expressive-shape/index.md) polygon peeking from behind the primary shape, drawn in a different [ConveyWeight](../compose.conveyance/-convey-weight/index.md)'s container than the primary's own — the layered-shape composition M3 Expressive's own reference material uses rather than a single polygon standing alone. Ported from `conveyance-expressive`'s own `CompoundBadge` template (`expressive.badge.compound`). The accent is always `burst` (or `spark` when the primary shape *is*`burst`, so the two are never identical) — a fixed choice, matching the original.