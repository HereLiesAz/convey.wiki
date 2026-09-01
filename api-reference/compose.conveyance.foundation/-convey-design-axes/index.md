//[convey](../../../index.md)/[compose.conveyance.foundation](../index.md)/[ConveyDesignAxes](index.md)

# ConveyDesignAxes

[common]\
@[Immutable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Immutable.html)

data class [ConveyDesignAxes](index.md)(val fontSizeSp: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html), val weight: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html), val condensation: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html), val trackingSp: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html))

The four levers the solver adjusts, in priority order: size, weight, condensation, tracking.

## Constructors

| | |
|---|---|
| [ConveyDesignAxes](-convey-design-axes.md) | [common]<br>constructor(fontSizeSp: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html), weight: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html), condensation: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html), trackingSp: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html)) |

## Properties

| Name | Summary |
|---|---|
| [condensation](condensation.md) | [common]<br>val [condensation](condensation.md): [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html)<br>Percent; 100 = normal width, below 100 = condensed. |
| [fontSizeSp](font-size-sp.md) | [common]<br>val [fontSizeSp](font-size-sp.md): [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html) |
| [trackingSp](tracking-sp.md) | [common]<br>val [trackingSp](tracking-sp.md): [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html) |
| [weight](weight.md) | [common]<br>val [weight](weight.md): [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html) |