//[convey](../../index.md)/[compose.conveyance](index.md)/[conveyRipple](convey-ripple.md)

# conveyRipple

[common]\
fun [Modifier](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.html).[conveyRipple](convey-ripple.md)(color: [Color](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Color.html) = Color.White.copy(alpha = 0.28f), bounded: [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html) = true, grammar: [ConveyGrammar](-convey-grammar/index.md) = ConveyGrammar.Default, meaning: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html) = &quot;confirm&quot;): [Modifier](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.html)

A bounded ripple that marks the exact point of contact.

Unlike generic ripple effects, this one scales from the touch point outward, which teaches the user exactly where their input was registered. This is information, not decoration.

#### Parameters

common

| | |
|---|---|
| color | The ripple color. Should be OnSurface at ~30% alpha. |
| bounded | Whether the ripple is clipped to the element's bounds. Bounded = touch is received; Unbounded = touch radiates outward (for icon buttons). |
| meaning | Grammar meaning for the ripple expansion animation. |