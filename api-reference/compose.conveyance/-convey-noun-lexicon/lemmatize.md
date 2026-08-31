//[convey](../../../index.md)/[compose.conveyance](../index.md)/[ConveyNounLexicon](index.md)/[lemmatize](lemmatize.md)

# lemmatize

[common]\
fun [lemmatize](lemmatize.md)(word: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html)): [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html)?

Resolves [word](lemmatize.md) to its WordNet noun base form, exactly mirroring [ConveyVerbLexicon.lemmatize](../-convey-verb-lexicon/lemmatize.md)'s shape: the real `noun.exc` irregular-plural table first (e.g. &quot;mice&quot; -> &quot;mouse&quot;, &quot;children&quot; -> &quot;child&quot;), then WordNet's own regular detachment rules checked against the real lemma index, never applied blindly. Null if no base form has a WordNet noun entry at all.