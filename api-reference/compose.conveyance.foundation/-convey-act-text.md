//[convey](../../index.md)/[compose.conveyance.foundation](index.md)/[ConveyActText](-convey-act-text.md)

# ConveyActText

[common]\

@[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)

fun [ConveyActText](-convey-act-text.md)(text: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html), onClick: () -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html), modifier: [Modifier](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.html) = Modifier, style: [TextStyle](https://developer.android.com/reference/kotlin/androidx/compose/ui/text/TextStyle.html) = TextStyle.Default, key: [Any](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-any/index.html) = text, registry: [ConveyPracticeRegistry](../compose.conveyance/-convey-practice-registry/index.md)? = null)

The Decoration channel — Part IV §4.2 of the Conveyance Manifesto (&quot;Text as an Act&quot;): any span of text that **is** an Act, rather than merely describing one, carries a persistent visual marker distinguishing it from the static text around it. Plain text never borrows Decoration for emphasis — the moment it did, the signal would stop meaning &quot;you can act on this.&quot;

[ConveyActText](-convey-act-text.md) is that persistent marker (a literal `TextDecoration.Underline`, the same convention the manifesto's own web port renders via its `decoration` channel) *plus* the taught half: an unpracticed instance performs one Tell-scale burst through the existing kinetic-typography engine ([ConveyKineticText](../compose.conveyance/-convey-kinetic-text.md)) shortly after first appearing, exactly once — §4.2 is explicit that this is one signal in two registers, not two separate mechanisms, and that the taught half draws on the vocabulary already in the framework rather than a bespoke gesture. [ConveyPracticeRegistry](../compose.conveyance/-convey-practice-registry/index.md) is what remembers &quot;already taught&quot;: once [key](-convey-act-text.md) has recorded a real operation (a click), the burst never fires again for it.

```kotlin
ConveyActText(text = "terms of service", onClick = { openTerms() })
```