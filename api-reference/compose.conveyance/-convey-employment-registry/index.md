//[convey](../../../index.md)/[compose.conveyance](../index.md)/[ConveyEmploymentRegistry](index.md)

# ConveyEmploymentRegistry

[common]\
@[Stable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Stable.html)

class [ConveyEmploymentRegistry](index.md)(minimumJobs: [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html) = 4, val ambientBudget: [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html) = 3, enforceInDebug: [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html) = true)

Tracks all [conveyEmployment](../convey-employment.md) registrations within a [ConveySystem](../-convey-system.md) scope. Enforces the minimum-jobs and ambient-budget constraints in debug builds.

## Constructors

| | |
|---|---|
| [ConveyEmploymentRegistry](-convey-employment-registry.md) | [common]<br>constructor(minimumJobs: [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html) = 4, ambientBudget: [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html) = 3, enforceInDebug: [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html) = true) |

## Properties

| Name | Summary |
|---|---|
| [ambientBudget](ambient-budget.md) | [common]<br>val [ambientBudget](ambient-budget.md): [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html) |
| [ambientCount](ambient-count.md) | [common]<br>val [ambientCount](ambient-count.md): [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html)<br>Elements declared ambient — deliberately exempt from the minimum. |
| [underEmployedCount](under-employed-count.md) | [common]<br>val [underEmployedCount](under-employed-count.md): [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html)<br>Elements declared [ConveyJob](../-convey-job/index.md)-under-resourced (fewer than the minimum, and not ambient). |

## Functions

| Name | Summary |
|---|---|
| [snapshot](snapshot.md) | [common]<br>fun [snapshot](snapshot.md)(): [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html) |