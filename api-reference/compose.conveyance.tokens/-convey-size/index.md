//[convey](../../../index.md)/[compose.conveyance.tokens](../index.md)/[ConveySize](index.md)

# ConveySize

[common]\
object [ConveySize](index.md)

Proportional spacing and sizing scale.

This is a geometric progression, not an arbitrary list. Each step is perceptibly different from its neighbors. Values that are &quot;almost the same&quot; are not different enough to mean anything. Values that are &quot;very different&quot; communicate different structural levels.

Use these tokens to answer: &quot;How far apart should these things be?&quot; The answer is not a pixel value. The answer is a relationship: &quot;These are in the same group&quot; (Small) or &quot;These are in different groups&quot; (Large).

## Types

| Name | Summary |
|---|---|
| [Component](-component/index.md) | [common]<br>object [Component](-component/index.md) |
| [Elevation](-elevation/index.md) | [common]<br>object [Elevation](-elevation/index.md) |
| [Stroke](-stroke/index.md) | [common]<br>object [Stroke](-stroke/index.md) |

## Properties

| Name | Summary |
|---|---|
| [Hairline](-hairline.md) | [common]<br>val [Hairline](-hairline.md): [Dp](https://developer.android.com/reference/kotlin/androidx/compose/ui/unit/Dp.html)<br>Hairline gap. Same visual group. |
| [Hero](-hero.md) | [common]<br>val [Hero](-hero.md): [Dp](https://developer.android.com/reference/kotlin/androidx/compose/ui/unit/Dp.html)<br>Maximum. For hero sections and major visual breaks. |
| [Huge](-huge.md) | [common]<br>val [Huge](-huge.md): [Dp](https://developer.android.com/reference/kotlin/androidx/compose/ui/unit/Dp.html)<br>Expansive. Between structural page sections. |
| [Large](-large.md) | [common]<br>val [Large](-large.md): [Dp](https://developer.android.com/reference/kotlin/androidx/compose/ui/unit/Dp.html)<br>Comfortable. Related sections. |
| [Medium](-medium.md) | [common]<br>val [Medium](-medium.md): [Dp](https://developer.android.com/reference/kotlin/androidx/compose/ui/unit/Dp.html)<br>Standard internal padding. Most content within cards. |
| [None](-none.md) | [common]<br>val [None](-none.md): [Dp](https://developer.android.com/reference/kotlin/androidx/compose/ui/unit/Dp.html) |
| [Small](-small.md) | [common]<br>val [Small](-small.md): [Dp](https://developer.android.com/reference/kotlin/androidx/compose/ui/unit/Dp.html)<br>Close. Related elements. |
| [XLarge](-x-large.md) | [common]<br>val [XLarge](-x-large.md): [Dp](https://developer.android.com/reference/kotlin/androidx/compose/ui/unit/Dp.html)<br>Generous. Different but adjacent sections. |
| [XSmall](-x-small.md) | [common]<br>val [XSmall](-x-small.md): [Dp](https://developer.android.com/reference/kotlin/androidx/compose/ui/unit/Dp.html)<br>Tight. Elements that belong together. |
| [XXLarge](-x-x-large.md) | [common]<br>val [XXLarge](-x-x-large.md): [Dp](https://developer.android.com/reference/kotlin/androidx/compose/ui/unit/Dp.html)<br>Spacious. Major divisions within a screen. |