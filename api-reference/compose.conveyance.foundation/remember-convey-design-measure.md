//[convey](../../index.md)/[compose.conveyance.foundation](index.md)/[rememberConveyDesignMeasure](remember-convey-design-measure.md)

# rememberConveyDesignMeasure

[common]\

@[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)

fun [rememberConveyDesignMeasure](remember-convey-design-measure.md)(): [ConveyDesignMeasure](-convey-design-measure/index.md)

A real, [androidx.compose.ui.text.TextMeasurer](https://developer.android.com/reference/kotlin/androidx/compose/ui/text/TextMeasurer.html)-backed [ConveyDesignMeasure](-convey-design-measure/index.md): binds one [androidx.compose.ui.text.font.FontFamily](https://developer.android.com/reference/kotlin/androidx/compose/ui/text/font/FontFamily.html) instance at `wdth=100` (Azrienoch's neutral width) and varies only `fontSize`/`letterSpacing` per call -- both cheap, since neither needs the `FontFamily` rebuilt -- for the size lever's binary search, which the solve order (§11.4) tries first and is what most lines actually converge on. Condensation is applied afterward as a linear scale correction on the real-measured width rather than a second, per-candidate real measurement.

That split is a genuine, honestly scoped limitation, not an oversight: rebuilding a `FontFamily` at a different `wdth` per candidate would need [conveyTypeFontFamily](../compose.conveyance.tokens/convey-type-font-family.md)'s underlying `Font()` resolved fresh each time, which is confirmed (via bytecode inspection of the actual `org.jetbrains.compose.resources.Font(...)` signature this project's pinned Compose Multiplatform version compiles against) to take a `Composer` parameter and resolve its font bytes through an internal async cache -- it cannot run synchronously inside a solver's binary search. Size becomes genuinely real measurement; condensation stays an approximation, now a documented one layered on real data rather than synthetic from the first character.

Returns width in dp-equivalent units (`pixels / density`) to stay in the same rough scale `fullWidthSp`'s callers already pass — itself an approximation once `fontScale != 1`, since dp and sp diverge exactly there; stated here rather than silently assumed away.