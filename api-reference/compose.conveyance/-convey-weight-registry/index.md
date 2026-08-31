//[convey](../../../index.md)/[compose.conveyance](../index.md)/[ConveyWeightRegistry](index.md)

# ConveyWeightRegistry

[common]\
@[Stable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Stable.html)

class [ConveyWeightRegistry](index.md)(maxPrimary: [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html) = 3, enforceInDebug: [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html) = true)

Tracks all [ConveyWeight](../-convey-weight/index.md) registrations within a [ConveySystem](../-convey-system.md) scope. Enforces hierarchy constraints in debug builds.

## Constructors

| | |
|---|---|
| [ConveyWeightRegistry](-convey-weight-registry.md) | [common]<br>constructor(maxPrimary: [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html) = 3, enforceInDebug: [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html) = true) |

## Properties

| Name | Summary |
|---|---|
| [ghostCount](ghost-count.md) | [common]<br>val [ghostCount](ghost-count.md): [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html) |
| [heroCount](hero-count.md) | [common]<br>val [heroCount](hero-count.md): [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html) |
| [primaryCount](primary-count.md) | [common]<br>val [primaryCount](primary-count.md): [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html) |
| [secondaryCount](secondary-count.md) | [common]<br>val [secondaryCount](secondary-count.md): [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html) |

## Functions

| Name | Summary |
|---|---|
| [snapshot](snapshot.md) | [common]<br>fun [snapshot](snapshot.md)(): [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html) |