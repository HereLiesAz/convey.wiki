//[convey](../../../index.md)/[compose.conveyance.tokens](../index.md)/[ConveyType](index.md)

# ConveyType

[common]\
object [ConveyType](index.md)

Azrienoch — this library's official typeface: a multiplex variable font (SIL OFL 1.1, https://github.com/HereLiesAz/Azrienoch). One family, four live axes (`wght`/`wdth`/`SERF`/ `GRAD`) instead of a family per weight or style. See `docs/THIRD_PARTY_NOTICES.md` for the font's license, which travels with it as `docs/Azrienoch-OFL.txt`.

**Compose's** `TextStyle` **has no live** `fontVariationSettings` **field** (confirmed against the actual `androidx.compose.ui.text.TextStyle` class this project's pinned Compose Multiplatform version compiles against — no such constructor parameter exists) — variable-axis control in Compose works by baking each desired axis point into its own org.jetbrains.compose.resources.Font instance and picking a [FontFamily](https://developer.android.com/reference/kotlin/androidx/compose/ui/text/font/FontFamily.html) built from that instance, not by varying one style continuously the way this library's web port's CSS `font-variation-settings` can. [conveyTypeFontFamily](../convey-type-font-family.md) is that: call it with a [ConveyTypeVariation](../-convey-type-variation/index.md) (a fixed point in the axis space, e.g. one of [ConveyTypePreset](../-convey-type-preset/index.md)'s named ones), get back a [FontFamily](https://developer.android.com/reference/kotlin/androidx/compose/ui/text/font/FontFamily.html) baked to exactly that point, and set it as `TextStyle`'s `fontFamily`. A UI that wants a live slider (see `dev-app`'s gallery) just calls this composable again on every recomposition with the slider's current value — cheap, since org.jetbrains.compose.resources.Font and this function both cache on their own inputs via `remember`.

**Platform note, honestly stated rather than assumed:** custom (non-registered) variable font axes — [ConveyTypeAxis.Serif](../-convey-type-axis/-companion/-serif.md) (`SERF`) and [ConveyTypeAxis.Grade](../-convey-type-axis/-companion/-grade.md) (`GRAD`) here — were gated behind a real Compose Multiplatform limitation (JetBrains/compose-multiplatform#3127: `FontVariation` arguments worked on Android but were silently dropped on iOS/Desktop) until that issue was fixed upstream. `wght`/`wdth` (registered axes, exposed via [FontVariation.weight](https://developer.android.com/reference/kotlin/androidx/compose/ui/text/font/FontVariation.html#weight)/[FontVariation.width](https://developer.android.com/reference/kotlin/androidx/compose/ui/text/font/FontVariation.html#width)) have always worked everywhere Compose renders text. This module compiles clean against this project's pinned Compose Multiplatform version on `androidTarget`, `desktop`, and `wasmJs` (checked in this environment); `iosArm64`/ `iosSimulatorArm64` compile too (no macOS host here to run them), but **no target's actual rendered output has been visually verified** — treat `wght`/`wdth` as safe everywhere regardless, and `SERF`/`GRAD` as unverified beyond &quot;it compiles&quot; until checked against a real render.

## Properties

| Name | Summary |
|---|---|
| [FontFamilyName](-font-family-name.md) | [common]<br>const val [FontFamilyName](-font-family-name.md): [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html)<br>The font's registered name, for anywhere a bare family-name string is needed. |
| [License](-license.md) | [common]<br>const val [License](-license.md): [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html) |
| [Source](-source.md) | [common]<br>const val [Source](-source.md): [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html) |