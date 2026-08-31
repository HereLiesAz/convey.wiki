//[convey](../../index.md)/[compose.conveyance](index.md)/[conveyPress](convey-press.md)

# conveyPress

[common]\
fun [Modifier](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.html).[conveyPress](convey-press.md)(scale: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html) = 0.94f, grammar: [ConveyGrammar](-convey-grammar/index.md) = ConveyGrammar.Default, meaning: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html) = &quot;confirm&quot;, onClick: () -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html)? = null): [Modifier](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.html)

Physical press feedback via scale.

The element shrinks when pressed and recovers with a spring when released. The recovery overshoot (controlled by the grammar's &quot;confirm&quot; spring) teaches that the press was accepted — the spring says &quot;got it.&quot;

The press-down is always fast (it must feel immediate — latency here breaks trust). The recovery uses the grammar's declared spring, which gives the product its personality.

#### Parameters

common

| | |
|---|---|
| scale | How small the element becomes at peak press. 0.94f is Convey standard. |
| meaning | Grammar entry for the recovery animation. &quot;confirm&quot; by default. |