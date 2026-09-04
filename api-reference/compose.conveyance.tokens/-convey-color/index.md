//[convey](../../../index.md)/[compose.conveyance.tokens](../index.md)/[ConveyColor](index.md)

# ConveyColor

[common]\
object [ConveyColor](index.md)

Semantic color system for the Conveyance design system.

The Manifesto says: &quot;Dynamic color implicitly prioritizes. Primary/secondary/tertiary contrast implicitly prioritizes actions without literal arrows.&quot;

This is the implementation. Every color has a ROLE, not a value. You do not pick colors because they are beautiful. You pick them because they communicate a position in the hierarchy.

The three-level role system:

PRIMARY — The most important interactive role on the surface. Elements in Primary demand attention. There should be few of them. The eye should immediately identify Primary elements as &quot;what to do next.&quot;

SECONDARY — Supporting interactive role. Elements in Secondary are available but not insistent. &quot;You could also do this.&quot;

TERTIARY — Accent and emphasis. Tertiary is not a third primary. It is the emotional color — used for hero moments, delight states, key achievements. It should appear rarely. When it appears, it should feel special because it has been rare.

Container colors (PrimaryContainer, etc.) are for lower-emphasis surfaces that are associated with the role — not the action itself, but its context.

This class is intentionally not a CompositionLocal default. Compose's MaterialTheme handles color theming. [ConveyColor](index.md) is a REFERENCE PALETTE — a semantic vocabulary you implement in your product's actual color scheme. Match your brand colors to these roles, not to arbitrary hex values.

The values below are the real Material Design 3 baseline dark color scheme (the published tonal palette generated from seed color `#6750A4`), not invented — this is deliberate parity with [conveyance-expressive](https://github.com/HereLiesAz/conveyance-expressive)'s own `ExpressiveRole` container colors, one of the Conveyance ecosystem's actual style systems, rather than an arbitrary from-scratch hue choice. `SurfaceContainer*` are not independently published constants; M3's own dark-theme spec derives them by overlaying [Primary](-primary.md) onto [Surface](-surface.md) at the same per-elevation opacities Material's elevation-overlay algorithm uses (1dp=5%, 2dp=8%, 3dp=11%, 4dp=12%), computed here via [lerp](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/package-summary.html) rather than guessed as literals.

## Properties

| Name | Summary |
|---|---|
| [Error](-error.md) | [common]<br>val [Error](-error.md): [Color](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Color.html) |
| [ErrorContainer](-error-container.md) | [common]<br>val [ErrorContainer](-error-container.md): [Color](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Color.html) |
| [InverseOnSurface](-inverse-on-surface.md) | [common]<br>val [InverseOnSurface](-inverse-on-surface.md): [Color](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Color.html) |
| [InversePrimary](-inverse-primary.md) | [common]<br>val [InversePrimary](-inverse-primary.md): [Color](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Color.html) |
| [InverseSurface](-inverse-surface.md) | [common]<br>val [InverseSurface](-inverse-surface.md): [Color](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Color.html) |
| [OnError](-on-error.md) | [common]<br>val [OnError](-on-error.md): [Color](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Color.html) |
| [OnErrorContainer](-on-error-container.md) | [common]<br>val [OnErrorContainer](-on-error-container.md): [Color](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Color.html) |
| [OnPrimary](-on-primary.md) | [common]<br>val [OnPrimary](-on-primary.md): [Color](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Color.html) |
| [OnPrimaryContainer](-on-primary-container.md) | [common]<br>val [OnPrimaryContainer](-on-primary-container.md): [Color](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Color.html) |
| [OnSecondary](-on-secondary.md) | [common]<br>val [OnSecondary](-on-secondary.md): [Color](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Color.html) |
| [OnSecondaryContainer](-on-secondary-container.md) | [common]<br>val [OnSecondaryContainer](-on-secondary-container.md): [Color](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Color.html) |
| [OnSuccess](-on-success.md) | [common]<br>val [OnSuccess](-on-success.md): [Color](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Color.html) |
| [OnSuccessContainer](-on-success-container.md) | [common]<br>val [OnSuccessContainer](-on-success-container.md): [Color](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Color.html) |
| [OnSurface](-on-surface.md) | [common]<br>val [OnSurface](-on-surface.md): [Color](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Color.html) |
| [OnSurfaceVariant](-on-surface-variant.md) | [common]<br>val [OnSurfaceVariant](-on-surface-variant.md): [Color](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Color.html) |
| [OnTertiary](-on-tertiary.md) | [common]<br>val [OnTertiary](-on-tertiary.md): [Color](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Color.html) |
| [OnTertiaryContainer](-on-tertiary-container.md) | [common]<br>val [OnTertiaryContainer](-on-tertiary-container.md): [Color](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Color.html) |
| [OnWarning](-on-warning.md) | [common]<br>val [OnWarning](-on-warning.md): [Color](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Color.html) |
| [OnWarningContainer](-on-warning-container.md) | [common]<br>val [OnWarningContainer](-on-warning-container.md): [Color](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Color.html) |
| [Outline](-outline.md) | [common]<br>val [Outline](-outline.md): [Color](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Color.html) |
| [OutlineVariant](-outline-variant.md) | [common]<br>val [OutlineVariant](-outline-variant.md): [Color](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Color.html) |
| [Primary](-primary.md) | [common]<br>val [Primary](-primary.md): [Color](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Color.html) |
| [PrimaryContainer](-primary-container.md) | [common]<br>val [PrimaryContainer](-primary-container.md): [Color](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Color.html) |
| [PrimaryFixed](-primary-fixed.md) | [common]<br>val [PrimaryFixed](-primary-fixed.md): [Color](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Color.html) |
| [PrimaryFixedDim](-primary-fixed-dim.md) | [common]<br>val [PrimaryFixedDim](-primary-fixed-dim.md): [Color](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Color.html) |
| [Scrim](-scrim.md) | [common]<br>val [Scrim](-scrim.md): [Color](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Color.html) |
| [Secondary](-secondary.md) | [common]<br>val [Secondary](-secondary.md): [Color](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Color.html) |
| [SecondaryContainer](-secondary-container.md) | [common]<br>val [SecondaryContainer](-secondary-container.md): [Color](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Color.html) |
| [Shadow](-shadow.md) | [common]<br>val [Shadow](-shadow.md): [Color](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Color.html) |
| [Success](-success.md) | [common]<br>val [Success](-success.md): [Color](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Color.html) |
| [SuccessContainer](-success-container.md) | [common]<br>val [SuccessContainer](-success-container.md): [Color](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Color.html) |
| [Surface](-surface.md) | [common]<br>val [Surface](-surface.md): [Color](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Color.html) |
| [SurfaceContainer](-surface-container.md) | [common]<br>val [SurfaceContainer](-surface-container.md): [Color](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Color.html) |
| [SurfaceContainerHigh](-surface-container-high.md) | [common]<br>val [SurfaceContainerHigh](-surface-container-high.md): [Color](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Color.html) |
| [SurfaceContainerHighest](-surface-container-highest.md) | [common]<br>val [SurfaceContainerHighest](-surface-container-highest.md): [Color](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Color.html) |
| [SurfaceContainerLow](-surface-container-low.md) | [common]<br>val [SurfaceContainerLow](-surface-container-low.md): [Color](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Color.html) |
| [SurfaceVariant](-surface-variant.md) | [common]<br>val [SurfaceVariant](-surface-variant.md): [Color](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Color.html) |
| [Tertiary](-tertiary.md) | [common]<br>val [Tertiary](-tertiary.md): [Color](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Color.html) |
| [TertiaryContainer](-tertiary-container.md) | [common]<br>val [TertiaryContainer](-tertiary-container.md): [Color](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Color.html) |
| [Warning](-warning.md) | [common]<br>val [Warning](-warning.md): [Color](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Color.html) |
| [WarningContainer](-warning-container.md) | [common]<br>val [WarningContainer](-warning-container.md): [Color](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Color.html) |

## Functions

| Name | Summary |
|---|---|
| [containerFor](container-for.md) | [common]<br>fun [containerFor](container-for.md)(weight: [ConveyWeight](../../compose.conveyance/-convey-weight/index.md)): [Color](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Color.html)<br>The container color appropriate for an element of the given ConveyWeight. |
| [contentFor](content-for.md) | [common]<br>fun [contentFor](content-for.md)(weight: [ConveyWeight](../../compose.conveyance/-convey-weight/index.md)): [Color](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Color.html) |