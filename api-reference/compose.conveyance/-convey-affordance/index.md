//[convey](../../../index.md)/[compose.conveyance](../index.md)/[ConveyAffordance](index.md)

# ConveyAffordance

sealed interface [ConveyAffordance](index.md)

Self-revealing interactivity.

An affordance is a property of an object that reveals how it can be used. A door handle affords pulling. A button affords pressing. In UI, we cannot rely on physical form — we must signal affordance through behavior.

The Manifesto says: &quot;Design should teach users what to do simply by being used.&quot; [ConveyAffordance](index.md) makes elements teach their own interactivity, once, without help text, without onboarding overlays, without tooltips that appear on hover.

The element moves. The movement demonstrates what happens when you interact. Then it stops, because the user has learned. It does not repeat the lesson.

This is the difference between compassionate design and patronizing design: compassionate design teaches once and trusts. Patronizing design never stops explaining.

Affordance types:

[ConveyAffordance.None](-none/index.md) — No self-revelation. Use for elements whose affordance is structurally obvious (e.g., a text field, a slider with visible thumb).

[ConveyAffordance.PressHint](-press-hint/index.md) — On first composition, the element performs a subtle scale-down and recovery, demonstrating pressability. Plays once.

[ConveyAffordance.SwipeHint](-swipe-hint/index.md) — On first composition, the element translates slightly in the swipe direction and recovers. Plays once.

[ConveyAffordance.DragHint](-drag-hint/index.md) — A gentle float that implies the element can be grabbed. Plays until the user first interacts, then never again.

[ConveyAffordance.ExpandHint](-expand-hint/index.md) — The element breathes slightly larger, implying it can be expanded. Plays once.

#### Inheritors

| |
|---|
| [None](-none/index.md) |
| [PressHint](-press-hint/index.md) |
| [SwipeHint](-swipe-hint/index.md) |
| [DragHint](-drag-hint/index.md) |
| [ExpandHint](-expand-hint/index.md) |

## Types

| Name | Summary |
|---|---|
| [DragHint](-drag-hint/index.md) | [common]<br>data class [DragHint](-drag-hint/index.md)(val amplitudeDp: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html) = 4.0f) : [ConveyAffordance](index.md) |
| [ExpandHint](-expand-hint/index.md) | [common]<br>data class [ExpandHint](-expand-hint/index.md)(val scale: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html) = 1.06f, val delay: [Long](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-long/index.html) = 500) : [ConveyAffordance](index.md) |
| [None](-none/index.md) | [common]<br>data object [None](-none/index.md) : [ConveyAffordance](index.md) |
| [PressHint](-press-hint/index.md) | [common]<br>data class [PressHint](-press-hint/index.md)(val scale: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html) = 0.92f, val delay: [Long](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-long/index.html) = 400, val meaning: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html) = &quot;confirm&quot;) : [ConveyAffordance](index.md) |
| [SwipeHint](-swipe-hint/index.md) | [common]<br>data class [SwipeHint](-swipe-hint/index.md)(val directionDp: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html) = 20.0f, val horizontal: [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html) = true, val delay: [Long](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-long/index.html) = 600) : [ConveyAffordance](index.md) |