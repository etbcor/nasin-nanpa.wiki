## Ligatures
Ligatures are a font feature that allow nasin nanpa (and many other sitelen pona fonts) to display strings of existing Unicode characters as sitelen pona glyphs. However, not every text rendering context (web browser, text editing program, etc.) supports this font feature by default, and some may not at all (so see the **AHK Script Guide Section** at the end of this README)!

This table describes both the ligatures in nasin nanpa and the AutoHotKey scripts:
| Codepoint | Latin Character(s) | Resulting Codepoint / Glyph |
| --------- | ------------------ | --------------------------- |
| **U+F1900** -<br>**U+F1988** | `a`, `akesi` ... `wile`, `namako` ... `ku` | _A_, `AKESI` ... `WILE`, `NAMAKO` ... `KU` |
| **U+3000** | `  ` / `zz`| `IDEOGRAPHIC SPACE` |
| **U+F1990** | `[` | `START OF CARTOUCHE` |
| **U+F1991** | `]` | `END OF CARTOUCHE` |
| **U+F1992** | `=` | `COMBINING CARTOUCHE EXTENSION` |
| **U+F1993** | (none) | `START OF LONG PI` |
| **U+F1994** | (none) | `COMBINING LONG PI EXTENSION` |
| **U+F1995** | `-` | `STACKING JOINER` |
| **U+F1996** | `+` | `SCALING JOINER` |
| **U+F1997** | `(` | `START OF LONG GLYPH` |
| **U+F1998** | `)` | `END OF LONG GLYPH` |
| **U+F1999** | `_` | `COMBINING LONG GLYPH EXTENSION` |
| **U+F199A** | `{` | `START OF REVERSE LONG GLYPH` |
| **U+F199B** | `}` | `END OF REVERSE LONG GLYPH` |
| **U+F199C** | `.` | `MIDDLE DOT` |
| **U+F199D** | `:` | `COLON` |
| **U+FE00** -<br>**U+FE07** | `1` - `8` | `VARIATION SELECTOR 1` (`VAR01`) - `VARIATION SELECTOR 8` (`VAR08`) |
| **U+200C** | `\|` | `ZERO WIDTH NON JOINER` (`ZWNJ`) |
| **U+200D** | `&` | `ZERO WIDTH JOINER` (`ZWJ`) |
| (none) | `itan` | jan Itan's personal glyph |
| (none) | `lepeka` | jan Lepeka's personal glyph |
| (none) | `lipamanka` | lipamanka's personal glyph |
| (none) | `Linku` | the Linku name glyph |