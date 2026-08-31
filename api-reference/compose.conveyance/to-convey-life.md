//[convey](../../index.md)/[compose.conveyance](index.md)/[toConveyLife](to-convey-life.md)

# toConveyLife

[common]\
fun [ConveyVerbClass](-convey-verb-class/index.md).[toConveyLife](to-convey-life.md)(): [ConveyLife](-convey-life/index.md)

Maps a resolved [ConveyVerbClass](-convey-verb-class/index.md) to a concrete [ConveyLife](-convey-life/index.md) profile.

[ConveyLife](-convey-life/index.md) only speaks in scale, opacity, and skew — it has no font-weight/color axis and no notion of spatial path translation (PurePath/Scalar describe *global* kineticism, which belongs to ConveyTransform/[ConveyMorph](-convey-morph.md), not per-glyph idle motion; Contact/ Punctual are one-shot events, which belong on Modifier.conveyLifeBurst, not continuous idle motion). Where a class has no idle-motion equivalent, the mapping is [ConveyLife.None](-convey-life/-none/index.md) deliberately — stillness, not a fabricated match.