//[convey](../../index.md)/[compose.conveyance.foundation](index.md)/[LocalConveyConstructRegistry](-local-convey-construct-registry.md)

# LocalConveyConstructRegistry

[common]\
val [LocalConveyConstructRegistry](-local-convey-construct-registry.md): [ProvidableCompositionLocal](https://developer.android.com/reference/kotlin/androidx/compose/runtime/ProvidableCompositionLocal.html)&lt;[ConveyConstructRegistry](-convey-construct-registry/index.md)?&gt;

Public so a consumer can provide a [ConveyConstructRegistry](-convey-construct-registry/index.md) around its own [ConveyConstruct](-convey-construct.md) calls and read [ConveyConstructRegistry.audit](-convey-construct-registry/audit.md) back -- there is no other way to reach it from outside this module. Defaults to `null`: without a provided registry, [ConveyConstruct](-convey-construct.md) still renders its content, it just doesn't record anything to audit.