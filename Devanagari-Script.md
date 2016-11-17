WORK IN PROGRESS

Devanagari is an alphabet used to write i.e. Hindi or Sanskrit

* letter based alphabet
* read from left to right
* letters can sometimes be written in a different order, than they are read in (i.e. i always comes before the consonent but is pronounced afterwards)

every consonant inherits the letter a
two types of vowels  - detached vowels and vowel marks
vowel marks can appear before, after, below and above the consonent
detached vowels are used at the beginnig of a word or after another vowel

there are also other pronunciation helpers (similar to the ones on japanese kana)

letters can be joined together, align with the line at the top


there are some things similar to latin fonts, i.e. they also have ligatures, however many more than in latin (depending on the laguage that is used up to several thousand)

there also have been some attempts to have similar lines as ascender and cap height etc. in devangari, but there is no generally accepted solution, see this article: http://www.idc.iitb.ac.in/resources/dt-jan-2009/Anatomy%20of%20Devanagari.pdf 

lots of special marks like the latin diactric signs



also some additional features:

most importantly the top line, it marks all the letters that balong into one word


exapmle of an UFO Devanagari font: 

| font |
	font := KRNUfo3 newForPath: (FileDirectory default / '..' / '..' / 'Fonts' / 'SSPDevanagari' / 'SSP-Black.ufo' ).
	^(font createGlyphForUnicode: 16r0910 ptSize: 96) openInHand
