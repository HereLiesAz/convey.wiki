//[convey](../../index.md)/[compose.conveyance](index.md)/[conveyTransform](convey-transform.md)

# conveyTransform

[common]\
fun [Modifier](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.html).[conveyTransform](convey-transform.md)(grammar: [ConveyGrammar](-convey-grammar/index.md) = ConveyGrammar.Default, block: @[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)[ConveyTransformScope](-convey-transform-scope/index.md).() -&gt; [Modifier](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.html)): [Modifier](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.html)

DSL entry point for composing multiple transforms.

```kotlin
Button(
    modifier = Modifier.conveyTransform {
        scaleOnPress()
        liftOnHover(elevation = 8.dp)
    }
)
```