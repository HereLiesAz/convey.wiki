//[convey](../../index.md)/[compose.conveyance](index.md)/[ConveyKineticSentence](-convey-kinetic-sentence.md)

# ConveyKineticSentence

[common]\

@[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)

fun [ConveyKineticSentence](-convey-kinetic-sentence.md)(text: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html), staggerMs: [Long](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-long/index.html) = 90, wordSpacing: [Dp](https://developer.android.com/reference/kotlin/androidx/compose/ui/unit/Dp.html) = 6.dp, fallback: [ConveyLife](-convey-life/index.md) = ConveyLife.None, grammar: [ConveyGrammar](-convey-grammar/index.md) = LocalConveyGrammar.current, style: [TextStyle](https://developer.android.com/reference/kotlin/androidx/compose/ui/text/TextStyle.html) = TextStyle.Default, modifier: [Modifier](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.html) = Modifier)

Context-aware kinetic text: each word's idle motion is chosen by its own verb class, not one profile applied uniformly across the whole sentence.

This is [ConveyKineticText](-convey-kinetic-text.md) driven by [ConveyVerbLexicon](-convey-verb-lexicon/index.md) — a full implementation of `docs/kinetic-text-verb-classification.md`'s architecture over real Princeton WordNet and VerbNet data, not a hand-picked word list. Every word is looked up ([ConveyVerbLexicon.classify](-convey-verb-lexicon/classify.md), passing the whole sentence as its own disambiguating context) and mapped to a [ConveyLife](-convey-life/index.md) profile ([ConveyVerbClass.toConveyLife](to-convey-life.md)); a word with no WordNet verb entry at all (slang, a typo, a proper noun) renders with [fallback](-convey-kinetic-sentence.md) rather than a guessed motion. Genuinely polysemous verbs are disambiguated per-sentence via the Simplified Lesk algorithm — see [ConveyVerbLexicon.classify](-convey-verb-lexicon/classify.md)'s own doc comment for exactly how, and for its honestly-documented limits (Lesk can fail to disambiguate when the sentence's vocabulary doesn't literally overlap any candidate sense's dictionary gloss).

```kotlin
ConveyKineticSentence(
    text = "He told her the exciting news",
    style = MaterialTheme.typography.headlineSmall,
)
// "told" resolves to Communication; "yeeted" (not in Princeton WordNet 3.0) would resolve
// to Unclassified and render with `fallback` instead.
```

Not implemented: syntactic coercion (report §&quot;Selectional Restrictions and Syntactic Coercion&quot;). `ConveyKineticSentence` classifies each verb in isolation from real WordNet/ VerbNet sense data, but has no parser, so it cannot detect a caused-motion construction (NP V NP PP) overriding a verb's own semantics — e.g. &quot;The crowd laughed the clown off the stage&quot; classifies &quot;laughed&quot; by its ordinary WordNet senses (a communication/emotion verb), not by the NP V NP PP frame's own injected CAUSE+MOTION predicates the report describes, which a real implementation of that section would need a syntactic parser to detect.

#### Parameters

common

| | |
|---|---|
| text | The sentence. Split on whitespace; punctuation attached to a word (e.g. &quot;stage.&quot;) is kept in the rendered glyphs but stripped before lexicon lookup. Also passed as the disambiguating context to every word's own [ConveyVerbLexicon.classify](-convey-verb-lexicon/classify.md) call. |
| fallback | Idle motion for a word [ConveyVerbLexicon.classify](-convey-verb-lexicon/classify.md) can't place — [ConveyLife.None](-convey-life/-none/index.md) by default, so an unrecognized word sits still rather than fidgets. |
| wordSpacing | Horizontal gap between words. |