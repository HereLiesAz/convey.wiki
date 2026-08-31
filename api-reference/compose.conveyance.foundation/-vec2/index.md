//[convey](../../../index.md)/[compose.conveyance.foundation](../index.md)/[Vec2](index.md)

# Vec2

[common]\
data class [Vec2](index.md)(val x: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html), val y: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html))

A pure-Kotlin 2D force-dynamics simulator — no external physics engine dependency, per `docs/Procedural Animation of Subject-Verb-Object Typography.md`'s &quot;Implementation status&quot; (§&quot;Rigid Body Physics and Force Dynamics&quot;). This is the one thing in that section's blueprint that is genuinely buildable as pure Kotlin: attraction/repulsion vectors between a subject and an object, simple circle-circle collision response, a scalar spring-mass &quot;soft body&quot; wobble, and a periodic gait approximation for animate locomotion. None of this is a general-purpose physics engine — it is exactly the handful of primitives [compose.conveyance.ConveySvoScene](../../compose.conveyance/-convey-svo-scene.md) needs and nothing more.

## Constructors

| | |
|---|---|
| [Vec2](-vec2.md) | [common]<br>constructor(x: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html), y: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html)) |

## Types

| Name | Summary |
|---|---|
| [Companion](-companion/index.md) | [common]<br>object [Companion](-companion/index.md) |

## Properties

| Name | Summary |
|---|---|
| [length](length.md) | [common]<br>val [length](length.md): [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html) |
| [x](x.md) | [common]<br>val [x](x.md): [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html) |
| [y](y.md) | [common]<br>val [y](y.md): [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html) |

## Functions

| Name | Summary |
|---|---|
| [minus](minus.md) | [common]<br>operator fun [minus](minus.md)(other: [Vec2](index.md)): [Vec2](index.md) |
| [normalizedOrZero](normalized-or-zero.md) | [common]<br>fun [normalizedOrZero](normalized-or-zero.md)(): [Vec2](index.md) |
| [plus](plus.md) | [common]<br>operator fun [plus](plus.md)(other: [Vec2](index.md)): [Vec2](index.md) |
| [times](times.md) | [common]<br>operator fun [times](times.md)(scalar: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html)): [Vec2](index.md) |