//[convey](../../../index.md)/[compose.conveyance.tokens](../index.md)/[ConveyColor](index.md)/[containerFor](container-for.md)

# containerFor

[common]\
fun [containerFor](container-for.md)(weight: [ConveyWeight](../../compose.conveyance/-convey-weight/index.md)): [Color](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Color.html)

The container color appropriate for an element of the given ConveyWeight.

Hero and Primary elements use [Primary](-primary.md) and [PrimaryContainer](-primary-container.md). Secondary elements use [SecondaryContainer](-secondary-container.md). Ghost elements use [SurfaceContainer](-surface-container.md).

This is a starting point. Your product will override this mapping.