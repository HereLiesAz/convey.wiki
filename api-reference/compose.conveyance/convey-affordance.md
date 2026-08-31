//[convey](../../index.md)/[compose.conveyance](index.md)/[conveyAffordance](convey-affordance.md)

# conveyAffordance

[common]\

@[Stable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Stable.html)

fun [Modifier](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.html).[conveyAffordance](convey-affordance.md)(affordance: [ConveyAffordance](-convey-affordance/index.md), key: [Any](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-any/index.html) = Unit, grammar: [ConveyGrammar](-convey-grammar/index.md) = ConveyGrammar.Default): [Modifier](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.html)

Applies a [ConveyAffordance](-convey-affordance/index.md) to a composable.

The [key](convey-affordance.md) parameter controls when the affordance replays. When [key](convey-affordance.md) changes, the element treats itself as new and may perform the hint again. This is useful for persistent elements that take on new roles (e.g., a button that becomes the primary action on a new step of a flow — it should demonstrate itself again).

```kotlin
FloatingActionButton(
    modifier = Modifier.conveyAffordance(
        ConveyAffordance.PressHint(delay = 800L)
    ),
    onClick = { openCompose() }
)
```