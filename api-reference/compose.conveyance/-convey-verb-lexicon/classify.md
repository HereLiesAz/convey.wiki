//[convey](../../../index.md)/[compose.conveyance](../index.md)/[ConveyVerbLexicon](index.md)/[classify](classify.md)

# classify

[common]\
fun [classify](classify.md)(word: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html), context: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html) = &quot;&quot;): [ConveyVerbClass](../-convey-verb-class/index.md)

Resolves [word](classify.md) to its [ConveyVerbClass](../-convey-verb-class/index.md), per the two-layer architecture documented on [ConveyVerbClass](../-convey-verb-class/index.md). Builds one candidate classification per WordNet sense (VerbNet refinement where one exists for that exact sense, else the sense's WordNet domain), in sense-frequency order. If every sense agrees, returns that unambiguously. If they disagree and [context](classify.md) is non-blank, disambiguates via the Simplified Lesk algorithm the report names — gloss word-overlap against [context](classify.md)'s own words, excluding the target word's own forms so a gloss's self-referential example sentence can't spuriously &quot;match&quot; the query. Without [context](classify.md) (or when no candidate's gloss overlaps it), resolves to the verb's primary — i.e. most frequent — WordNet sense, deterministically.