//[convey](../../index.md)/[compose.conveyance](index.md)/[extend](extend.md)

# extend

[common]\
fun [ConveyGrammar](-convey-grammar/index.md).[extend](extend.md)(block: [ConveyGrammar.Builder](-convey-grammar/-builder/index.md).() -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html)): [ConveyGrammar](-convey-grammar/index.md)

A [ConveyGrammar](-convey-grammar/index.md) extended with product-specific meanings. Merges base with the additions defined in [block](extend.md). Throws if any meaning in [block](extend.md) conflicts with base.