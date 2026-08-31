//[convey](../../index.md)/[compose.conveyance](index.md)/[parseSvoHeuristic](parse-svo-heuristic.md)

# parseSvoHeuristic

[common]\
fun [parseSvoHeuristic](parse-svo-heuristic.md)(sentence: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html)): [ConveySvoParts](-convey-svo-parts/index.md)?

Splits [sentence](parse-svo-heuristic.md) into a subject/verb/object triple using a straightforward heuristic chunker, **not a real syntactic parser** — building one is out of scope for this library (see the &quot;Implementation status&quot; section of `docs/Procedural Animation of Subject-Verb-Object Typography.md`). The rule: the first word (scanning from index 1, so a lone leading word never mistakenly claims to be its own verb) that [ConveyVerbLexicon](-convey-verb-lexicon/index.md) can actually classify — i.e. has a real WordNet verb entry — is the verb; everything before it is the subject noun phrase, everything after it is the object noun phrase. Since English noun phrases are head-final in their common form (&quot;the fast cheetah&quot;), each phrase's *last* word is taken as its head noun — this deliberately ignores modifiers and articles rather than attempting to parse them.

Returns null when [sentence](parse-svo-heuristic.md) has fewer than 3 real words, or when no plausible object phrase remains after a fallback verb-position guess (second word) — callers should fall back to ordinary kinetic text (see [ConveySvoScene](-convey-svo-scene.md)) rather than force a shape that doesn't fit.