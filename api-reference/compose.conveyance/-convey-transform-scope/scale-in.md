//[convey](../../../index.md)/[compose.conveyance](../index.md)/[ConveyTransformScope](index.md)/[scaleIn](scale-in.md)

# scaleIn

[common]\

@[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)

fun [Modifier](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.html).[scaleIn](scale-in.md)(initialScale: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html) = 0.85f, initialAlpha: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html) = 0.0f, meaning: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html) = &quot;reveal&quot;): [Modifier](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.html)

Scale and fade in from [initialScale](scale-in.md) to 1f on first composition.

New elements should announce their presence, then become quiet. This animates once — on entry. It does not repeat. It does not pulse. It introduces, then trusts that the user noticed.

#### Parameters

common

| | |
|---|---|
| initialScale | Starting scale. 0.85f gives a &quot;grow in&quot; feel. |
| initialAlpha | Starting opacity. |
| meaning | Grammar entry for the reveal animation. |