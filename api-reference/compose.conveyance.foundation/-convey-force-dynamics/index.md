//[convey](../../../index.md)/[compose.conveyance.foundation](../index.md)/[ConveyForceDynamics](index.md)

# ConveyForceDynamics

[common]\
object [ConveyForceDynamics](index.md)

Interactive force dynamics between two on-screen bodies — the report's own vocabulary (§&quot;Rigid Body Physics and Force Dynamics&quot;): &quot;adjusting the strength of magnetic attraction from the Subject to the Object based on the verb.&quot;

## Functions

| Name | Summary |
|---|---|
| [attraction](attraction.md) | [common]<br>fun [attraction](attraction.md)(from: [Vec2](../-vec2/index.md), to: [Vec2](../-vec2/index.md), strength: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html)): [Vec2](../-vec2/index.md)<br>A vector from [from](attraction.md) toward [to](attraction.md), scaled by [strength](attraction.md). Positive [strength](attraction.md) attracts. |
| [hasCollided](has-collided.md) | [common]<br>fun [hasCollided](has-collided.md)(a: [Vec2](../-vec2/index.md), b: [Vec2](../-vec2/index.md), combinedRadius: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html)): [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html)<br>True once two circular bounds (by center + combined radius) actually overlap. |
| [repulsion](repulsion.md) | [common]<br>fun [repulsion](repulsion.md)(from: [Vec2](../-vec2/index.md), to: [Vec2](../-vec2/index.md), strength: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html)): [Vec2](../-vec2/index.md)<br>The mirror of [attraction](attraction.md): a vector from [to](repulsion.md) pointing away from [from](repulsion.md). |