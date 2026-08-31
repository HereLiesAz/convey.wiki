//[convey](../../index.md)/[compose.conveyance](index.md)/[ConveySvoScene](-convey-svo-scene.md)

# ConveySvoScene

[common]\

@[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)

fun [ConveySvoScene](-convey-svo-scene.md)(sentence: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html), style: [TextStyle](https://developer.android.com/reference/kotlin/androidx/compose/ui/text/TextStyle.html) = TextStyle.Default, sceneWidth: [Dp](https://developer.android.com/reference/kotlin/androidx/compose/ui/unit/Dp.html) = 320.dp, sceneHeight: [Dp](https://developer.android.com/reference/kotlin/androidx/compose/ui/unit/Dp.html) = 96.dp, modifier: [Modifier](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.html) = Modifier, grammar: [ConveyGrammar](-convey-grammar/index.md) = LocalConveyGrammar.current)

The top-level orchestrating composable synthesizing every real piece built for `docs/Procedural Animation of Subject-Verb-Object Typography.md`: [parseSvoHeuristic](parse-svo-heuristic.md) splits the sentence, [ConveyNounLexicon](-convey-noun-lexicon/index.md) classifies the subject and object's animacy and countability, [ConveyVerbLexicon](-convey-verb-lexicon/index.md)/[ConveyVerbClass.toEventTimeline](to-event-timeline.md) classify the verb onto a physical event timeline, and [compose.conveyance.foundation.ConveyForceDynamics](../compose.conveyance.foundation/-convey-force-dynamics/index.md)'s pure-Kotlin simulator drives the subject word toward the object word accordingly, entirely via [Animatable](https://developer.android.com/reference/kotlin/androidx/compose/animation/core/Animatable.html)s read in the draw phase — the same reactive pattern [Modifier.conveyRipple](convey-ripple.md) already uses, never a non-reactive `var`:

- 
   A verb whose [ConveyVerbEventTimeline.approaches](-convey-verb-event-timeline/approaches.md) is true translates the subject toward the object over time via [ConveyRigidBody](../compose.conveyance.foundation/-convey-rigid-body/index.md) under [ConveyForceDynamics.attraction](../compose.conveyance.foundation/-convey-force-dynamics/attraction.md).
- 
   [ConveyVerbEventTimeline.contactAtEnd](-convey-verb-event-timeline/contact-at-end.md) stops the subject on actual collision and fires a [ConveySpringMassBody](../compose.conveyance.foundation/-convey-spring-mass-body/index.md) impulse on the object, read back as a squash/stretch scale — real variable-font axis interpolation per the report's own §&quot;Variable Fonts and Parametric Axes&quot; isn't reliably available across every Compose Multiplatform target, so this is scale-transform squash-and-stretch instead, deliberately, everywhere.
- 
   An [ConveyNounAnimacy.Animate](-convey-noun-animacy/-animate/index.md) subject additionally receives [ConveyGaitOscillator](../compose.conveyance.foundation/-convey-gait-oscillator/index.md)'s bob/tilt approximation, keyed to its own translation speed, standing in for true multi-bone IK (see [ConveySpringMassBody](../compose.conveyance.foundation/-convey-spring-mass-body/index.md)'s own doc comment, and the SVO doc's &quot;Implementation status&quot;, for why real IK solving is out of scope).
- 
   A [ConveyNounCountability.Mass](-convey-noun-countability/-mass/index.md) object keeps wobbling after contact (the spring's own natural decay) rather than settling instantly — the &quot;soft-body wobble&quot; a count-noun object doesn't get.

Word-as-image morphing (diffusion-guided glyph warping) is explicitly **not** attempted here — see the SVO doc's &quot;Implementation status&quot; for why. The subject and object render as plain, unmorphed kinetic text; only their *position, scale, and rotation* are driven by the simulation.

A sentence [parseSvoHeuristic](parse-svo-heuristic.md) can't confidently split (fewer than 3 words, or no object remains after a verb guess) falls back to [ConveyKineticSentence](-convey-kinetic-sentence.md) — ordinary per-word kinetic text — rather than forcing a scene that has nothing real to simulate.

#### Parameters

common

| | |
|---|---|
| sceneWidth | The simulation's horizontal extent — also the subject's target travel distance. |
| sceneHeight | The simulation's vertical extent, reserved for the verb's own label and gait bob. |