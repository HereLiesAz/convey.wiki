//[convey](../../../../index.md)/[compose.conveyance](../../index.md)/[ConveyGrammar](../index.md)/[Builder](index.md)/[meaning](meaning.md)

# meaning

[common]\
fun [meaning](meaning.md)(meaning: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html), description: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html) = meaning, block: () -&gt; [AnimationSpec](https://developer.android.com/reference/kotlin/androidx/compose/animation/core/AnimationSpec.html)&lt;[Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html)&gt;)

Declare what a motion means. The [meaning](meaning.md) is a verb in plain language — what is HAPPENING when this animation plays? &quot;navigate&quot;, &quot;confirm&quot;, &quot;dismiss&quot;, &quot;reveal&quot;, &quot;error&quot;, &quot;reorder&quot;.

Not &quot;fast-spring&quot; or &quot;smooth&quot;. Not parameters. What it MEANS.