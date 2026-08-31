//[convey](../../../index.md)/[compose.conveyance.foundation](../index.md)/[ConveyFabAction](index.md)

# ConveyFabAction

data class [ConveyFabAction](index.md)(val label: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html), val icon: @[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)() -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html)? = null, val onClick: () -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html))

A single action inside an expanded [ConveyFab](../-convey-fab.md).

#### Parameters

common

| | |
|---|---|
| label | What this action does. A verb phrase. Short. |
| icon | Optional composable icon. Use androidx.compose.material.icons. |
| onClick | Called when the user selects this action. The FAB will close automatically. |

## Constructors

| | |
|---|---|
| [ConveyFabAction](-convey-fab-action.md) | [common]<br>constructor(label: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html), icon: @[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)() -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html)? = null, onClick: () -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html)) |

## Properties

| Name | Summary |
|---|---|
| [icon](icon.md) | [common]<br>val [icon](icon.md): @[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)() -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html)? |
| [label](label.md) | [common]<br>val [label](label.md): [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html) |
| [onClick](on-click.md) | [common]<br>val [onClick](on-click.md): () -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html) |