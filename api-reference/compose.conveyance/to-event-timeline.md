//[convey](../../index.md)/[compose.conveyance](index.md)/[toEventTimeline](to-event-timeline.md)

# toEventTimeline

[common]\
fun [ConveyVerbClass](-convey-verb-class/index.md).[toEventTimeline](to-event-timeline.md)(): [ConveyVerbEventTimeline](-convey-verb-event-timeline/index.md)

The one static rule table behind [ConveyVerbEventTimeline](-convey-verb-event-timeline/index.md): every [ConveyVerbClass](-convey-verb-class/index.md) maps to exactly one timeline, deterministically, the same &quot;one flat classification, no keyframe timeline layer&quot; honesty [ConveyVerbLexicon.classify](-convey-verb-lexicon/classify.md) itself already documents for `PRED`-to-`ConveyVerbClass` resolution. Classes with no physical interaction at all — the WordNet domains this library was never able to attach a VerbNet motion/contact predicate to, such as [ConveyVerbClass.Cognition](-convey-verb-class/-cognition/index.md) or [ConveyVerbClass.Weather](-convey-verb-class/-weather/index.md) — resolve to the all-false timeline: no forced translation, no manufactured collision.