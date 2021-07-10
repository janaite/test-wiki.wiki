# Title 1
## title 2
Welcome to the test-wiki wiki! [BIOS](https://github.com/janaite/test-wiki/wiki/BIOS-Words-xxx)

Emulator:
[click here](https://webmsx.org/?DISKA=https://github.com/janaite/test-wiki/releases/download/00/Forth83-msx-v00.dsk)

file: T-SC2.BLK

---

`SC2TILE anyname followedBy8bytes`

This word will create a new word capable of setting a tile into tileset with its own graphics.
It should be used with `C,`. Example:

`HEX SC2TILE tile1 00 c, c0 c, e0 c, 00 c, 00 c, b6 c, fe c, fe c,`

This will define a new word called _tile1_, 
after, you use the new word just defined as:

`5 tile1`, this will define sixth tile (tile number 5) with graphics contained into the word

---

`sc2palette anyname`

`PUTTILE ( tile row col -- )`