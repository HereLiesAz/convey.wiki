//[convey](../../index.md)/[compose.conveyance](index.md)/[ConveyMorph](-convey-morph.md)

# ConveyMorph

[common]\

@[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)

fun [ConveyMorph](-convey-morph.md)(state: [Any](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-any/index.html), shape: [Shape](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Shape.html), color: [Color](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Color.html), contentColor: [Color](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Color.html) = Color.Unspecified, meaning: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html) = &quot;morph&quot;, modifier: [Modifier](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.html) = Modifier, grammar: [ConveyGrammar](-convey-grammar/index.md) = LocalConveyGrammar.current, content: @[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)[BoxScope](-box-scope/index.md).() -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html))

A composable that maintains persistent visual identity across state changes.

The core difference from AnimatedContent: there is no &quot;old&quot; content and &quot;new&quot; content. There is ONE element that IS different things at different times. The transformation between states is not decorative — it IS the communication. The user sees the same thing becoming something else, which tells them those things are related.

A FAB expanding into a sheet is not a FAB disappearing and a sheet appearing. It is ONE element demonstrating its full range. The morph shows the relationship.

```kotlin
var expanded by remember { mutableStateOf(false) }

ConveyMorph(
    state = if (expanded) MorphState.Expanded else MorphState.Collapsed,
    color = ConveyColor.Primary,
    shape = if (expanded) ConveyShape.ExtraLarge else ConveyShape.Circle,
    modifier = Modifier
        .size(if (expanded) 320.dp else 56.dp)
        .clickable { expanded = !expanded }
) {
    if (expanded) ExpandedContent() else CollapsedContent()
}
```

The meaning passed to the grammar MUST be &quot;morph&quot; or a declared alias. The system refuses to animate a morph with a &quot;navigate&quot; spec — they mean different things.

#### Parameters

common

| | |
|---|---|
| state | Any value. When it changes, the morph triggers. |
| shape | The current target shape. Interpolated from the previous shape. |
| color | The current target container color. Interpolated from the previous color. |
| contentColor | The current target content color. |
| meaning | Which grammar entry drives this morph. Defaults to &quot;morph&quot;. |