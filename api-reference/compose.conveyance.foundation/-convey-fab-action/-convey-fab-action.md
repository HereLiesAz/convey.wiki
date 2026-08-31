//[convey](../../../index.md)/[compose.conveyance.foundation](../index.md)/[ConveyFabAction](index.md)/[ConveyFabAction](-convey-fab-action.md)

# ConveyFabAction

[common]\
constructor(label: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html), icon: @[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)() -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html)? = null, onClick: () -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html))

#### Parameters

common

| | |
|---|---|
| label | What this action does. A verb phrase. Short. |
| icon | Optional composable icon. Use androidx.compose.material.icons. |
| onClick | Called when the user selects this action. The FAB will close automatically. |