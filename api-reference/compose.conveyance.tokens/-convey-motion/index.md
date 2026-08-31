//[convey](../../../index.md)/[compose.conveyance.tokens](../index.md)/[ConveyMotion](index.md)

# ConveyMotion

[common]\
object [ConveyMotion](index.md)

Physics-first motion system.

Every spring here has a name that describes what it communicates to the user, not how it behaves mathematically. &quot;Snappy&quot; because the user feels their touch acknowledged immediately. &quot;Deliberate&quot; because slow motion signals weight and consequence. &quot;Elastic&quot; because the overshoot communicates playfulness and life.

The parameters are deliberate. Do not adjust them for aesthetic reasons. If you need different motion, add a new named spec to your ConveyGrammar. If you adjust these, you are changing what the library communicates — you are editing the meaning, not the styling.

Duration tokens follow Material 3's scale, because that scale was researched. We do not invent duration scales. We use the one that works.

## Types

| Name | Summary |
|---|---|
| [Duration](-duration/index.md) | [common]<br>object [Duration](-duration/index.md) |
| [Easing](-easing/index.md) | [common]<br>object [Easing](-easing/index.md) |

## Properties

| Name | Summary |
|---|---|
| [Deliberate](-deliberate.md) | [common]<br>val [Deliberate](-deliberate.md): [SpringSpec](https://developer.android.com/reference/kotlin/androidx/compose/animation/core/SpringSpec.html)&lt;[Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html)&gt;<br>Slow and weighted. Implies the element has mass or consequence. Use for: revealing important content, dialogs, heavy data. Communicates: &quot;Pay attention. This matters.&quot; |
| [Elastic](-elastic.md) | [common]<br>val [Elastic](-elastic.md): [SpringSpec](https://developer.android.com/reference/kotlin/androidx/compose/animation/core/SpringSpec.html)&lt;[Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html)&gt;<br>Moderate overshoot. Suggests life, personality, delight. Use SPARINGLY. Reserve for hero moments and first-run experiences. Communicates: &quot;This system is alive and glad you're here.&quot; Warning: overuse destroys the effect. One elastic spring per screen, maximum. |
| [Enter](-enter.md) | [common]<br>val [Enter](-enter.md): [TweenSpec](https://developer.android.com/reference/kotlin/androidx/compose/animation/core/TweenSpec.html)&lt;[Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html)&gt;<br>Deliberate entrance for content that wants to be read. Decelerates into position — fast start, slow settle. |
| [Exit](-exit.md) | [common]<br>val [Exit](-exit.md): [TweenSpec](https://developer.android.com/reference/kotlin/androidx/compose/animation/core/TweenSpec.html)&lt;[Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html)&gt;<br>Fast linear exit. Content leaving doesn't need spring — it just goes. Springs on exit slow down the thing the user has already moved past. |
| [Heroic](-heroic.md) | [common]<br>val [Heroic](-heroic.md): [SpringSpec](https://developer.android.com/reference/kotlin/androidx/compose/animation/core/SpringSpec.html)&lt;[Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html)&gt;<br>Strong overshoot. Maximum expressiveness. Use ONCE per significant user achievement. Not per screen. Per achievement. Communicates: &quot;You did something important. The system is celebrating with you.&quot; |
| [Interrupt](-interrupt.md) | [common]<br>val [Interrupt](-interrupt.md): [SnapSpec](https://developer.android.com/reference/kotlin/androidx/compose/animation/core/SnapSpec.html)&lt;[Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html)&gt;<br>Error states do not animate. They interrupt. An animated error message says &quot;this error is part of the flow.&quot; A snap says &quot;stop. something is wrong.&quot; |
| [Snappy](-snappy.md) | [common]<br>val [Snappy](-snappy.md): [SpringSpec](https://developer.android.com/reference/kotlin/androidx/compose/animation/core/SpringSpec.html)&lt;[Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html)&gt;<br>Immediate acknowledgment. No perceptible latency between touch and response. Use for: pressed states, toggle switches, immediate feedback. Communicates: &quot;I heard you.&quot; |
| [Standard](-standard.md) | [common]<br>val [Standard](-standard.md): [SpringSpec](https://developer.android.com/reference/kotlin/androidx/compose/animation/core/SpringSpec.html)&lt;[Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html)&gt;<br>Purposeful but unhurried. Confident motion that doesn't rush. Use for: navigation, layout shifts, most state transitions. Communicates: &quot;Something changed, and this is where you are now.&quot; |