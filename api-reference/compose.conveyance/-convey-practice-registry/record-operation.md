//[convey](../../../index.md)/[compose.conveyance](../index.md)/[ConveyPracticeRegistry](index.md)/[recordOperation](record-operation.md)

# recordOperation

[common]\
fun [recordOperation](record-operation.md)(key: [Any](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-any/index.html))

Records one genuine operation of the element identified by [key](record-operation.md). Call this from the actual interaction handler (e.g. inside `onClick`) — not from composition, since a recomposition is not a person doing the thing.