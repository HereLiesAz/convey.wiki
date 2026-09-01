//[convey](../../../index.md)/[compose.conveyance.foundation](../index.md)/[ConveyDesignMeasure](index.md)

# ConveyDesignMeasure

[common]\
typealias [ConveyDesignMeasure](index.md) = (text: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html), fontSizeSp: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html), condensation: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html), trackingSp: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html)) -&gt; [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html)

A pluggable width measurement for §11.4's column-fill solve. Defaults everywhere to [ConveyDesignSolver.naturalWidth](../-convey-design-solver/natural-width.md) (the fixed per-character advance-width approximation) — see [rememberConveyDesignMeasure](../remember-convey-design-measure.md) for a real, `TextMeasurer`-based one.