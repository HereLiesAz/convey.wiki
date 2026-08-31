//[convey](../../index.md)/[compose.conveyance](index.md)/[conveyEmployment](convey-employment.md)

# conveyEmployment

[common]\
fun [Modifier](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.html).[conveyEmployment](convey-employment.md)(vararg jobs: [ConveyJob](-convey-job/index.md), ambient: [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html) = false): [Modifier](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.html)

Employment — Law 4: &quot;Every element does at least four jobs. Elements with fewer get merged; elements with none get deleted.&quot;

This is resourceful minimalism made checkable, the same way [conveyWeight](convey-weight.md) makes hierarchy checkable. Jobs are enumerable ([ConveyJob](-convey-job/index.md)) and every declared element names at least [ConveyEmploymentRegistry](-convey-employment-registry/index.md)'s minimum, or is honestly [ambient](convey-employment.md) instead of padded to fit.

`Invite`, `Progress`, and `Interrupt` travel together in spirit for an element that offers an act — see [compose.conveyance.foundation.ConveyOffer](../compose.conveyance.foundation/-convey-offer.md), which already carries all three for you — but this modifier never infers them: a job the registry credits without the code behind it existing is exactly the failure this law exists to catch, not a shortcut past declaring it.

```kotlin
Button(
    modifier = Modifier.conveyEmployment(
        ConveyJob.Invite, ConveyJob.Progress, ConveyJob.Confirm, ConveyJob.Interrupt,
    ),
    onClick = { submit() },
) { Text("Submit") }
```

An element that honestly can't carry the minimum may be declared [ambient](convey-employment.md) instead — deliberately exempt rather than padded — and the exemption is budgeted per surface (see [ConveyEmploymentRegistry.ambientBudget](-convey-employment-registry/ambient-budget.md)) so it cannot quietly become the norm:

```kotlin
Spacer(Modifier.conveyEmployment(ambient = true))
```

#### Parameters

common

| | |
|---|---|
| jobs | What this element does. Below the registry's minimum (default 4) and not [ambient](convey-employment.md) logs (or, in an Android debug build, throws) a violation. |
| ambient | Declares this element deliberately exempt from the minimum, rather than under-resourced. Budgeted per surface — see [ConveyEmploymentRegistry.ambientBudget](-convey-employment-registry/ambient-budget.md). |