//[convey](../../../index.md)/[compose.conveyance](../index.md)/[ConveyVerbEventTimeline](index.md)/[possessionTransfer](possession-transfer.md)

# possessionTransfer

[common]\
val [possessionTransfer](possession-transfer.md): [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html)

#### Parameters

common

| | |
|---|---|
| possessionTransfer | [ConveyVerbClass.Possession](../-convey-verb-class/-possession/index.md)'s own approximation: the report's Give-13.1 &quot;Theme moves from Agent to Recipient&quot; case. Since this class covers both giving and taking without a further predicate breakdown to distinguish them (a real distinction would need VerbNet's own `Recipient`/`Source` thematic-role data, which isn't shipped here — see the SVO doc's &quot;Implementation status&quot;), it is approximated uniformly as attraction between subject and object with contact, rather than a directional hand-off. |