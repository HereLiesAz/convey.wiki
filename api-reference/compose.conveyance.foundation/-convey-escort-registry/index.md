//[convey](../../../index.md)/[compose.conveyance.foundation](../index.md)/[ConveyEscortRegistry](index.md)

# ConveyEscortRegistry

[common]\
@[Stable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Stable.html)

class [ConveyEscortRegistry](index.md)

Tracks where each [ConveyGate](../-convey-gate/index.md) identity physically lives on a surface, so a blocked [ConveyEscorted](../-convey-escorted.md) can travel there. Elements register their location via [Modifier.conveyGateLocation](../convey-gate-location.md); nothing needs to be wired up manually beyond that.

## Constructors

| | |
|---|---|
| [ConveyEscortRegistry](-convey-escort-registry.md) | [common]<br>constructor() |

## Functions

| Name | Summary |
|---|---|
| [escortTo](escort-to.md) | [common]<br>suspend fun [escortTo](escort-to.md)(identity: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html))<br>Brings the element at [identity](escort-to.md)'s registered location into view and focuses it. Does nothing if no element has registered that identity. |