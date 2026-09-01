//[convey](../../../index.md)/[compose.conveyance.tokens](../index.md)/[ConveyTypeAxis](index.md)

# ConveyTypeAxis

[common]\
data class [ConveyTypeAxis](index.md)(val tag: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html), val min: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html), val max: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html), val default: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html))

One of Azrienoch's four variable axes, with its real published range and default.

## Constructors

| | |
|---|---|
| [ConveyTypeAxis](-convey-type-axis.md) | [common]<br>constructor(tag: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html), min: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html), max: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html), default: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html)) |

## Types

| Name | Summary |
|---|---|
| [Companion](-companion/index.md) | [common]<br>object [Companion](-companion/index.md) |

## Properties

| Name | Summary |
|---|---|
| [default](default.md) | [common]<br>val [default](default.md): [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html) |
| [max](max.md) | [common]<br>val [max](max.md): [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html) |
| [min](min.md) | [common]<br>val [min](min.md): [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html) |
| [tag](tag.md) | [common]<br>val [tag](tag.md): [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html) |

## Functions

| Name | Summary |
|---|---|
| [clamp](clamp.md) | [common]<br>fun [clamp](clamp.md)(value: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html)): [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html) |