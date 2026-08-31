//[convey](../../index.md)/[compose.conveyance.foundation](index.md)/[conveyOrigin](convey-origin.md)

# conveyOrigin

[common]\
fun [Modifier](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.html).[conveyOrigin](convey-origin.md)(key: [Any](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-any/index.html), registry: [ConveyOriginRegistry](-convey-origin-registry/index.md)? = null): [Modifier](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.html)

Marks this element as the place [ConveyEnter](-convey-enter.md) with a matching [key](convey-origin.md) grows out of. Records this element's root-relative bounds on every layout pass, so a later [ConveyEnter](-convey-enter.md) can start its transition from wherever this element currently is.