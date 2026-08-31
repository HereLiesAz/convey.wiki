//[convey](../../../index.md)/[compose.conveyance.foundation](../index.md)/[ConveyGaitOscillator](index.md)

# ConveyGaitOscillator

[common]\
class [ConveyGaitOscillator](index.md)(strideHz: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html) = 2.4f, referenceSpeedPxPerSec: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html) = 260.0f)

The &quot;much simpler periodic gait approximation&quot; the SVO doc's &quot;Implementation status&quot; section commits to instead of true multi-bone Inverse Kinematics (§&quot;Skeletal Deformation and Inverse Kinematics (IK)&quot; is explicitly out of scope — full skeletal IK solving over arbitrary glyph &quot;limbs&quot; is a large undertaking with no vector-glyph access to attach it to). This is a bob/tilt keyed to translation speed: a vertical sine bob (a running gait's up-down bounce) and a rotational tilt (weight shifting side to side), both scaling toward zero as speedPxPerSec approaches zero — the word stands still when it isn't moving, rather than perpetually fidgeting.

## Constructors

| | |
|---|---|
| [ConveyGaitOscillator](-convey-gait-oscillator.md) | [common]<br>constructor(strideHz: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html) = 2.4f, referenceSpeedPxPerSec: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html) = 260.0f) |

## Functions

| Name | Summary |
|---|---|
| [bobPx](bob-px.md) | [common]<br>fun [bobPx](bob-px.md)(speedPxPerSec: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html), amplitudePx: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html) = 4.0f): [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html) |
| [step](step.md) | [common]<br>fun [step](step.md)(dtSeconds: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html), speedPxPerSec: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html)) |
| [tiltDegrees](tilt-degrees.md) | [common]<br>fun [tiltDegrees](tilt-degrees.md)(speedPxPerSec: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html), amplitudeDegrees: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html) = 6.0f): [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html) |