//[convey](../../index.md)/[compose.conveyance.foundation](index.md)/[ConveyAvatar](-convey-avatar.md)

# ConveyAvatar

[common]\

@[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)

fun [ConveyAvatar](-convey-avatar.md)(name: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html)? = null, modifier: [Modifier](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.html) = Modifier, size: [Dp](https://developer.android.com/reference/kotlin/androidx/compose/ui/unit/Dp.html) = ConveySize.Component.IconXLarge, backgroundColor: [Color](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Color.html) = ConveyColor.SecondaryContainer, contentColor: [Color](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Color.html) = ConveyColor.OnSecondaryContainer, content: @[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)[BoxScope](https://developer.android.com/reference/kotlin/androidx/compose/foundation/layout/BoxScope.html).() -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html)? = null)

A circular identity representation. Shows [content](-convey-avatar.md) if provided (typically an `Image`); falls back to [name](-convey-avatar.md)'s initials otherwise — the same &quot;one element, honest about what it has&quot; spirit as the rest of this library, rather than a broken-image icon when a picture hasn't loaded yet.

```kotlin
ConveyAvatar(name = "Ada Lovelace") // renders "AL"

ConveyAvatar(name = "Ada Lovelace") {
    AsyncImage(model = user.photoUrl, contentDescription = null, modifier = Modifier.fillMaxSize())
}
```

#### Parameters

common

| | |
|---|---|
| size | Diameter. Defaults to [compose.conveyance.tokens.ConveySize.Component.IconXLarge](../compose.conveyance.tokens/-convey-size/-component/-icon-x-large.md). |
| backgroundColor | Fill shown behind [content](-convey-avatar.md), and behind the initials fallback. |
| contentColor | Color of the initials fallback text. |
| name | Used for the initials fallback (up to two initials) when [content](-convey-avatar.md) is null. |
| content | Custom content, typically an image. When null, falls back to [name](-convey-avatar.md)'s initials. |