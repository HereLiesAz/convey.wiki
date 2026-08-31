//[convey](../../index.md)/[compose.conveyance](index.md)/[LocalConveyWeightRegistry](-local-convey-weight-registry.md)

# LocalConveyWeightRegistry

[common]\
val [LocalConveyWeightRegistry](-local-convey-weight-registry.md): [ProvidableCompositionLocal](https://developer.android.com/reference/kotlin/androidx/compose/runtime/ProvidableCompositionLocal.html)&lt;[ConveyWeightRegistry](-convey-weight-registry/index.md)&gt;

Public so a consumer can read [ConveyWeightRegistry.snapshot](-convey-weight-registry/snapshot.md) for its own debug UI or logging -- LIBRARY.md's whole audit story is unreachable from outside this module otherwise. [ConveySystem](-convey-system.md) is still the only thing that provides a non-default value; reading this without one just gets an empty, unshared registry.