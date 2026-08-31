//[convey](../../../index.md)/[compose.conveyance.tokens](../index.md)/[ConveyShape](index.md)/[escalate](escalate.md)

# escalate

[common]\
fun [escalate](escalate.md)(shape: [Shape](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Shape.html)): [Shape](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Shape.html)

The shape that sits one level above [shape](escalate.md) in the hierarchy. Returns [Circle](-circle.md) if [shape](escalate.md) is already [Circle](-circle.md) or not in the scale. Used for expanding elements — a card expanding to full-screen should progress from Large toward ExtraLarge, not toward Circle.