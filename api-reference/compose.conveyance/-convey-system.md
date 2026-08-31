//[convey](../../index.md)/[compose.conveyance](index.md)/[ConveySystem](-convey-system.md)

# ConveySystem

[common]\

@[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)

fun [ConveySystem](-convey-system.md)(grammar: [ConveyGrammar](-convey-grammar/index.md) = ConveyGrammar.Default, maxPrimaryWeight: [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html) = 3, enforceHierarchy: [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html) = true, onViolation: ([String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html)) -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html)? = null, content: @[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)() -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html))

The root of a Conveyance surface.

[ConveySystem](-convey-system.md) is not a theme wrapper. It is a contract. By placing it at the root of a composable tree, you are stating: every element inside this boundary will earn its presence, carry a declared motion meaning, and respect visual hierarchy.

Without [ConveySystem](-convey-system.md), Convey composables still render — they use [ConveyGrammar.Default](-convey-grammar/-companion/-default.md) and skip enforcement. With [ConveySystem](-convey-system.md), the contract is active. Violations surface as errors in debug builds and as logged warnings in release builds.

The system intentionally does not provide colors or typography. Those belong to your product's design system. [ConveySystem](-convey-system.md) provides the behavioral contract, not the skin.

```kotlin
ConveySystem(
    grammar = rememberConveyGrammar {
        meaning("navigate") { spring(stiffness = 400f, dampingRatio = 0.82f) }
        meaning("confirm")  { spring(stiffness = 700f, dampingRatio = 0.68f) }
        meaning("dismiss")  { tween(200, easing = FastOutLinearInEasing) }
        meaning("morph")    { spring(stiffness = 300f, dampingRatio = 0.76f) }
    },
    maxPrimaryWeight = 2,
) {
    // Your entire UI
}
```

#### Parameters

common

| | |
|---|---|
| grammar | The motion vocabulary for this surface. Every animation inside must use a declared meaning. Undeclared meanings throw in debug builds. |
| maxPrimaryWeight | The maximum number of [ConveyWeight.Primary](-convey-weight/-primary/index.md) elements allowed on screen simultaneously. Defaults to 3. Raise only with good reason. |
| enforceHierarchy | Whether to actively enforce [ConveyWeight](-convey-weight/index.md) rules. Disable only during migration. Do not disable permanently. |
| onViolation | Called when a hierarchy or grammar violation is detected. Defaults to throwing in debug, logging in release. |