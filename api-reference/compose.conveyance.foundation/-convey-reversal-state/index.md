//[convey](../../../index.md)/[compose.conveyance.foundation](../index.md)/[ConveyReversalState](index.md)

# ConveyReversalState

[common]\
@[Stable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Stable.html)

class [ConveyReversalState](index.md)&lt;[T](index.md)&gt;(initial: [List](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.collections/-list/index.html)&lt;[T](index.md)&gt; = emptyList())

The framework's replacement for confirmation dialogs, undo snackbars, and trash/archive round-trips.

A destroyed subject does not vanish behind a modal, and its undo does not live in a bar at the bottom of the screen that steals the space and then leaves. It collapses in place into a compact, reversible residue — occupying the space it held, in the position it held, for a window. Tapping the residue restores the subject. Letting the window elapse lets it go.

The reversal is located in the world, which is where a person's hand already is — not in a modal before the fact, and not in an orphaned report after it.

Not named `ConveyGhost`: [compose.conveyance.ConveyWeight.Ghost](../../compose.conveyance/-convey-weight/-ghost/index.md) already names a different, unrelated concept in this library (a present-but-inert element, explicitly non-interactive). This is the framework's *other* &quot;Ghost&quot; — the reversible residue of a destroyed subject — so it gets its own name here to avoid two meanings for one identifier.

```kotlin
val state = remember { ConveyReversalState(initial = messages) }

LazyColumn {
    items(state.items, key = { it.id }) { message ->
        ConveyReversal(item = message, state = state) {
            MessageRow(message, onDelete = { state.destroy(message) })
        }
    }
}
```

## Constructors

| | |
|---|---|
| [ConveyReversalState](-convey-reversal-state.md) | [common]<br>constructor(initial: [List](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.collections/-list/index.html)&lt;[T](index.md)&gt; = emptyList()) |

## Properties

| Name | Summary |
|---|---|
| [items](items.md) | [common]<br>var [items](items.md): [List](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.collections/-list/index.html)&lt;[T](index.md)&gt; |
| [pending](pending.md) | [common]<br>var [pending](pending.md): [T](index.md)? |

## Functions

| Name | Summary |
|---|---|
| [commit](commit.md) | [common]<br>fun [commit](commit.md)()<br>Commits the pending destruction immediately, removing it from [items](items.md). Called automatically when a [ConveyReversal](../-convey-reversal.md)'s window elapses; safe to call when nothing is pending. |
| [destroy](destroy.md) | [common]<br>fun [destroy](destroy.md)(item: [T](index.md))<br>Marks [item](destroy.md) for destruction: it starts showing its residue instead of its ordinary content. Only one reversal window is open at a time — a prior pending item commits immediately first. |
| [restore](restore.md) | [common]<br>fun [restore](restore.md)()<br>Cancels the pending destruction. [pending](pending.md) returns to ordinary display. |