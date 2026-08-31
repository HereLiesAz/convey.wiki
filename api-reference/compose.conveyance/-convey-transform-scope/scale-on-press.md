//[convey](../../../index.md)/[compose.conveyance](../index.md)/[ConveyTransformScope](index.md)/[scaleOnPress](scale-on-press.md)

# scaleOnPress

[common]\

@[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)

fun [Modifier](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.html).[scaleOnPress](scale-on-press.md)(pressedScale: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html) = 0.94f, recoveryMeaning: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html) = &quot;confirm&quot;): [Modifier](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.html)

Scale down on press, recover with spring on release.

The recovery overshoot from the grammar's &quot;confirm&quot; spring tells the user their touch was received. The spring does not just restore scale — it confirms.

#### Parameters

common

| | |
|---|---|
| pressedScale | Scale at peak press. Default 0.94f. |
| recoveryMeaning | Which grammar entry drives the recovery spring. |