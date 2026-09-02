//[convey](../../../index.md)/[compose.conveyance.foundation](../index.md)/[ConveyBodyClassifier](index.md)

# ConveyBodyClassifier

[common]\
object [ConveyBodyClassifier](index.md)

The one classification pass §12.2 describes, and the pure weight-delta math it spends on §12.4's fluid weight. Kept free of any Composable/UI dependency for the delta functions so they are directly unit-testable, the same discipline [ConveyDesignSolver](../-convey-design-solver/index.md) follows; [classifyWord](classify-word.md) itself calls into [ConveyVerbLexicon](../../compose.conveyance/-convey-verb-lexicon/index.md)/[ConveyNounLexicon](../../compose.conveyance/-convey-noun-lexicon/index.md), which resolve synchronously against data compiled into this library (no async loading step on this platform, unlike the web port).

## Types

| Name | Summary |
|---|---|
| [WordClassification](-word-classification/index.md) | [common]<br>@[Immutable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Immutable.html)<br>data class [WordClassification](-word-classification/index.md)(val word: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html), val idle: [ConveyLife](../../compose.conveyance/-convey-life/index.md), val weight: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html)) |

## Properties

| Name | Summary |
|---|---|
| [BASE_WEIGHT](-b-a-s-e_-w-e-i-g-h-t.md) | [common]<br>const val [BASE_WEIGHT](-b-a-s-e_-w-e-i-g-h-t.md): [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html) = 400.0f |

## Functions

| Name | Summary |
|---|---|
| [classifyWord](classify-word.md) | [common]<br>fun [classifyWord](classify-word.md)(word: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html), context: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html)): [ConveyBodyClassifier.WordClassification](-word-classification/index.md)<br>Classifies one word against [context](classify-word.md) (its whole containing line, the same disambiguating-context convention [ConveyVerbLexicon.classify](../../compose.conveyance/-convey-verb-lexicon/classify.md)/[ConveyNounLexicon.classify](../../compose.conveyance/-convey-noun-lexicon/classify.md) already use). A word that resolves as a verb drives both outputs from [ConveyVerbClass](../../compose.conveyance/-convey-verb-class/index.md); failing that, a word that resolves as a noun drives weight alone from [compose.conveyance.ConveyNounProperties](../../compose.conveyance/-convey-noun-properties/index.md) (nouns carry no motion mapping); anything neither lexicon can place renders still, at [BASE_WEIGHT](-b-a-s-e_-w-e-i-g-h-t.md). |
| [nounWeightDelta](noun-weight-delta.md) | [common]<br>fun [nounWeightDelta](noun-weight-delta.md)(animacy: [ConveyNounAnimacy](../../compose.conveyance/-convey-noun-animacy/index.md), countability: [ConveyNounCountability](../../compose.conveyance/-convey-noun-countability/index.md)): [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html)<br>An animate noun reads slightly heavier than an inanimate one; a mass noun slightly lighter than a count noun. Additive, so both can apply. |
| [verbWeightDelta](verb-weight-delta.md) | [common]<br>fun [verbWeightDelta](verb-weight-delta.md)(verbClass: [ConveyVerbClass](../../compose.conveyance/-convey-verb-class/index.md)): [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html)<br>Heavy: classes describing forceful, physical, or competitive action. Light: classes describing mental/perceptual states or possession with no physical force behind it. Everything else (Change, Communication, Consumption, Creation, Emotion, Social, Weather, StateMetaphor, Unclassified) stays at [BASE_WEIGHT](-b-a-s-e_-w-e-i-g-h-t.md) — a deliberate, documented judgment call in three buckets rather than 22 individually tuned deltas, in the same spirit as [ConveyDesignSolver.inkScore](../-convey-design-solver/ink-score.md)'s own ratio-tool framing. |