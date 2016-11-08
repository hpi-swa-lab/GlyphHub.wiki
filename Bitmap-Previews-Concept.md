### Process

To provide early feedback to the font designer, we assume that they first sit down to make a number of rough sketches. This may take as little as 5 minutes to provide a small set of glpyhs used to form basic sentences.

* The software then automatically detects pixel areas belonging to individual glyphs.
* The designer then aligns the sketches according to a baseline, x-height and cap-height using scaling, rotating and translating operations.
* The transformations and sketches are saved in a subclass of KRNGlyph such that they may be used interchangeably with finished bezier curve glyphs.

### Rationale

This provides early feedback on the big picture of the font, even in early design stages where not a single glyph has been formed with curves yet.

### Tests

A test with a scan in 300dpi resulted in mediocre quality, however sufficient to support a solid preview at large font sizes.