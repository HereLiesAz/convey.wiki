//[convey](../../index.md)/[compose.conveyance](index.md)/[conveySwipe](convey-swipe.md)

# conveySwipe

[common]\
fun [Modifier](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.html).[conveySwipe](convey-swipe.md)(direction: [SwipeDirection](-swipe-direction/index.md) = SwipeDirection.Horizontal, resistance: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html) = 0.4f, threshold: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html) = 0.5f, maxDrag: [Dp](https://developer.android.com/reference/kotlin/androidx/compose/ui/unit/Dp.html) = 120.dp, grammar: [ConveyGrammar](-convey-grammar/index.md) = ConveyGrammar.Default, onSwipe: ([SwipeDirection](-swipe-direction/index.md)) -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html)): [Modifier](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.html)

Drag with resistance — the element follows the pointer but pushes back.

Resistance teaches the user that the element CAN be dragged but does not want to be moved freely. It communicates: &quot;drag here is meaningful, not free-form.&quot;

This is used for dismissible items, reorderable lists, and swipe-to-action rows. The resistance factor maps gesture distance to visual offset non-linearly — small gestures produce almost no offset, large gestures produce moderate offset. This is honest: the offset shows effort without implying the action is easy.

#### Parameters

common

| | |
|---|---|
| direction | Which axis of drag is permitted. |
| resistance | How much the element resists. 1f = no resistance, 0.3f = very resistant. |
| threshold | Fraction of [maxDrag](convey-swipe.md) at which [onSwipe](convey-swipe.md) fires. |
| maxDrag | Maximum drag distance before clamping. |
| onSwipe | Called when the user drags past [threshold](convey-swipe.md) of [maxDrag](convey-swipe.md). |