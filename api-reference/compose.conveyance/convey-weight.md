//[convey](../../index.md)/[compose.conveyance](index.md)/[conveyWeight](convey-weight.md)

# conveyWeight

[common]\
fun [Modifier](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.html).[conveyWeight](convey-weight.md)(weight: [ConveyWeight](-convey-weight/index.md)): [Modifier](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.html)

Registers this composable's weight in the ambient [ConveyWeightRegistry](-convey-weight-registry/index.md).

In debug builds, this modifier validates hierarchy constraints on every composition. In release builds, it is a no-op — the enforcement cost is zero in production.

```kotlin
Button(
    modifier = Modifier.conveyWeight(ConveyWeight.Hero),
    onClick = { startCheckout() }
) {
    Text("Complete Purchase")
}
```