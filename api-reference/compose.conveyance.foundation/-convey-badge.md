//[convey](../../index.md)/[compose.conveyance.foundation](index.md)/[ConveyBadge](-convey-badge.md)

# ConveyBadge

[common]\

@[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)

fun [ConveyBadge](-convey-badge.md)(modifier: [Modifier](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.html) = Modifier, count: [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html)? = null, color: [Color](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Color.html) = ConveyColor.Error, contentColor: [Color](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Color.html) = ConveyColor.OnError, maxCount: [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html) = 99, grammar: [ConveyGrammar](../compose.conveyance/-convey-grammar/index.md) = LocalConveyGrammar.current, anchor: @[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)() -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html))

A small status indicator anchored to [anchor](-convey-badge.md)'s top-end corner: a bare dot when [count](-convey-badge.md) is null, a count pill otherwise. Appearing/disappearing scales in and out (the &quot;morph&quot; meaning); a genuine count change gets a brief confirm bounce, so a new notification reads as an event, not a silent number swap.

```kotlin
ConveyBadge(count = unreadCount) {
    Icon(Icons.Default.Notifications, contentDescription = null)
}
```

#### Parameters

common

| | |
|---|---|
| count | Null shows a bare dot (present/absent only). Zero or less hides the badge entirely. A positive count renders as text, capped at [maxCount](-convey-badge.md) (shown as `"$maxCount+"`). |
| color | Badge fill. |
| contentColor | Count text color. |
| anchor | The element this badge is attached to. |