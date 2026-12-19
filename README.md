# WALWANTE Font Project

**Direction:** Futuristic Tech / geometric display sans

**Project status:** Prototype 0.1 — initial seven-weight family generated.

## Included
- `fonts/`: installable TrueType prototype files (Light, Regular, Medium, SemiBold, Bold, ExtraBold, Italic)
- `source/build_walwante.py`: editable Python source used to construct the glyph outlines
- `specimen/`: visual specimen and QA output

## Important prototype limitations
This is an early geometric display-font prototype, not a production-ready release. Glyph construction is intentionally angular and monoline-inspired. Before public/commercial distribution, the family needs professional type design review, full glyph coverage, spacing and kerning, punctuation and symbol review, language coverage, hinting/rendering QA, metadata/legal review, and a tested license/EULA. The current build has basic Latin letters, digits, and a limited punctuation set; it is not yet a complete Unicode font.

## Licensing plan
The intended business model is a free personal-use license plus paid commercial licensing. Do not distribute these prototype files under that policy until a written license/EULA is finalized and the font's originality and rights have been reviewed. The project source is included for further development.

## Build
Requires Python 3 and `fontTools`:

```bash
python source/build_walwante.py
```
