//[convey](../../index.md)/[compose.conveyance](index.md)/[conveyPracticeCount](convey-practice-count.md)

# conveyPracticeCount

[common]\

@[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)

fun [conveyPracticeCount](convey-practice-count.md)(key: [Any](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-any/index.html), registry: [ConveyPracticeRegistry](-convey-practice-registry/index.md) = LocalConveyPracticeRegistry.current): [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html)

Reads [key](convey-practice-count.md)'s current operation count from the ambient [ConveyPracticeRegistry](-convey-practice-registry/index.md).