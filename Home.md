# Title 1
## title 2
Welcome to the test-wiki wiki! [BIOS](https://github.com/janaite/test-wiki/wiki/BIOS-Words-xxx)

Emulator:
[click here](https://webmsx.org/?DISKA=https://github.com/janaite/test-wiki/releases/download/00/Forth83-msx-v00.dsk)

## T-SC2.BLK


Running this example:

`OPEN T-SC2.BLK`

`OK`

`test`

---

`sc2tile anyname followedBy8bytesWithC,`

This word will create a new word capable of setting a tile into tileset with its own graphics.
It should be used with `C,`. Example:

`HEX sc2tile tile1 00 c, c0 c, e0 c, 00 c, 00 c, b6 c, fe c, fe c,`
This will define a new word called _tile1_, after, you can use it:

`5 tile1`, this will define sixth tile (tile number 5) with graphics contained into the word

---

`sc2palette anyname followedBy8bytesWithC,`

This word will create a new word capable of setting a palette entry with its own data.
It should be used with `C,`. Example:

`HEX sc2palette pal0 62 c, 62 c, 62 c, 62 c, 62 c, 62 c, 62 c, 62 c,`

This will define a new word called _pal0_, after, you can use it:

`3 pal0`, this will define fourth palette entry with data defined into the word

---

`PUTTILE ( tile row col -- )`