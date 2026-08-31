//[convey](../../index.md)/[compose.conveyance.foundation](index.md)/[ConveyConstruct](-convey-construct.md)

# ConveyConstruct

[common]\

@[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)

fun [ConveyConstruct](-convey-construct.md)(purpose: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html), weight: [ConveyWeight](../compose.conveyance/-convey-weight/index.md) = ConveyWeight.Secondary, produces: [ConveyOutcome](-convey-outcome/index.md) = ConveyOutcome.Unspecified, modifier: [Modifier](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.html) = Modifier, content: @[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)() -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html))

The &quot;digging the hole&quot; composable.

The Manifesto's sharpest line: &quot;A well-placed construction vehicle can do more than miles of traffic cones.&quot; Every element should be digging, not standing around.

[ConveyConstruct](-convey-construct.md) wraps a composable with a declared purpose. The purpose is not shown to the user — it is documentation that the system can read. In audit mode, [ConveyConstruct](-convey-construct.md) can answer: &quot;What does this element do?&quot; If the answer is nothing, the element should not exist.

This is the runtime equivalent of the Manifesto's Step 1: Eradicate Explicit Instruction. You cannot eradicate what you cannot identify. [ConveyConstruct](-convey-construct.md) makes purpose explicit at the code level, which forces the question to be answered.

```kotlin
ConveyConstruct(
    purpose = "Advance the user to the next step in the checkout flow",
    weight = ConveyWeight.Hero,
    produces = ConveyOutcome.Navigate("checkout/confirmation"),
) {
    Button(onClick = { goToConfirmation() }) {
        Text("Continue to Payment")
    }
}
```

Elements without a declared purpose are flagged in audit output. Elements that declare a purpose but receive zero interactions are flagged separately — they exist but are never reached. That is a design failure, not a code failure.

#### Parameters

common

| | |
|---|---|
| purpose | What this element does. A verb phrase. &quot;Shows the user their cart total.&quot; &quot;Submits the form.&quot; &quot;Collapses the filter panel.&quot; |
| weight | This element's position in the visual hierarchy. |
| produces | What happens when the user interacts successfully. Optional but encouraged. |
| content | The element itself. |