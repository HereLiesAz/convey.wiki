//[convey](../../../index.md)/[compose.conveyance](../index.md)/[ConveyNounLexicon](index.md)/[classify](classify.md)

# classify

[common]\
fun [classify](classify.md)(word: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html), context: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html) = &quot;&quot;): [ConveyNounProperties](../-convey-noun-properties/index.md)?

Resolves [word](classify.md) to its [ConveyNounProperties](../-convey-noun-properties/index.md), or null if [word](classify.md) has no WordNet noun entry at all (callers fall back to a default — see [ConveySvoScene](../-convey-svo-scene.md)). Builds one candidate per WordNet sense, in sense-frequency order; if every sense agrees on both animacy and countability, returns that unambiguously. On disagreement, with non-blank [context](classify.md), disambiguates via the same Simplified Lesk gloss-overlap scoring [ConveyVerbLexicon.classify](../-convey-verb-lexicon/classify.md) uses (excluding the query word's own inflected forms). Without a clear winner, falls back to the noun's primary (most frequent) WordNet sense.