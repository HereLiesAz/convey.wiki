//[convey](../../index.md)/[compose.conveyance.foundation](index.md)/[ConveyOffer](-convey-offer.md)

# ConveyOffer

[common]\

@[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)

fun [ConveyOffer](-convey-offer.md)(purpose: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html), phase: [ConveyOfferPhase](-convey-offer-phase/index.md), onInvoke: () -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html), weight: [ConveyWeight](../compose.conveyance/-convey-weight/index.md) = ConveyWeight.Secondary, outcome: [ConveyOutcome](-convey-outcome/index.md) = ConveyOutcome.Unspecified, gate: [ConveyGate](-convey-gate/index.md)? = null, onInterrupt: () -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html)? = null, escortRegistry: [ConveyEscortRegistry](-convey-escort-registry/index.md) = LocalConveyEscortRegistry.current, targetShape: [Shape](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Shape.html) = ConveyShape.Medium, targetColor: [Color](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Color.html) = Color.Unspecified, targetContentColor: [Color](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Color.html) = Color.Unspecified, targetWidth: [Dp](https://developer.android.com/reference/kotlin/androidx/compose/ui/unit/Dp.html)? = null, targetHeight: [Dp](https://developer.android.com/reference/kotlin/androidx/compose/ui/unit/Dp.html)? = null, grammar: [ConveyGrammar](../compose.conveyance/-convey-grammar/index.md) = LocalConveyGrammar.current, modifier: [Modifier](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.html) = Modifier, content: @[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)[ConveyStateScope](-convey-state-scope/index.md).(phase: [ConveyOfferPhase](-convey-offer-phase/index.md)) -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html))

The framework's `Act`, offered — one declaration carrying what four separate primitives in this library only offer piecemeal:

- 
   [purpose](-convey-offer.md)/[weight](-convey-offer.md)/[outcome](-convey-offer.md) are [ConveyConstruct](-convey-construct.md)'s audit trail: what this is for, and what it produces.
- 
   [gate](-convey-offer.md), if set, means this act is blocked until [ConveyGate.isSatisfied](-convey-gate/is-satisfied.md); invoking it while blocked performs the Refuse-and-escort sequence (see ConveyEscort) instead of calling [onInvoke](-convey-offer.md).
- 
   [onInterrupt](-convey-offer.md), if set, is what Law 4 calls the act's owed fourth job: a way to stop it while it is in [ConveyOfferPhase.Progress](-convey-offer-phase/-progress/index.md).
- 
   [ConveyOfferPhase.Invite](-convey-offer-phase/-invite/index.md)/`.Progress`/`.Success`/`.Failure`/`.Interrupted` render from the same pixels via [ConveyStateHost](-convey-state-host.md), which this builds on directly.

A *destructive* act's required inverse is not a parameter here — it is [ConveyReversal](-convey-reversal.md) wrapping this composable, with `onInvoke` calling [ConveyReversalState.destroy](-convey-reversal-state/destroy.md):

```kotlin
ConveyReversal(item = message, state = reversalState) {
    ConveyOffer(
        purpose = "Delete this message",
        phase = ConveyOfferPhase.Invite,
        onInvoke = { reversalState.destroy(message) },
    ) { Text("Delete") }
}
```

A non-destructive example:

```kotlin
val emailGate = remember { ConveyGate("email") { email.isNotBlank() } }
var phase by remember { mutableStateOf(ConveyOfferPhase.Invite) }

ConveyOffer(
    purpose = "Send the invoice to the client",
    weight = ConveyWeight.Primary,
    outcome = ConveyOutcome.StateChange("invoice sent"),
    gate = emailGate,
    phase = phase,
    onInvoke = {
        scope.launch {
            phase = ConveyOfferPhase.Progress
            phase = if (send()) ConveyOfferPhase.Success else ConveyOfferPhase.Failure
        }
    },
) { p ->
    when (p) {
        ConveyOfferPhase.Invite, ConveyOfferPhase.Failure -> Text("Send")
        ConveyOfferPhase.Progress -> CircularProgressIndicator(Modifier.conveyYield(ConveyYield.Indeterminate()))
        ConveyOfferPhase.Success -> Icon(Icons.Default.Check, null)
        ConveyOfferPhase.Interrupted -> Text("Cancelled")
    }
}
```

#### Parameters

common

| | |
|---|---|
| purpose | See [ConveyConstruct](-convey-construct.md). Required — every offered act declares what it is for. |
| phase | The act's current [ConveyOfferPhase](-convey-offer-phase/index.md), owned by the caller: [ConveyOffer](-convey-offer.md) renders it, it does not drive it, since only the caller's own work knows when it settles. |
| onInvoke | Called when the act is pressed during [ConveyOfferPhase.Invite](-convey-offer-phase/-invite/index.md) or [ConveyOfferPhase.Failure](-convey-offer-phase/-failure/index.md), with [gate](-convey-offer.md) (if any) satisfied. |
| weight | See [ConveyConstruct](-convey-construct.md)/[compose.conveyance.ConveyWeight](../compose.conveyance/-convey-weight/index.md). |
| outcome | See [ConveyConstruct](-convey-construct.md)/[compose.conveyance.foundation.ConveyOutcome](-convey-outcome/index.md). |
| gate | If set, blocks [onInvoke](-convey-offer.md) until satisfied — see ConveyEscort. |
| onInterrupt | If set, pressing during [ConveyOfferPhase.Progress](-convey-offer-phase/-progress/index.md) calls this instead of doing nothing. If null, the act cannot be interrupted once in progress. |