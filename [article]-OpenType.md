# About OTF

## OTF
* is an extension for TTF, it also supports PostScript Font Data.
* was developed by Adobe and Microsoft
* works on all platforms
* based on unicode
* can represent one character with multiple interchangeable glyphs

## OpenType Font File Specification

OpenType Font files
* may have .ttf or .otf as extension
* may have ttf data (quadratic bezier curves) or cff data (cubic bezier curves)

Each file consists of an Offset Table, that includes the Version and the number of following tables.
Each table must have a Table Record, which includes a 4 letter identifier, the length of the following table, it's offset from the beginning of the file and a check sum.

Each Font must have a Table with the character to glyph mapping, font header etc. to function correctly. It also must have another table, depending on what kind of data the font consists of (TTF, Bitmap etc.)

## Font Collections

Font Collections consist of multiple fonts in one file, these fonts may share some glyphs (e.g. in japanese, different kana, but same kanji).

Font Collections start with a TTC (TrueType Collecion) must start with a TTC Header, that contains the version, the number of included fonts, and a signature. They also include an array of offset tables, one for each font.

## OpenType Layout

Extension, that support ligatures, substitutes, alternate forms
Character to glyph mapping (a character “A” can be represented by different glyphs)

Features → “vert” vertical glyphs, “liga” ligatures, etc. Can be defined by developers. Contain lookup tables and substitutes.

_“A TrueType font is a collection of several tables that contain different types of data: glyph outlines, metrics, bitmaps, mapping information, and much more. OpenType Layout fonts contain all this basic information, plus additional tables containing information for advanced typography.”_

## More information:
[Wikipedia](https://en.wikipedia.org/wiki/OpenType)

[OpenType Font File Specification] (https://www.microsoft.com/en-us/Typography/OpenTypeSpecification.aspx)

(http://www.adobe.com/products/type/opentype.html)