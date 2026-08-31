//[convey](../../index.md)/[compose.conveyance](index.md)/[LocalConveyEmploymentRegistry](-local-convey-employment-registry.md)

# LocalConveyEmploymentRegistry

[common]\
val [LocalConveyEmploymentRegistry](-local-convey-employment-registry.md): [ProvidableCompositionLocal](https://developer.android.com/reference/kotlin/androidx/compose/runtime/ProvidableCompositionLocal.html)&lt;[ConveyEmploymentRegistry](-convey-employment-registry/index.md)&gt;

Public so a consumer can read [ConveyEmploymentRegistry.snapshot](-convey-employment-registry/snapshot.md) for its own debug UI or logging, the same reasoning as [LocalConveyWeightRegistry](-local-convey-weight-registry.md). [ConveySystem](-convey-system.md) does not currently provide a non-default value, unlike [LocalConveyWeightRegistry](-local-convey-weight-registry.md) -- reading this always gets an unshared registry with the default minimum/budget until a caller provides its own via `CompositionLocalProvider(LocalConveyEmploymentRegistry provides ...)`.