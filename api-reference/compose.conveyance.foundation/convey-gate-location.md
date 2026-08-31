//[convey](../../index.md)/[compose.conveyance.foundation](index.md)/[conveyGateLocation](convey-gate-location.md)

# conveyGateLocation

[common]\
fun [Modifier](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.html).[conveyGateLocation](convey-gate-location.md)(gate: [ConveyGate](-convey-gate/index.md), registry: [ConveyEscortRegistry](-convey-escort-registry/index.md)? = null): [Modifier](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.html)

Marks this composable as the physical location of [gate](convey-gate-location.md). A blocked [ConveyEscorted](-convey-escorted.md) elsewhere on the surface that requires this gate will bring this element into view and focus it when pressed.