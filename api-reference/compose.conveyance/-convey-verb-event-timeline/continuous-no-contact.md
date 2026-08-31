//[convey](../../../index.md)/[compose.conveyance](../index.md)/[ConveyVerbEventTimeline](index.md)/[continuousNoContact](continuous-no-contact.md)

# continuousNoContact

[common]\
val [continuousNoContact](continuous-no-contact.md): [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html)

#### Parameters

common

| | |
|---|---|
| continuousNoContact | `during(E)` without `end(E)`: motion holds throughout, but no contact predicate ever fires — e.g. [ConveyVerbClass.PurePath](../-convey-verb-class/-pure-path/index.md)/[ConveyVerbClass.MannerAgent](../-convey-verb-class/-manner-agent/index.md) locomotion verbs (&quot;run&quot;, &quot;walk&quot;) which move but don't culminate in striking anything. Mutually exclusive with contactAtEnd by construction (see [ConveyVerbClass.toEventTimeline](../to-event-timeline.md)). |