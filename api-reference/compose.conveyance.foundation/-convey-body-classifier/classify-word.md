//[convey](../../../index.md)/[compose.conveyance.foundation](../index.md)/[ConveyBodyClassifier](index.md)/[classifyWord](classify-word.md)

# classifyWord

[common]\
fun [classifyWord](classify-word.md)(word: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html), context: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html)): [ConveyBodyClassifier.WordClassification](-word-classification/index.md)

Classifies one word against [context](classify-word.md) (its whole containing line, the same disambiguating-context convention [ConveyVerbLexicon.classify](../../compose.conveyance/-convey-verb-lexicon/classify.md)/[ConveyNounLexicon.classify](../../compose.conveyance/-convey-noun-lexicon/classify.md) already use). A word that resolves as a verb drives both outputs from [ConveyVerbClass](../../compose.conveyance/-convey-verb-class/index.md); failing that, a word that resolves as a noun drives weight alone from [compose.conveyance.ConveyNounProperties](../../compose.conveyance/-convey-noun-properties/index.md) (nouns carry no motion mapping); anything neither lexicon can place renders still, at [BASE_WEIGHT](-b-a-s-e_-w-e-i-g-h-t.md).