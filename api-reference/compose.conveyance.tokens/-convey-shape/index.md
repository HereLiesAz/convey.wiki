//[convey](../../../index.md)/[compose.conveyance.tokens](../index.md)/[ConveyShape](index.md)

# ConveyShape

[common]\
object [ConveyShape](index.md)

Shape vocabulary for the Conveyance system: named tokens for a fixed set of corner treatments, so a product's own shape choices are expressed as tokens rather than restated numeric radii at every call site.

The prescription for which shape fits which kind of element lives in the `convey` composable library itself, in each concrete component's own default -- not as free-floating documentation here, disconnected from what actually ships. [compose.conveyance.foundation.ConveyFab](../../compose.conveyance.foundation/-convey-fab.md) defaults its collapsed/expanded shapes to [Circle](-circle.md)/[ExtraLarge](-extra-large.md); [compose.conveyance.foundation.ConveyCard](../../compose.conveyance.foundation/-convey-card.md) defaults to [Medium](-medium.md); [compose.conveyance.foundation.ConveyChip](../../compose.conveyance.foundation/-convey-chip.md), [compose.conveyance.foundation.ConveyAvatar](../../compose.conveyance.foundation/-convey-avatar.md), [compose.conveyance.foundation.ConveyBadge](../../compose.conveyance.foundation/-convey-badge.md), [compose.conveyance.foundation.ConveySegmentedControl](../../compose.conveyance.foundation/-convey-segmented-control.md), [compose.conveyance.foundation.ConveyNavigationBar](../../compose.conveyance.foundation/-convey-navigation-bar.md) and [compose.conveyance.foundation.ConveySwitch](../../compose.conveyance.foundation/-convey-switch.md) all clip their own circular affordances (a chip's remove target, an avatar, a status dot, a switch thumb, ...) to [Circle](-circle.md) directly in their own implementation. Use those composables, not a hand-picked token off this object, for anything they already cover -- this vocabulary exists for the composables to draw from, and for the cases they don't cover yet.

## Properties

| Name | Summary |
|---|---|
| [BottomLarge](-bottom-large.md) | [common]<br>val [BottomLarge](-bottom-large.md): [Shape](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Shape.html)<br>Rounded on the bottom two corners only, 16dp. |
| [Circle](-circle.md) | [common]<br>val [Circle](-circle.md): [Shape](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Shape.html)<br>50% radius -- a full circle/pill on a square bounding box. [compose.conveyance.foundation.ConveyFab](../../compose.conveyance.foundation/-convey-fab.md)'s collapsed shape and every circular affordance in `convey`'s own composables default to this. |
| [Cut](-cut.md) | [common]<br>val [Cut](-cut.md): [Shape](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Shape.html)<br>Cut corners, 45-degree chamfer, 12dp. |
| [CutSmall](-cut-small.md) | [common]<br>val [CutSmall](-cut-small.md): [Shape](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Shape.html)<br>Cut corners, 45-degree chamfer, 6dp -- a smaller chamfer than [Cut](-cut.md). |
| [ExtraLarge](-extra-large.md) | [common]<br>val [ExtraLarge](-extra-large.md): [Shape](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Shape.html)<br>28dp radius. [compose.conveyance.foundation.ConveyFab](../../compose.conveyance.foundation/-convey-fab.md)'s expanded shape. |
| [Large](-large.md) | [common]<br>val [Large](-large.md): [Shape](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Shape.html)<br>16dp radius. |
| [Medium](-medium.md) | [common]<br>val [Medium](-medium.md): [Shape](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Shape.html)<br>12dp radius. [compose.conveyance.foundation.ConveyCard](../../compose.conveyance.foundation/-convey-card.md)'s default shape. |
| [None](-none.md) | [common]<br>val [None](-none.md): [Shape](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Shape.html)<br>0dp radius -- a plain rectangle. |
| [scale](scale.md) | [common]<br>val [scale](scale.md): [List](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.collections/-list/index.html)&lt;[Shape](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Shape.html)&gt;<br>[None](-none.md) through [Circle](-circle.md), in ascending radius order -- for interpolating between shape tokens programmatically. |
| [Small](-small.md) | [common]<br>val [Small](-small.md): [Shape](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Shape.html)<br>8dp radius. |
| [Squircle](-squircle.md) | [common]<br>val [Squircle](-squircle.md): [Shape](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Shape.html)<br>~35% radius -- a superellipse approximation. |
| [TopExtraLarge](-top-extra-large.md) | [common]<br>val [TopExtraLarge](-top-extra-large.md): [Shape](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Shape.html)<br>Rounded on the top two corners only, 28dp. |
| [TopLarge](-top-large.md) | [common]<br>val [TopLarge](-top-large.md): [Shape](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Shape.html)<br>Rounded on the top two corners only, 16dp. |
| [XSmall](-x-small.md) | [common]<br>val [XSmall](-x-small.md): [Shape](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Shape.html)<br>4dp radius. |

## Functions

| Name | Summary |
|---|---|
| [deescalate](deescalate.md) | [common]<br>fun [deescalate](deescalate.md)(shape: [Shape](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Shape.html)): [Shape](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Shape.html)<br>The next shape down from [shape](deescalate.md) in [scale](scale.md). Returns [None](-none.md) if [shape](deescalate.md) is already [None](-none.md) or isn't in [scale](scale.md). |
| [escalate](escalate.md) | [common]<br>fun [escalate](escalate.md)(shape: [Shape](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Shape.html)): [Shape](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Shape.html)<br>The next shape up from [shape](escalate.md) in [scale](scale.md). Returns [Circle](-circle.md) if [shape](escalate.md) is already [Circle](-circle.md) or isn't in [scale](scale.md). |