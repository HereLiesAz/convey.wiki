//[convey](../../../index.md)/[compose.conveyance.tokens](../index.md)/[ConveyTypeVariation](index.md)

# ConveyTypeVariation

[common]\
data class [ConveyTypeVariation](index.md)(val weight: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html) = ConveyTypeAxis.Weight.default, val width: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html) = ConveyTypeAxis.Width.default, val serif: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html) = ConveyTypeAxis.Serif.default, val grade: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html) = ConveyTypeAxis.Grade.default)

A single fixed point in Azrienoch's four-axis space. Out-of-range values are clamped when [conveyTypeFontFamily](../convey-type-font-family.md) builds the actual font from this.

## Constructors

| | |
|---|---|
| [ConveyTypeVariation](-convey-type-variation.md) | [common]<br>constructor(weight: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html) = ConveyTypeAxis.Weight.default, width: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html) = ConveyTypeAxis.Width.default, serif: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html) = ConveyTypeAxis.Serif.default, grade: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html) = ConveyTypeAxis.Grade.default) |

## Properties

| Name | Summary |
|---|---|
| [grade](grade.md) | [common]<br>val [grade](grade.md): [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html) |
| [serif](serif.md) | [common]<br>val [serif](serif.md): [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html) |
| [weight](weight.md) | [common]<br>val [weight](weight.md): [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html) |
| [width](width.md) | [common]<br>val [width](width.md): [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html) |