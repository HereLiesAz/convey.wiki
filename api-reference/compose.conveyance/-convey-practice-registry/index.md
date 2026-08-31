//[convey](../../../index.md)/[compose.conveyance](../index.md)/[ConveyPracticeRegistry](index.md)

# ConveyPracticeRegistry

[common]\
@[Stable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Stable.html)

class [ConveyPracticeRegistry](index.md)

Practice-decay (§6.3): &quot;The person who has seen it four thousand times wants speed, not pedagogy... its ceremony attenuates with familiarity, in the same way a skilled musician's motions get smaller.&quot; Elements track their own operation count; [ConveyPracticeRegistry](index.md) is where that count lives, [conveyPracticeDecay](../convey-practice-decay.md) turns a count into a `1f..floor` multiplier, and [decayed](../decayed.md)/[conveyPracticedAffordance](../convey-practiced-affordance.md) are the two places that multiplier gets spent: shortening a motion's ceremony, and silencing a Tell that already taught its lesson.

Scoped to the current session — in-memory only, the same as every other Convey registry ([ConveyWeightRegistry](../-convey-weight-registry/index.md), [ConveyEmploymentRegistry](../-convey-employment-registry/index.md)). Whether practice should survive an app restart (so a returning user's first minute back doesn't reset ceremony to first-time levels) is a real product decision this library does not make for you — [seed](seed.md) a key's count from your own persistence layer if you want that.

## Constructors

| | |
|---|---|
| [ConveyPracticeRegistry](-convey-practice-registry.md) | [common]<br>constructor() |

## Functions

| Name | Summary |
|---|---|
| [operationCount](operation-count.md) | [common]<br>fun [operationCount](operation-count.md)(key: [Any](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-any/index.html)): [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html)<br>The number of recorded operations for [key](operation-count.md). Zero for a key that has never operated. |
| [recordOperation](record-operation.md) | [common]<br>fun [recordOperation](record-operation.md)(key: [Any](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-any/index.html))<br>Records one genuine operation of the element identified by [key](record-operation.md). Call this from the actual interaction handler (e.g. inside `onClick`) — not from composition, since a recomposition is not a person doing the thing. |
| [seed](seed.md) | [common]<br>fun [seed](seed.md)(key: [Any](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-any/index.html), count: [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html))<br>Sets [key](seed.md)'s operation count directly, e.g. restored from your own persistence layer. |