//[convey](../../../index.md)/[compose.conveyance.foundation](../index.md)/[ConveyYield](index.md)

# ConveyYield

sealed interface [ConveyYield](index.md)

The framework's replacement for spinners, progress bars, loading skeletons, and &quot;please wait.&quot;

The engaged element deforms under load, in place, instead of a separate progress object appearing beside it. A separate object severs the link between what a person touched and what is happening — precisely the link they are trying to learn. [conveyYield](../convey-yield.md) keeps that link by having the same pixels the person touched fill and compress as the work proceeds.

[ConveyYield.Determinate](-determinate/index.md) deforms proportionally to [ConveyYield.Determinate.progress](-determinate/progress.md). [ConveyYield.Indeterminate](-indeterminate/index.md) deforms rhythmically, looping until the state changes away from it — there is no separate &quot;how long is this&quot; question for the person to ask, because the element visibly keeps working until it stops.

```kotlin
var yield by remember { mutableStateOf<ConveyYield>(ConveyYield.Idle) }

Button(
    onClick = {
        scope.launch {
            yield = ConveyYield.Indeterminate()
            submit()
            yield = ConveyYield.Idle
        }
    },
    modifier = Modifier.conveyYield(yield),
) { Text("Submit") }
```

#### Inheritors

| |
|---|
| [Idle](-idle/index.md) |
| [Determinate](-determinate/index.md) |
| [Indeterminate](-indeterminate/index.md) |

## Types

| Name | Summary |
|---|---|
| [Determinate](-determinate/index.md) | [common]<br>data class [Determinate](-determinate/index.md)(val progress: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html)) : [ConveyYield](index.md)<br>Engaged, with a known completion fraction. The element deforms proportionally to progress (coerced to `0f..1f`). |
| [Idle](-idle/index.md) | [common]<br>data object [Idle](-idle/index.md) : [ConveyYield](index.md)<br>Not engaged. No deformation. |
| [Indeterminate](-indeterminate/index.md) | [common]<br>data class [Indeterminate](-indeterminate/index.md)(val period: [Long](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-long/index.html) = 1100) : [ConveyYield](index.md)<br>Engaged, with no known completion fraction. The element deforms rhythmically, looping every periodms, until the state changes away from [Indeterminate](-indeterminate/index.md). |