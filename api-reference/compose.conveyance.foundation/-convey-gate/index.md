//[convey](../../../index.md)/[compose.conveyance.foundation](../index.md)/[ConveyGate](index.md)

# ConveyGate

[common]\
@[Immutable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Immutable.html)

class [ConveyGate](index.md)(val identity: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html), val isSatisfied: () -&gt; [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html))

The framework's replacement for disabled controls, validation error summaries, and &quot;please complete all required fields.&quot;

A [ConveyGate](index.md) is a condition standing between a person and an act, and — the part a plain `enabled: Boolean` cannot express — it knows where it lives. Pressing a blocked [ConveyEscorted](../-convey-escorted.md) does not do nothing, and does not show a message. The element resists at the point of contact (a small Refuse shake) and then carries the person to the gate: the element registered at that gate's location is brought into view and focused.

Two conventional constructs collapse into this one mechanism: the disabled control and the &quot;jump to first error&quot; affordance. And the emotional register changes with it. A greyed-out button says *you failed to read the rules*. An escort says *come on, it's this way* — same information, opposite treatment of the person's dignity.

```kotlin
val emailGate = remember { ConveyGate("email") { email.isNotBlank() } }

OutlinedTextField(
    value = email,
    onValueChange = { email = it },
    modifier = Modifier.conveyGateLocation(emailGate),
)

ConveyEscorted(gate = emailGate, onClick = { submit() }) { satisfied ->
    Text(if (satisfied) "Submit" else "Submit")
}
```

## Constructors

| | |
|---|---|
| [ConveyGate](-convey-gate.md) | [common]<br>constructor(identity: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html), isSatisfied: () -&gt; [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html)) |

## Properties

| Name | Summary |
|---|---|
| [identity](identity.md) | [common]<br>val [identity](identity.md): [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html) |
| [isSatisfied](is-satisfied.md) | [common]<br>val [isSatisfied](is-satisfied.md): () -&gt; [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html) |