//[convey](../../../index.md)/[compose.conveyance](../index.md)/[ConveyVerbClass](index.md)

# ConveyVerbClass

[common]\
enum [ConveyVerbClass](index.md) : [Enum](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-enum/index.html)&lt;[ConveyVerbClass](index.md)&gt; 

The deterministic, rule-based verb classification described in `docs/kinetic-text-verb-classification.md` — a full implementation of that report's architecture built on the real lexical resources it cites (Princeton WordNet 3.0, VerbNet 3.3), not a hand-curated word list.

Two layers, exactly as the report specifies:

1. 
   **WordNet domain fallback** (report §&quot;High-Level Domain Categorization via WordNet&quot;):     every one of WordNet's ~11,500 verb lemmas has a domain for *every one of its senses* —     one of the 15 lexicographer-file domains below (`verb.body` through `verb.weather`).     This is the guaranteed-coverage layer.
2. 
   **VerbNet refinement** (report §&quot;Event Timeline Modeling... via VerbNet&quot; and     §&quot;Addressing Granularity in Motion Verbs&quot;): where a *specific WordNet sense* is also a     member of a VerbNet class whose `SEMANTICS`/`PRED` predicates or Levin-class identity     resolve to one of the finer classes below (e.g. predicate `degradation_material_integrity`     → [Punctual](-punctual/index.md); the `run-51.3` &quot;Run verbs&quot; family → [MannerAgent](-manner-agent/index.md)), that sense's     classification is overridden to the finer class instead of its coarse domain.

Crucially, the override is keyed to the **exact WordNet sense** VerbNet linked (via each class member's `wn=` sense key), never applied lemma-wide — a verb's other, unrelated senses keep their own domain. Polysemy (a verb whose senses disagree on class) is resolved by [ConveyVerbLexicon](../-convey-verb-lexicon/index.md) using the Simplified Lesk algorithm the report names (§&quot;Deterministic Word Sense Disambiguation&quot;), scored against real WordNet glosses, when a context sentence is supplied; without context it falls back deterministically to the verb's primary (most frequent) WordNet sense — which is itself real, corpus-derived data (WordNet's senses are ordered by frequency in the SemCor-tagged corpus), not a guess.

See `docs/kinetic-text-verb-classification.md` for the source datasets and the generation pipeline that produced compose.conveyance.internal.ConveyVerbData, and for **known, honestly-documented limitations**: VerbNet's own classes sometimes group senses more broadly than intuition expects (e.g. &quot;yell&quot; resolves to [SubtleBody](-subtle-body/index.md) because its primary WordNet sense is VerbNet-linked to a class that treats sudden vocal exclamations as bodily/reflexive events alongside cough and sneeze — a real VerbNet judgment call, not a bug in this classifier), and Simplified Lesk can fail to disambiguate when context vocabulary doesn't literally overlap any candidate gloss (a well-known, inherent weakness of the algorithm, not particular to this implementation).

## Entries

| | |
|---|---|
| [Body](-body/index.md) | [common]<br>[Body](-body/index.md)<br>`verb.body`: groom, yawn, bleed. |
| [Change](-change/index.md) | [common]<br>[Change](-change/index.md)<br>`verb.change`: become, melt, grow. |
| [Cognition](-cognition/index.md) | [common]<br>[Cognition](-cognition/index.md)<br>`verb.cognition`: think, know, decide. |
| [Communication](-communication/index.md) | [common]<br>[Communication](-communication/index.md)<br>`verb.communication`: speak, inform, declare. |
| [Competition](-competition/index.md) | [common]<br>[Competition](-competition/index.md)<br>`verb.competition`: race, fight, win. |
| [Consumption](-consumption/index.md) | [common]<br>[Consumption](-consumption/index.md)<br>`verb.consumption`: eat, drink, smoke. |
| [Contact](-contact/index.md) | [common]<br>[Contact](-contact/index.md)<br>`verb.contact`: touch, hit, kick — also the VerbNet Hit-class refinement target. |
| [Creation](-creation/index.md) | [common]<br>[Creation](-creation/index.md)<br>`verb.creation`: build, compose, bake. |
| [Emotion](-emotion/index.md) | [common]<br>[Emotion](-emotion/index.md)<br>`verb.emotion`: love, fear, enjoy — also the VerbNet `emotional_state` refinement target. |
| [Motion](-motion/index.md) | [common]<br>[Motion](-motion/index.md)<br>`verb.motion`: move, travel, fly — unrefined; see [PurePath](-pure-path/index.md)/[MannerAgent](-manner-agent/index.md)/[SubtleBody](-subtle-body/index.md). |
| [Perception](-perception/index.md) | [common]<br>[Perception](-perception/index.md)<br>`verb.perception`: see, hear, feel — also the VerbNet `perceive` refinement target. |
| [Possession](-possession/index.md) | [common]<br>[Possession](-possession/index.md)<br>`verb.possession`: own, give, buy. |
| [Social](-social/index.md) | [common]<br>[Social](-social/index.md)<br>`verb.social`: marry, govern, cooperate. |
| [Stative](-stative/index.md) | [common]<br>[Stative](-stative/index.md)<br>`verb.stative`: be, exist, cost — definitionally static. |
| [Weather](-weather/index.md) | [common]<br>[Weather](-weather/index.md)<br>`verb.weather`: rain, snow, thunder. |
| [PurePath](-pure-path/index.md) | [common]<br>[PurePath](-pure-path/index.md)<br>VerbNet `escape-51.1`/`leave-51.2`. Report: &quot;constant-velocity... without manner.&quot; |
| [MannerAgent](-manner-agent/index.md) | [common]<br>[MannerAgent](-manner-agent/index.md)<br>VerbNet `run-51.3`/`waltz-51.5` (Levin's Run verbs). Report: &quot;an uneven gait.&quot; |
| [SubtleBody](-subtle-body/index.md) | [common]<br>[SubtleBody](-subtle-body/index.md)<br>VerbNet `body_internal_states-40.6`/`body_internal_motion-49.1`/`breathe-40.1.2`. |
| [StateMetaphor](-state-metaphor/index.md) | [common]<br>[StateMetaphor](-state-metaphor/index.md)<br>VerbNet `cooking-45.3` (`apply_heat`+`cooked` predicates). Report's Apply_heat example. |
| [Punctual](-punctual/index.md) | [common]<br>[Punctual](-punctual/index.md)<br>VerbNet `break-45.1` / any class with predicate `degradation_material_integrity`. |
| [Scalar](-scalar/index.md) | [common]<br>[Scalar](-scalar/index.md)<br>VerbNet `calibratable_cos-45.6`/`other_cos-45.4`: verbs of degree/value change with a defined endpoint (e.g. prices *soaring*). Narrower than the report's own Aktionsart &quot;Scalar&quot; row (which also groups plain accomplishment verbs like &quot;build&quot; or &quot;find&quot; by a telic/atelic distinction WordNet and VerbNet don't directly encode) — this case captures only the change-of-degree subset that VerbNet's own data actually supports. |
| [Unclassified](-unclassified/index.md) | [common]<br>[Unclassified](-unclassified/index.md)<br>Lemmatization succeeded but the lemma has no WordNet verb entry. Renders still. |

## Properties

| Name | Summary |
|---|---|
| [entries](entries.md) | [common]<br>val [entries](entries.md): [EnumEntries](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.enums/-enum-entries/index.html)&lt;[ConveyVerbClass](index.md)&gt;<br>Returns a representation of an immutable list of all enum entries, in the order they're declared. |
| [name](../../compose.conveyance.foundation/-convey-parallax-direction/-vertical/index.md#-372974862%2FProperties%2F1943965043) | [common]<br>expect val [name](../../compose.conveyance.foundation/-convey-parallax-direction/-vertical/index.md#-372974862%2FProperties%2F1943965043): [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html) |
| [ordinal](../../compose.conveyance.foundation/-convey-parallax-direction/-vertical/index.md#-739389684%2FProperties%2F1943965043) | [common]<br>expect val [ordinal](../../compose.conveyance.foundation/-convey-parallax-direction/-vertical/index.md#-739389684%2FProperties%2F1943965043): [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html) |

## Functions

| Name | Summary |
|---|---|
| [toConveyLife](../to-convey-life.md) | [common]<br>fun [ConveyVerbClass](index.md).[toConveyLife](../to-convey-life.md)(): [ConveyLife](../-convey-life/index.md)<br>Maps a resolved [ConveyVerbClass](index.md) to a concrete [ConveyLife](../-convey-life/index.md) profile. |
| [toEventTimeline](../to-event-timeline.md) | [common]<br>fun [ConveyVerbClass](index.md).[toEventTimeline](../to-event-timeline.md)(): [ConveyVerbEventTimeline](../-convey-verb-event-timeline/index.md)<br>The one static rule table behind [ConveyVerbEventTimeline](../-convey-verb-event-timeline/index.md): every [ConveyVerbClass](index.md) maps to exactly one timeline, deterministically, the same &quot;one flat classification, no keyframe timeline layer&quot; honesty [ConveyVerbLexicon.classify](../-convey-verb-lexicon/classify.md) itself already documents for `PRED`-to-`ConveyVerbClass` resolution. Classes with no physical interaction at all — the WordNet domains this library was never able to attach a VerbNet motion/contact predicate to, such as [ConveyVerbClass.Cognition](-cognition/index.md) or [ConveyVerbClass.Weather](-weather/index.md) — resolve to the all-false timeline: no forced translation, no manufactured collision. |
| [valueOf](value-of.md) | [common]<br>fun [valueOf](value-of.md)(value: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html)): [ConveyVerbClass](index.md)<br>Returns the enum constant of this type with the specified name. The string must match exactly an identifier used to declare an enum constant in this type. (Extraneous whitespace characters are not permitted.) |
| [values](values.md) | [common]<br>fun [values](values.md)(): [Array](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-array/index.html)&lt;[ConveyVerbClass](index.md)&gt;<br>Returns an array containing the constants of this enum type, in the order they're declared. |