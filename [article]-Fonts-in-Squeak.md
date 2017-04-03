10.10.2016  
# squeak stuff

### Text:
* string and collection of rendering attributes on ranges of the string

### String:
* collection of character codes

### DisplayScanner:
* class that iterates over paragraphs and yields pairs of font and string
* BitBltDisplayScanner: DisplayScanner subclass that renders these pairs to screen (taking care of clipping etc)

### Font:
* (in this case: StrikeFont, default font system used in squeak)
* contains one buffer with image data for all characters
* code point mappings for the included characters
* width information for the included characters
* modeled after unicode mapping, however not all slots filled

### BitBlt:
* "bit block transfer"
* functions to copy data from one buffer to another efficiently