//[convey](../../index.md)/[compose.conveyance](index.md)/[conveyPracticeDecay](convey-practice-decay.md)

# conveyPracticeDecay

[common]\
fun [conveyPracticeDecay](convey-practice-decay.md)(operationCount: [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html), floor: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html) = 0.4f, halfLife: [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html) = 5): [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html)

The decay curve: exponential falloff from `1f` (first time, full ceremony) toward [floor](convey-practice-decay.md) as [operationCount](convey-practice-decay.md) grows, roughly halfway there at [halfLife](convey-practice-decay.md) operations. [floor](convey-practice-decay.md) is where a skilled musician's motions stop getting smaller — practice-decay attenuates ceremony, it does not remove motion's meaning entirely (see [ConveyGrammar](-convey-grammar/index.md) — the world's grammar never changes).