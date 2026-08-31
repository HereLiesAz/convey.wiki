//[convey](../../../index.md)/[compose.conveyance](../index.md)/[ConveySvoParts](index.md)

# ConveySvoParts

[common]\
data class [ConveySvoParts](index.md)(val subject: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html), val verb: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html), val obj: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html))

A subject/verb/object triple extracted from a sentence by [parseSvoHeuristic](../parse-svo-heuristic.md) — see that function's own doc comment for exactly how, and for why it is explicitly *not* a real syntactic parser.

## Constructors

| | |
|---|---|
| [ConveySvoParts](-convey-svo-parts.md) | [common]<br>constructor(subject: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html), verb: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html), obj: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html)) |

## Properties

| Name | Summary |
|---|---|
| [obj](obj.md) | [common]<br>val [obj](obj.md): [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html) |
| [subject](subject.md) | [common]<br>val [subject](subject.md): [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html) |
| [verb](verb.md) | [common]<br>val [verb](verb.md): [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html) |