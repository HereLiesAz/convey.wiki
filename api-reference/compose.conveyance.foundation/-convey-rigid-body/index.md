//[convey](../../../index.md)/[compose.conveyance.foundation](../index.md)/[ConveyRigidBody](index.md)

# ConveyRigidBody

[common]\
class [ConveyRigidBody](index.md)(initialPosition: [Vec2](../-vec2/index.md), val mass: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html) = 1.0f, val damping: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html) = 0.9f)

A single moving body: position, velocity, and mass, integrated by semi-implicit (symplectic) Euler — stable enough for the small time steps a Compose frame loop supplies, and simple enough to reason about without a general solver.

## Constructors

| | |
|---|---|
| [ConveyRigidBody](-convey-rigid-body.md) | [common]<br>constructor(initialPosition: [Vec2](../-vec2/index.md), mass: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html) = 1.0f, damping: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html) = 0.9f) |

## Properties

| Name | Summary |
|---|---|
| [damping](damping.md) | [common]<br>val [damping](damping.md): [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html) |
| [mass](mass.md) | [common]<br>val [mass](mass.md): [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html) |
| [position](position.md) | [common]<br>var [position](position.md): [Vec2](../-vec2/index.md) |
| [velocity](velocity.md) | [common]<br>var [velocity](velocity.md): [Vec2](../-vec2/index.md) |

## Functions

| Name | Summary |
|---|---|
| [applyForce](apply-force.md) | [common]<br>fun [applyForce](apply-force.md)(force: [Vec2](../-vec2/index.md), dtSeconds: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html)) |
| [snapTo](snap-to.md) | [common]<br>fun [snapTo](snap-to.md)(newPosition: [Vec2](../-vec2/index.md)) |
| [stop](stop.md) | [common]<br>fun [stop](stop.md)() |