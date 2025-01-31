## Glyph Combos
The best way to combine glyphs in nasin nanpa is to put the `ZERO WIDTH JOINER` character (also `&` if ligatures are enabled) between them. If the first glyph has enough whitespace to contain another glyph, the scaling combination will be used. Otherwise, the stacking combination will be used.

Alternatively, one can use `STACKING JOINER` or `SCALING JOINER` (`-` and `+` respectively) to force a specific combination style.

Glyph combos can also be used inside cartouches and long glyphs.