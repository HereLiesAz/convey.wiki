//[convey](../../../index.md)/[compose.conveyance](../index.md)/[ConveyGrammar](index.md)

# ConveyGrammar

[common]\
@[Stable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Stable.html)

class [ConveyGrammar](index.md)

A motion vocabulary for a Compose surface.

The Conveyance Manifesto says: &quot;Motion is grammar. One meaning per animation signature, used consistently.&quot; This class makes that contract structural — not a guideline but a type.

You do not pass AnimationSpec to Convey composables. You pass a ConveyMeaning. The grammar maps meanings to specs and, in debug mode, enforces that:

- 
   No two meanings share the same spring parameters (two meanings = two specs)
- 
   No meaning is animated differently in different call sites
- 
   Unknown meanings fail loudly at the point of use, not at the point of render

This is not about aesthetics. It is about legibility. A user who has seen &quot;navigate&quot; once knows what &quot;navigate&quot; means everywhere. That is only possible if &quot;navigate&quot; always moves the same way.

Usage:

```kotlin
val grammar = rememberConveyGrammar {
    meaning("navigate") { spring(stiffness = 380f, dampingRatio = 0.8f) }
    meaning("reveal")   { spring(stiffness = 200f, dampingRatio = 0.9f) }
    meaning("confirm")  { spring(stiffness = 600f, dampingRatio = 0.7f) }
    meaning("dismiss")  { tween(durationMillis = 200, easing = FastOutLinearInEasing) }
    meaning("error")    { snap() } // error states never animate — they demand attention
}

ConveySystem(grammar = grammar) { ... }
```

## Types

| Name | Summary |
|---|---|
| [Builder](-builder/index.md) | [common]<br>class [Builder](-builder/index.md) |
| [Companion](-companion/index.md) | [common]<br>object [Companion](-companion/index.md) |
| [GrammarEntry](-grammar-entry/index.md) | [common]<br>data class [GrammarEntry](-grammar-entry/index.md)(val meaning: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html), val spec: [AnimationSpec](https://developer.android.com/reference/kotlin/androidx/compose/animation/core/AnimationSpec.html)&lt;[Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html)&gt;, val intSpec: [AnimationSpec](https://developer.android.com/reference/kotlin/androidx/compose/animation/core/AnimationSpec.html)&lt;[Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html)&gt; = spec.toIntSpec(), val dpSpec: [AnimationSpec](https://developer.android.com/reference/kotlin/androidx/compose/animation/core/AnimationSpec.html)&lt;[Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html)&gt; = spec, val description: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html)) |

## Properties

| Name | Summary |
|---|---|
| [vocabulary](vocabulary.md) | [common]<br>val [vocabulary](vocabulary.md): [Set](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.collections/-set/index.html)&lt;[String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html)&gt;<br>All declared meanings. Useful for tooling and audits. |

## Functions

| Name | Summary |
|---|---|
| [audit](audit.md) | [common]<br>fun [audit](audit.md)(): [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html)<br>Runtime audit: returns a human-readable report of the grammar. In debug builds, call this and log it. Let the team read it. It should be short. If it isn't, the grammar is too complex. |
| [entry](entry.md) | [common]<br>fun [entry](entry.md)(meaning: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html)): [ConveyGrammar.GrammarEntry](-grammar-entry/index.md) |
| [extend](../extend.md) | [common]<br>fun [ConveyGrammar](index.md).[extend](../extend.md)(block: [ConveyGrammar.Builder](-builder/index.md).() -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html)): [ConveyGrammar](index.md)<br>A [ConveyGrammar](index.md) extended with product-specific meanings. Merges base with the additions defined in [block](../extend.md). Throws if any meaning in [block](../extend.md) conflicts with base. |
| [get](get.md) | [common]<br>operator fun [get](get.md)(meaning: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html)): [AnimationSpec](https://developer.android.com/reference/kotlin/androidx/compose/animation/core/AnimationSpec.html)&lt;[Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html)&gt;<br>Retrieve the animation spec for a declared meaning. Fails fast on unknown meanings. |