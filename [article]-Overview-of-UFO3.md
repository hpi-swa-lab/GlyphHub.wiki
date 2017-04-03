[UFO3](http://unifiedfontobject.org/) is a human readable format to save fonts. All files are included in a folder ending in .ufo. Most files are in the [plist](https://en.wikipedia.org/wiki/Property_list) format.

# Folder hierarchy

* **fontName.ufo**
  * **metainfo.plist**: tool name used to create font and version of implemented ufo spec
  * **fontinfo.plist**: font name, xheight, ascender, descender, author, license and other info about font itself
  * **groups.plist**: definitions of groups. kerning groups need to match public.kern1.* or publich.kern2.* group names
  * **kerning.plist**: definitions of kerning. precedence is letter-letter over letter-group over group-letter over group-group
  * **features.fea**: optional definition of [Adobe Font Development Kit for OpenType features](http://www.adobe.com/devnet/opentype/afdko.html)
  * **lib.plist**: third party data. keys starting in public.* are defined by the spec and may not contain custom data
  * **layercontents.plist**: mapping between folder names and font layer names (public.default is the name of the default layer)
  * **glyphs/**: folder containing glyph definitions (referenced by layercontents.plist)
    * **contents.plist**: mapping between glif filenames and symbol names
    * **layerinfo.plist**: optional info about this layer (e.g. color or third party data under a `lib` key)
    * ***.glif**: definition of an individual glyph in the glif format (XML).
      * **advance**: width/height (if either is not given, the value of the other applies to both)
      * **unicode**: appears for every unicode character this glyph can display
      * **image**: definition of an image to be displayed behind the outline element
      * **note, guideline, anchor**: optional elements for use inside an editor
      * **outline**: can contain multiple **contour** elements that each contain a list of **point** elements (that are one of move, offcurve, curve, qcurve or line type)
      * **lib**: custom data
    * **images/**: folder containing all referenced images
    * **data/**: folder containing third party data