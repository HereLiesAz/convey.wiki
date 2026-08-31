//[convey](../../../index.md)/[compose.conveyance](../index.md)/[ConveyVerbEventTimeline](index.md)/[approaches](approaches.md)

# approaches

[common]\
val [approaches](approaches.md): [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html)

#### Parameters

common

| | |
|---|---|
| approaches | `start(E)`/`during(E)`: the subject should translate toward the object over the course of the animation. False for verbs with no spatial component at all (e.g. [ConveyVerbClass.Emotion](../-convey-verb-class/-emotion/index.md), [ConveyVerbClass.Stative](../-convey-verb-class/-stative/index.md)) — those render with idle motion only, never forced into a manufactured translation the verb doesn't call for. |