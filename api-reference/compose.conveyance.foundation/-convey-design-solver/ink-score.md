//[convey](../../../index.md)/[compose.conveyance.foundation](../index.md)/[ConveyDesignSolver](index.md)/[inkScore](ink-score.md)

# inkScore

[common]\
fun [inkScore](ink-score.md)(text: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html), fontSizeSp: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html), weight: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html)): [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html)

§11.3: `Σ advanceWidth(char) × fontSize² × strokeWeightFactor(weight)`. A ratio tool, not a literal ink-coverage measurement.