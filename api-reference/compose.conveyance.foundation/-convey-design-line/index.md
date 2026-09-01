//[convey](../../../index.md)/[compose.conveyance.foundation](../index.md)/[ConveyDesignLine](index.md)

# ConveyDesignLine

[common]\
@[Immutable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Immutable.html)

data class [ConveyDesignLine](index.md)(val text: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html), val level: [ConveyDesignLevel](../-convey-design-level/index.md) = ConveyDesignLevel.Body, val alignment: [ConveyDesignAlignment](../-convey-design-alignment/index.md) = ConveyDesignAlignment.Left, val explicitColumn: [ConveyDesignColumn](../-convey-design-column/index.md)? = null, val motion: [ConveyDesignMotion](../-convey-design-motion/index.md) = ConveyDesignMotion.None, val idle: [ConveyLife](../../compose.conveyance/-convey-life/index.md) = ConveyLife.None)

## Constructors

| | |
|---|---|
| [ConveyDesignLine](-convey-design-line.md) | [common]<br>constructor(text: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html), level: [ConveyDesignLevel](../-convey-design-level/index.md) = ConveyDesignLevel.Body, alignment: [ConveyDesignAlignment](../-convey-design-alignment/index.md) = ConveyDesignAlignment.Left, explicitColumn: [ConveyDesignColumn](../-convey-design-column/index.md)? = null, motion: [ConveyDesignMotion](../-convey-design-motion/index.md) = ConveyDesignMotion.None, idle: [ConveyLife](../../compose.conveyance/-convey-life/index.md) = ConveyLife.None) |

## Properties

| Name | Summary |
|---|---|
| [alignment](alignment.md) | [common]<br>val [alignment](alignment.md): [ConveyDesignAlignment](../-convey-design-alignment/index.md) |
| [explicitColumn](explicit-column.md) | [common]<br>val [explicitColumn](explicit-column.md): [ConveyDesignColumn](../-convey-design-column/index.md)?<br>Rule 1 of the column-targeting tree (§11.5): an explicit column always wins. |
| [idle](idle.md) | [common]<br>val [idle](idle.md): [ConveyLife](../../compose.conveyance/-convey-life/index.md)<br>Idle motion [ConveyKineticText](../../compose.conveyance/-convey-kinetic-text.md) falls back to between Kinetic bursts; ignored otherwise. |
| [level](level.md) | [common]<br>val [level](level.md): [ConveyDesignLevel](../-convey-design-level/index.md) |
| [motion](motion.md) | [common]<br>val [motion](motion.md): [ConveyDesignMotion](../-convey-design-motion/index.md)<br>See [ConveyDesignMotion](../-convey-design-motion/index.md) — defaults to no motion at all. |
| [text](text.md) | [common]<br>val [text](text.md): [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html) |