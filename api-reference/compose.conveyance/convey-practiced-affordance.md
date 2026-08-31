//[convey](../../index.md)/[compose.conveyance](index.md)/[conveyPracticedAffordance](convey-practiced-affordance.md)

# conveyPracticedAffordance

[common]\
fun [Modifier](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.html).[conveyPracticedAffordance](convey-practiced-affordance.md)(key: [Any](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-any/index.html), affordance: [ConveyAffordance](-convey-affordance/index.md), registry: [ConveyPracticeRegistry](-convey-practice-registry/index.md)? = null, grammar: [ConveyGrammar](-convey-grammar/index.md) = ConveyGrammar.Default): [Modifier](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.html)

[Modifier.conveyAffordance](convey-affordance.md), gated by practice: once [key](convey-practiced-affordance.md)'s recorded operation count is greater than zero, [affordance](convey-practiced-affordance.md) is silently replaced with [ConveyAffordance.None](-convey-affordance/-none/index.md) — the Tell already taught its lesson once; teaching it again is not compassion, it's noise.