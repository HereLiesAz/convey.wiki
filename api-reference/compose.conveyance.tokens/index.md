//[convey](../../index.md)/[compose.conveyance.tokens](index.md)

# Package-level declarations

## Types

| Name | Summary |
|---|---|
| [ConveyColor](-convey-color/index.md) | [common]<br>object [ConveyColor](-convey-color/index.md)<br>Semantic color system for the Conveyance design system. |
| [ConveyMotion](-convey-motion/index.md) | [common]<br>object [ConveyMotion](-convey-motion/index.md)<br>Physics-first motion system. |
| [ConveyShape](-convey-shape/index.md) | [common]<br>object [ConveyShape](-convey-shape/index.md)<br>Shape vocabulary for the Conveyance system. |
| [ConveySize](-convey-size/index.md) | [common]<br>object [ConveySize](-convey-size/index.md)<br>Proportional spacing and sizing scale. |

## Properties

| Name | Summary |
|---|---|
| [isCriticallyDamped](is-critically-damped.md) | [common]<br>val [SpringSpec](https://developer.android.com/reference/kotlin/androidx/compose/animation/core/SpringSpec.html)&lt;*&gt;.[isCriticallyDamped](is-critically-damped.md): [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html)<br>True if this spring is critically damped (no overshoot, fastest possible settling). |
| [isElastic](is-elastic.md) | [common]<br>val [SpringSpec](https://developer.android.com/reference/kotlin/androidx/compose/animation/core/SpringSpec.html)&lt;*&gt;.[isElastic](is-elastic.md): [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html)<br>True if this spring will overshoot its target before settling. |

## Functions

| Name | Summary |
|---|---|
| [estimatedDurationMs](estimated-duration-ms.md) | [common]<br>fun [SpringSpec](https://developer.android.com/reference/kotlin/androidx/compose/animation/core/SpringSpec.html)&lt;[Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html)&gt;.[estimatedDurationMs](estimated-duration-ms.md)(tolerance: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html) = 0.01f): [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html)<br>Estimated time to settle within [tolerance](estimated-duration-ms.md) of the target, in milliseconds. |
| [withDampingRatio](with-damping-ratio.md) | [common]<br>fun &lt;[T](with-damping-ratio.md)&gt; [SpringSpec](https://developer.android.com/reference/kotlin/androidx/compose/animation/core/SpringSpec.html)&lt;[T](with-damping-ratio.md)&gt;.[withDampingRatio](with-damping-ratio.md)(dampingRatio: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html)): [SpringSpec](https://developer.android.com/reference/kotlin/androidx/compose/animation/core/SpringSpec.html)&lt;[T](with-damping-ratio.md)&gt; |
| [withStiffness](with-stiffness.md) | [common]<br>fun &lt;[T](with-stiffness.md)&gt; [SpringSpec](https://developer.android.com/reference/kotlin/androidx/compose/animation/core/SpringSpec.html)&lt;[T](with-stiffness.md)&gt;.[withStiffness](with-stiffness.md)(stiffness: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html)): [SpringSpec](https://developer.android.com/reference/kotlin/androidx/compose/animation/core/SpringSpec.html)&lt;[T](with-stiffness.md)&gt; |