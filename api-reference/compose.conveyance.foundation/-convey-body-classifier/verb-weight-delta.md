//[convey](../../../index.md)/[compose.conveyance.foundation](../index.md)/[ConveyBodyClassifier](index.md)/[verbWeightDelta](verb-weight-delta.md)

# verbWeightDelta

[common]\
fun [verbWeightDelta](verb-weight-delta.md)(verbClass: [ConveyVerbClass](../../compose.conveyance/-convey-verb-class/index.md)): [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html)

Heavy: classes describing forceful, physical, or competitive action. Light: classes describing mental/perceptual states or possession with no physical force behind it. Everything else (Change, Communication, Consumption, Creation, Emotion, Social, Weather, StateMetaphor, Unclassified) stays at [BASE_WEIGHT](-b-a-s-e_-w-e-i-g-h-t.md) — a deliberate, documented judgment call in three buckets rather than 22 individually tuned deltas, in the same spirit as [ConveyDesignSolver.inkScore](../-convey-design-solver/ink-score.md)'s own ratio-tool framing.