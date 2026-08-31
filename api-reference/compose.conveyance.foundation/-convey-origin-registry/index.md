//[convey](../../../index.md)/[compose.conveyance.foundation](../index.md)/[ConveyOriginRegistry](index.md)

# ConveyOriginRegistry

[common]\
@[Stable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Stable.html)

class [ConveyOriginRegistry](index.md)

Tracks the last recorded on-screen bounds of every [Modifier.conveyOrigin](../convey-origin.md)-marked element.

## Constructors

| | |
|---|---|
| [ConveyOriginRegistry](-convey-origin-registry.md) | [common]<br>constructor() |

## Functions

| Name | Summary |
|---|---|
| [boundsFor](bounds-for.md) | [common]<br>fun [boundsFor](bounds-for.md)(key: [Any](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-any/index.html)): [Rect](https://developer.android.com/reference/kotlin/androidx/compose/ui/geometry/Rect.html)?<br>The last recorded bounds for [key](bounds-for.md), or null if nothing marked with it has laid out yet. |