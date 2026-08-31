//[convey](../../index.md)/[compose.conveyance.foundation](index.md)/[ConveyEnter](-convey-enter.md)

# ConveyEnter

[common]\

@[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)

fun [ConveyEnter](-convey-enter.md)(key: [Any](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-any/index.html), registry: [ConveyOriginRegistry](-convey-origin-registry/index.md) = LocalConveyOriginRegistry.current, grammar: [ConveyGrammar](../compose.conveyance/-convey-grammar/index.md) = LocalConveyGrammar.current, modifier: [Modifier](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.html) = Modifier, content: @[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)() -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html))

Law 2 — Continuity: &quot;Nothing appears from nowhere and nothing goes nowhere.&quot;

If tapping a row opens a detail view, the row *becomes* the detail view. Cross-fades and teleports destroy the mental map a person builds of a system they have never seen; a destination cannot be declared without naming the element it grows out of.

[ConveyEnter](-convey-enter.md) is that declaration for navigation between composables/destinations, the way [ConveyMorphControl](-convey-morph-control.md) is it for one control becoming another and [ConveyMigration](-convey-migration.md) is it for an empty state's control becoming its permanent corner position. The element marked with [Modifier.conveyOrigin](convey-origin.md) records where it was on screen; the [ConveyEnter](-convey-enter.md) that follows it grows from that recorded position to fill its own space, instead of appearing from nowhere.

```kotlin
// In the list:
MessageRow(
    message,
    modifier = Modifier
        .conveyOrigin(message.id)
        .clickable { selected = message },
)

// In the destination:
selected?.let { message ->
    ConveyEnter(key = message.id) {
        MessageDetail(message)
    }
}
```

This is a scale/translate approximation of a shared-element transition — the destination's whole box grows from the origin element's last recorded bounds to its own, rather than a true per-element content morph. It has not been visually verified against a real display in the environment this was built in; try it on a real target before trusting the feel of it.

#### Parameters

common

| | |
|---|---|
| key | Identifies which origin to grow from. Must match the key passed to [Modifier.conveyOrigin](convey-origin.md) on the element that led here. |
| registry | Where origins are recorded. Defaults to the ambient one; only override this if [Modifier.conveyOrigin](convey-origin.md) elsewhere is also using a non-default registry. |
| grammar | Motion vocabulary. Uses the &quot;navigate&quot; meaning — this literally is one. |
| content | The destination's content. Composed once and grown into; it does not receive the animation progress, since [ConveyEnter](-convey-enter.md) applies it to the whole box, not per-element. |