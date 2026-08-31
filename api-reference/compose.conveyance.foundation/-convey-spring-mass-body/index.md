//[convey](../../../index.md)/[compose.conveyance.foundation](../index.md)/[ConveySpringMassBody](index.md)

# ConveySpringMassBody

[common]\
class [ConveySpringMassBody](index.md)(stiffness: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html) = 220.0f, dampingRatio: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html) = 0.35f)

A one-dimensional damped harmonic oscillator standing in for the report's soft-body spring-mass mesh (§&quot;Soft Body Dynamics and Spring-Mass Deformation&quot;). A true per-vertex spring network needs the glyph mesh access diffvg-style vector morphing would provide, which this library doesn't have (see the SVO doc's &quot;Implementation status&quot; — word-as-image morphing is out of scope). This is the honestly-scoped-down version: one scalar displacement, driven by an [impulse](impulse.md) (impact speed) and relaxed back to rest by stiffness/dampingRatio — read directly as a squash/stretch scale multiplier by [compose.conveyance.ConveySvoScene](../../compose.conveyance/-convey-svo-scene.md).

## Constructors

| | |
|---|---|
| [ConveySpringMassBody](-convey-spring-mass-body.md) | [common]<br>constructor(stiffness: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html) = 220.0f, dampingRatio: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html) = 0.35f) |

## Properties

| Name | Summary |
|---|---|
| [displacement](displacement.md) | [common]<br>var [displacement](displacement.md): [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html) |

## Functions

| Name | Summary |
|---|---|
| [impulse](impulse.md) | [common]<br>fun [impulse](impulse.md)(strength: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html)) |
| [step](step.md) | [common]<br>fun [step](step.md)(dtSeconds: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html)) |