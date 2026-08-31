//[convey](../../../index.md)/[compose.conveyance.tokens](../index.md)/[ConveyShape](index.md)

# ConveyShape

[common]\
object [ConveyShape](index.md)

Shape vocabulary for the Conveyance system.

Shape is not decoration. Shape is a signal.

The Manifesto says: &quot;Use varied corner radii and forms to direct focus without literal arrows.&quot; This is the implementation of that principle as tokens.

Hierarchy of shape signals (most to least interactive-seeming): Circle (50%) > Squircle (35%) > ExtraLarge (28dp) > Large (16dp) > Medium (12dp)

Small (8dp) > None (0dp) > Cut (mechanical)

A circle invites touch more than a rounded rectangle. A rounded rectangle invites touch more than a sharp rectangle. A cut corner signals precision and structure over warmth.

Use these as semantic tokens, not as numeric radius preferences. &quot;I want 14dp radius&quot; is not a design decision. &quot;This element should feel approachable but not primary&quot; — that's a design decision. The answer might be Medium.

Every token carries a rationale. Know the rationale before choosing the token.

## Properties

| Name | Summary |
|---|---|
| [BottomLarge](-bottom-large.md) | [common]<br>val [BottomLarge](-bottom-large.md): [Shape](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Shape.html)<br>Bottom-rounded only. For elements attached to a top edge. |
| [Circle](-circle.md) | [common]<br>val [Circle](-circle.md): [Shape](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Shape.html)<br>50% radius. Maximum interactivity signal. &quot;Touch me.&quot; Use for: FABs, icon buttons, avatar indicators, the single most touchable element. Do not use for anything that is not strongly interactive. |
| [Cut](-cut.md) | [common]<br>val [Cut](-cut.md): [Shape](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Shape.html)<br>Cut corners (45° chamfer). Mechanical, precise, systematic. Not warm. Use for: settings panels, developer tools, system UI, anything that signals &quot;this is infrastructure, not content.&quot; If your product is warm and human, you probably do not need this. |
| [CutSmall](-cut-small.md) | [common]<br>val [CutSmall](-cut-small.md): [Shape](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Shape.html)<br>Cut corners, small chamfer. Subtle mechanical signal. |
| [ExtraLarge](-extra-large.md) | [common]<br>val [ExtraLarge](-extra-large.md): [Shape](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Shape.html)<br>28dp radius. Prominent cards and large interactive surfaces. Use for: bottom sheets, dialogs, hero cards, feature tiles. |
| [Large](-large.md) | [common]<br>val [Large](-large.md): [Shape](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Shape.html)<br>16dp radius. Standard cards and most containers. Use for: list cards, input containers, navigation items. |
| [Medium](-medium.md) | [common]<br>val [Medium](-medium.md): [Shape](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Shape.html)<br>12dp radius. Medium interactive elements. Use for: chips, filters, segmented buttons, small cards. |
| [None](-none.md) | [common]<br>val [None](-none.md): [Shape](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Shape.html)<br>0dp radius. Full-bleed and structural. Use for: edge-to-edge surfaces, structural dividers, backgrounds. Not for interactive elements — sharp corners signal &quot;this is not for touching.&quot; |
| [scale](scale.md) | [common]<br>val [scale](scale.md): [List](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.collections/-list/index.html)&lt;[Shape](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Shape.html)&gt;<br>All shapes in ascending radius order. Use for interpolating between shape tokens programmatically. |
| [Small](-small.md) | [common]<br>val [Small](-small.md): [Shape](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Shape.html)<br>8dp radius. Small elements and compact surfaces. Use for: badges, small chips, snackbars. |
| [Squircle](-squircle.md) | [common]<br>val [Squircle](-squircle.md): [Shape](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Shape.html)<br>~35% radius. Superellipse approximation. Friendly and approachable without commanding primary attention. Use for: chips, tags, status badges, pill-shaped secondary actions. |
| [TopExtraLarge](-top-extra-large.md) | [common]<br>val [TopExtraLarge](-top-extra-large.md): [Shape](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Shape.html) |
| [TopLarge](-top-large.md) | [common]<br>val [TopLarge](-top-large.md): [Shape](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Shape.html)<br>Top-rounded only. For elements attached to a bottom edge. Use for: bottom sheets before they fully expand, sticky bottom panels. |
| [XSmall](-x-small.md) | [common]<br>val [XSmall](-x-small.md): [Shape](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Shape.html)<br>4dp radius. Near-sharp elements that still feel slightly finished. Use for: dense data tables, compact list items, code blocks. |

## Functions

| Name | Summary |
|---|---|
| [deescalate](deescalate.md) | [common]<br>fun [deescalate](deescalate.md)(shape: [Shape](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Shape.html)): [Shape](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Shape.html) |
| [escalate](escalate.md) | [common]<br>fun [escalate](escalate.md)(shape: [Shape](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Shape.html)): [Shape](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Shape.html)<br>The shape that sits one level above [shape](escalate.md) in the hierarchy. Returns [Circle](-circle.md) if [shape](escalate.md) is already [Circle](-circle.md) or not in the scale. Used for expanding elements — a card expanding to full-screen should progress from Large toward ExtraLarge, not toward Circle. |