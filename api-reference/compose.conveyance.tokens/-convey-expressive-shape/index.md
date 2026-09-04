//[convey](../../../index.md)/[compose.conveyance.tokens](../index.md)/[ConveyExpressiveShape](index.md)

# ConveyExpressiveShape

[expressiveShape]\
object [ConveyExpressiveShape](index.md)

The real Material 3 Expressive 35-polygon [MaterialShapes](https://developer.android.com/reference/kotlin/androidx/compose/material3/MaterialShapes) vocabulary, ported directly from Google's own AOSP source ([`MaterialShapes.kt`](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:compose/material3/material3/src/commonMain/kotlin/androidx/compose/material3/MaterialShapes.kt), Apache 2.0 -- see `docs/THIRD_PARTY_NOTICES.md`) rather than depended on through the `androidx.compose.material3` artifact directly: that artifact is pinned far ahead of this project's own Compose/Kotlin versions (it ships M3 Expressive as an alpha feature current only on a much newer toolchain than convey's proven pin), and pulling in a second, differently -versioned material3 alongside the JetBrains Compose Multiplatform `compose.material3` this module already depends on risks real classpath conflicts. This file depends only on `androidx.graphics:graphics-shapes` (the lower-level, genuinely Kotlin-Multiplatform geometry library `MaterialShapes` itself is built on -- verified to publish real `androidJvm`/`jvm`/ `wasmJs`/`iosArm64`/`iosSimulatorArm64`/`iosX64` variants at 1.1.0+, and to actually compile against `:convey:compileKotlinDesktop`/`compileDebugKotlinAndroid`/`compileKotlinWasmJs` in this repo), so every one of convey's targets gets the real shapes with no version bump.

These are deliberate parity with [conveyance-expressive](https://github.com/HereLiesAz/conveyance-expressive)'s own `ExpressiveSurface` (which *can* depend on the real `androidx.compose.material3` artifact directly, since it only targets android+desktop on a newer, already-bumped toolchain) -- same shape vocabulary, same exact geometry, reached by a different, more conservative dependency path so it works on every platform this project actually ships.

Every RoundedPolygon here is `.normalized()`, matching `MaterialShapes`'s own contract. Use [ConveyExpressiveShape.shapeOf](shape-of.md) to get a static (non-morphing) Compose Shape for direct use as a `Modifier.clip`/background shape; a real morph between two of these needs `androidx.graphics.shapes.Morph` directly (not wrapped here -- this file provides the named shape vocabulary, not the morphing engine, matching `ConveyMorph`'s own existing scope).

## Properties

| Name | Summary |
|---|---|
| [arch](arch.md) | [expressiveShape]<br>val [arch](arch.md): ERROR CLASS: Symbol not found for RoundedPolygon |
| [arrow](arrow.md) | [expressiveShape]<br>val [arrow](arrow.md): ERROR CLASS: Symbol not found for RoundedPolygon |
| [badge](badge.md) | [expressiveShape]<br>val [badge](badge.md): ERROR CLASS: Symbol not found for RoundedPolygon<br>Kept as friendlier aliases, matching `conveyance-expressive`'s own `ExpressiveSurface`. |
| [bloom](bloom.md) | [expressiveShape]<br>val [bloom](bloom.md): ERROR CLASS: Symbol not found for RoundedPolygon |
| [boom](boom.md) | [expressiveShape]<br>val [boom](boom.md): ERROR CLASS: Symbol not found for RoundedPolygon |
| [bun](bun.md) | [expressiveShape]<br>val [bun](bun.md): ERROR CLASS: Symbol not found for RoundedPolygon |
| [burst](burst.md) | [expressiveShape]<br>val [burst](burst.md): ERROR CLASS: Symbol not found for RoundedPolygon |
| [circle](circle.md) | [expressiveShape]<br>val [circle](circle.md): ERROR CLASS: Symbol not found for RoundedPolygon |
| [clamShell](clam-shell.md) | [expressiveShape]<br>val [clamShell](clam-shell.md): ERROR CLASS: Symbol not found for RoundedPolygon |
| [clover4Leaf](clover4-leaf.md) | [expressiveShape]<br>val [clover4Leaf](clover4-leaf.md): ERROR CLASS: Symbol not found for RoundedPolygon |
| [clover8Leaf](clover8-leaf.md) | [expressiveShape]<br>val [clover8Leaf](clover8-leaf.md): ERROR CLASS: Symbol not found for RoundedPolygon |
| [cookie](cookie.md) | [expressiveShape]<br>val [cookie](cookie.md): ERROR CLASS: Symbol not found for RoundedPolygon |
| [cookie12Sided](cookie12-sided.md) | [expressiveShape]<br>val [cookie12Sided](cookie12-sided.md): ERROR CLASS: Symbol not found for RoundedPolygon |
| [cookie4Sided](cookie4-sided.md) | [expressiveShape]<br>val [cookie4Sided](cookie4-sided.md): ERROR CLASS: Symbol not found for RoundedPolygon |
| [cookie6Sided](cookie6-sided.md) | [expressiveShape]<br>val [cookie6Sided](cookie6-sided.md): ERROR CLASS: Symbol not found for RoundedPolygon |
| [cookie7Sided](cookie7-sided.md) | [expressiveShape]<br>val [cookie7Sided](cookie7-sided.md): ERROR CLASS: Symbol not found for RoundedPolygon |
| [cookie9Sided](cookie9-sided.md) | [expressiveShape]<br>val [cookie9Sided](cookie9-sided.md): ERROR CLASS: Symbol not found for RoundedPolygon |
| [diamond](diamond.md) | [expressiveShape]<br>val [diamond](diamond.md): ERROR CLASS: Symbol not found for RoundedPolygon |
| [fan](fan.md) | [expressiveShape]<br>val [fan](fan.md): ERROR CLASS: Symbol not found for RoundedPolygon |
| [flower](flower.md) | [expressiveShape]<br>val [flower](flower.md): ERROR CLASS: Symbol not found for RoundedPolygon |
| [gem](gem.md) | [expressiveShape]<br>val [gem](gem.md): ERROR CLASS: Symbol not found for RoundedPolygon |
| [ghostish](ghostish.md) | [expressiveShape]<br>val [ghostish](ghostish.md): ERROR CLASS: Symbol not found for RoundedPolygon |
| [heart](heart.md) | [expressiveShape]<br>val [heart](heart.md): ERROR CLASS: Symbol not found for RoundedPolygon |
| [oval](oval.md) | [expressiveShape]<br>val [oval](oval.md): ERROR CLASS: Symbol not found for RoundedPolygon |
| [pentagon](pentagon.md) | [expressiveShape]<br>val [pentagon](pentagon.md): ERROR CLASS: Symbol not found for RoundedPolygon |
| [pill](pill.md) | [expressiveShape]<br>val [pill](pill.md): ERROR CLASS: Symbol not found for RoundedPolygon |
| [pixelCircle](pixel-circle.md) | [expressiveShape]<br>val [pixelCircle](pixel-circle.md): ERROR CLASS: Symbol not found for RoundedPolygon |
| [pixelTriangle](pixel-triangle.md) | [expressiveShape]<br>val [pixelTriangle](pixel-triangle.md): ERROR CLASS: Symbol not found for RoundedPolygon |
| [puffy](puffy.md) | [expressiveShape]<br>val [puffy](puffy.md): ERROR CLASS: Symbol not found for RoundedPolygon |
| [puffyDiamond](puffy-diamond.md) | [expressiveShape]<br>val [puffyDiamond](puffy-diamond.md): ERROR CLASS: Symbol not found for RoundedPolygon |
| [semiCircle](semi-circle.md) | [expressiveShape]<br>val [semiCircle](semi-circle.md): ERROR CLASS: Symbol not found for RoundedPolygon |
| [slanted](slanted.md) | [expressiveShape]<br>val [slanted](slanted.md): ERROR CLASS: Symbol not found for RoundedPolygon |
| [softBoom](soft-boom.md) | [expressiveShape]<br>val [softBoom](soft-boom.md): ERROR CLASS: Symbol not found for RoundedPolygon |
| [softBurst](soft-burst.md) | [expressiveShape]<br>val [softBurst](soft-burst.md): ERROR CLASS: Symbol not found for RoundedPolygon |
| [spark](spark.md) | [expressiveShape]<br>val [spark](spark.md): ERROR CLASS: Symbol not found for RoundedPolygon |
| [square](square.md) | [expressiveShape]<br>val [square](square.md): ERROR CLASS: Symbol not found for RoundedPolygon |
| [sunny](sunny.md) | [expressiveShape]<br>val [sunny](sunny.md): ERROR CLASS: Symbol not found for RoundedPolygon |
| [triangle](triangle.md) | [expressiveShape]<br>val [triangle](triangle.md): ERROR CLASS: Symbol not found for RoundedPolygon |
| [verySunny](very-sunny.md) | [expressiveShape]<br>val [verySunny](very-sunny.md): ERROR CLASS: Symbol not found for RoundedPolygon |

## Functions

| Name | Summary |
|---|---|
| [byName](by-name.md) | [expressiveShape]<br>fun [byName](by-name.md)(name: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html)): ERROR CLASS: Symbol not found for RoundedPolygon<br>Looks up a polygon by name (matching M3's own constant names, lowercased-first-letter). |
| [shapeOf](shape-of.md) | [expressiveShape]<br>fun [shapeOf](shape-of.md)(name: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html)): ERROR CLASS: Symbol not found for Shape<br>[byName](by-name.md) converted to a static Compose Shape, for a non-morphing element. |