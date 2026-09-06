//[convey](../../index.md)/[compose.conveyance.tokens](index.md)/[step](step.md)

# step

[common]\
fun [ConveyExpressiveType](-convey-expressive-type/index.md).[step](step.md)(name: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html)): [TextStyle](https://developer.android.com/reference/kotlin/androidx/compose/ui/text/TextStyle.html)

Looks up a step by name. Accepts M3's own role names lowerCamelCased (`"titleMedium"`), and the same h2g2-style aliases `conveyance-expressive`'s own `step()` accepts (`hero`/`section`/`lead`/`body`/`eyebrow`/`micro`), so a value authored against either composable-set's scale vocabulary resolves sensibly here too. Falls back to [ConveyExpressiveType.bodyMedium](-convey-expressive-type/body-medium.md) for an unrecognized name, matching every other template in this vocabulary's own fallback.