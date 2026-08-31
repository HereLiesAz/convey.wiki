//[convey](../../index.md)/[compose.conveyance.foundation](index.md)/[conveyYield](convey-yield.md)

# conveyYield

[common]\
fun [Modifier](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.html).[conveyYield](convey-yield.md)(yield: [ConveyYield](-convey-yield/index.md), fillColor: [Color](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Color.html) = Color.Unspecified): [Modifier](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.html)

Applies [yield](convey-yield.md)'s deformation directly to this element: a proportional or rhythmic fill drawn behind [Modifier](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.html)'s content, plus a slight compression while engaged — the same channel (deformation), the same element, for every kind of load. See [ConveyYield](-convey-yield/index.md) for the states.

#### Parameters

common

| | |
|---|---|
| fillColor | The deformation's fill color. Defaults to a low-alpha overlay so it reads against any content color without callers needing to match their own palette. |