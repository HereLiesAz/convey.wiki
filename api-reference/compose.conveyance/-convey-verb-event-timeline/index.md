//[convey](../../../index.md)/[compose.conveyance](../index.md)/[ConveyVerbEventTimeline](index.md)

# ConveyVerbEventTimeline

data class [ConveyVerbEventTimeline](index.md)(val approaches: [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html), val contactAtEnd: [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html), val continuousNoContact: [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html), val possessionTransfer: [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html))

A verb's action decomposed onto the `start(E)`/`during(E)`/`end(E)` timeline `docs/Procedural Animation of Subject-Verb-Object Typography.md` describes (§&quot;VerbNet and the Application of Semantic Predicates&quot;) — but, per that doc's own &quot;Implementation status&quot; section, only as much of that structure as this library can actually drive: four booleans, not a general predicate-logic representation. [ConveySvoScene](../-convey-svo-scene.md)'s force simulator reads three of them directly (approaches, contactAtEnd, continuousNoContact) to drive translation and collision; possessionTransfer records [ConveyVerbClass.Possession](../-convey-verb-class/-possession/index.md)'s own give/take approximation but is not yet read by the simulator — [ConveySvoScene](../-convey-svo-scene.md) currently animates every contact-ending verb identically, so a giving verb and a taking verb produce the same collision animation today. See [ConveyVerbClass.toEventTimeline](../to-event-timeline.md) for the one static rule table mapping each classified verb to one of these.

#### Parameters

common

| | |
|---|---|
| approaches | `start(E)`/`during(E)`: the subject should translate toward the object over the course of the animation. False for verbs with no spatial component at all (e.g. [ConveyVerbClass.Emotion](../-convey-verb-class/-emotion/index.md), [ConveyVerbClass.Stative](../-convey-verb-class/-stative/index.md)) — those render with idle motion only, never forced into a manufactured translation the verb doesn't call for. |
| contactAtEnd | `end(E)`: `contact(end(E), Agent, Patient)` holds — the subject's translation should terminate in an actual collision against the object, triggering ConveySpringMassBody squash-and-stretch on the object that receives it. |
| continuousNoContact | `during(E)` without `end(E)`: motion holds throughout, but no contact predicate ever fires — e.g. [ConveyVerbClass.PurePath](../-convey-verb-class/-pure-path/index.md)/[ConveyVerbClass.MannerAgent](../-convey-verb-class/-manner-agent/index.md) locomotion verbs (&quot;run&quot;, &quot;walk&quot;) which move but don't culminate in striking anything. Mutually exclusive with contactAtEnd by construction (see [ConveyVerbClass.toEventTimeline](../to-event-timeline.md)). |
| possessionTransfer | [ConveyVerbClass.Possession](../-convey-verb-class/-possession/index.md)'s own approximation: the report's Give-13.1 &quot;Theme moves from Agent to Recipient&quot; case. Since this class covers both giving and taking without a further predicate breakdown to distinguish them (a real distinction would need VerbNet's own `Recipient`/`Source` thematic-role data, which isn't shipped here — see the SVO doc's &quot;Implementation status&quot;), it is approximated uniformly as attraction between subject and object with contact, rather than a directional hand-off. |

## Constructors

| | |
|---|---|
| [ConveyVerbEventTimeline](-convey-verb-event-timeline.md) | [common]<br>constructor(approaches: [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html), contactAtEnd: [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html), continuousNoContact: [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html), possessionTransfer: [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html)) |

## Properties

| Name | Summary |
|---|---|
| [approaches](approaches.md) | [common]<br>val [approaches](approaches.md): [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html) |
| [contactAtEnd](contact-at-end.md) | [common]<br>val [contactAtEnd](contact-at-end.md): [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html) |
| [continuousNoContact](continuous-no-contact.md) | [common]<br>val [continuousNoContact](continuous-no-contact.md): [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html) |
| [possessionTransfer](possession-transfer.md) | [common]<br>val [possessionTransfer](possession-transfer.md): [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html) |