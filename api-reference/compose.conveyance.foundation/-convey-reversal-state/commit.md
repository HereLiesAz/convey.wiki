//[convey](../../../index.md)/[compose.conveyance.foundation](../index.md)/[ConveyReversalState](index.md)/[commit](commit.md)

# commit

[common]\
fun [commit](commit.md)()

Commits the pending destruction immediately, removing it from [items](items.md). Called automatically when a [ConveyReversal](../-convey-reversal.md)'s window elapses; safe to call when nothing is pending.