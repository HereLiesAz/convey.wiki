//[convey](../../../index.md)/[compose.conveyance.foundation](../index.md)/[ConveyOutcome](index.md)

# ConveyOutcome

sealed interface [ConveyOutcome](index.md)

What an element produces when the user interacts with it.

Used by the audit system to verify that every Primary and Hero element actually leads somewhere. An element that produces nothing is not Primary.

#### Inheritors

| |
|---|
| [Unspecified](-unspecified/index.md) |
| [Navigate](-navigate/index.md) |
| [StateChange](-state-change/index.md) |
| [ExternalAction](-external-action/index.md) |
| [Reveal](-reveal/index.md) |
| [Inert](-inert/index.md) |

## Types

| Name | Summary |
|---|---|
| [ExternalAction](-external-action/index.md) | [common]<br>data class [ExternalAction](-external-action/index.md)(val description: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html)) : [ConveyOutcome](index.md)<br>An external action (network call, hardware, system call). |
| [Inert](-inert/index.md) | [common]<br>data class [Inert](-inert/index.md)(val reason: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html)) : [ConveyOutcome](index.md)<br>This element produces no outcome by design. Explicitly documented inertness. |
| [Navigate](-navigate/index.md) | [common]<br>data class [Navigate](-navigate/index.md)(val route: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html)) : [ConveyOutcome](index.md)<br>Navigation to a new destination. The route is your navigation graph key. |
| [Reveal](-reveal/index.md) | [common]<br>data class [Reveal](-reveal/index.md)(val what: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html)) : [ConveyOutcome](index.md)<br>Revealing or hiding content within the surface. |
| [StateChange](-state-change/index.md) | [common]<br>data class [StateChange](-state-change/index.md)(val description: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html)) : [ConveyOutcome](index.md)<br>A state change within the current surface. |
| [Unspecified](-unspecified/index.md) | [common]<br>data object [Unspecified](-unspecified/index.md) : [ConveyOutcome](index.md)<br>No declared outcome. The system will flag this in audit for Primary/Hero elements. |