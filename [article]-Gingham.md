[Source](http://koe.berlin/variablefont/)

[additional](https://viljamis.com/2016/the-future-of-web-fonts/)

Gingham
-----------
- experimental variable font
- two axes and a very limited character set

Variable Font
----------------
- introduced in Version 1.8 of OpenType
- a single font file that behaves like multiple fonts
- this means a reduced file size in comparision
- --> webfonts can be loaded faster
- --> possibly better designing / user fine-tuning
- jointly developed by Microsoft, Google, Apple, and Adobe
- Tests & expected behaviour (earlier definitions sometimes left open to interpretation of software companies)
- contains >= one axes that each provide particular variation between different extremes of a typeface design
- only a single set of glyph outlines, and the other extremes or intermediate shapes are defined as deltas from those outlines
- you can name special configurations (eg bold)
- It is also possible to create an axis that affects only a single glyph
- new Layout system (eg kerning, ligatures) (For instance, a variable font may employ different ligature substitutions at different ranges along a width axis, or disable graphically complex swash variant form substitutions for the heavier instances on a weight axis)