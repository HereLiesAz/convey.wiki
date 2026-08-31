//[convey](../../../index.md)/[compose.conveyance](../index.md)/[ConveyVerbLexicon](index.md)/[lemmatize](lemmatize.md)

# lemmatize

[common]\
fun [lemmatize](lemmatize.md)(word: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html)): [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html)?

Resolves [word](lemmatize.md) to its WordNet base form: the real `verb.exc` irregular-form table first (e.g. &quot;ran&quot; → &quot;run&quot;, &quot;went&quot; → &quot;go&quot;), then WordNet's own regular detachment rules, checked against the actual lemma index rather than applied blindly. Returns null if no base form has a WordNet verb entry at all.

Known limitation: a word that is *itself* a valid base-form verb takes priority over an irregular reinterpretation — e.g. &quot;saw&quot; resolves to the tool-use verb &quot;saw&quot; (to cut), never to &quot;see&quot;'s irregular past tense, because disambiguating that requires part-of-speech context this single-word lemmatizer does not have. This mirrors a real, well-known limitation of deterministic morphological analysis, not an oversight.