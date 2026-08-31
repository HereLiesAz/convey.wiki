//[convey](../../index.md)/[compose.conveyance](index.md)/[conveyInert](convey-inert.md)

# conveyInert

[common]\
fun [Modifier](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.html).[conveyInert](convey-inert.md)(reason: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html) = &quot;&quot;): [Modifier](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.html)

Marks an element as having no interactive affordance — it is Ghost by nature. This is not an empty modifier. This is an explicit declaration: &quot;I know this element does nothing, and that is intentional.&quot;

In audit mode, elements without either [conveyAffordance](convey-affordance.md) or [conveyInert](convey-inert.md) are flagged as &quot;affordance unknown&quot; — the system cannot tell if you forgot or intended passivity.