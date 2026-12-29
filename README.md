# Video Addresses - utility to map video resources on C64

This utility shows the current settings, and allows the allocate video resources (text memory, character/graphics memory, and color attributes/options) visually.  The primary advantage is to show conflicts/overlaps, disallow invalid settings, and compute the register values.  When there is an overlap, the addresses display in orange, and the user can continue to update the settings to resolve the overlap (or in rare cases the overlap is fine).

Multiple settings can be configured and navigated.  The last entry can be duplicated (added to) or deleted.  The intent of multiple settings is to provide these values to another program for split screen display via raster interrupts, so different vertical sections of the screen can be configured differently.  A typical example is primarily a bitmapped graphics screen followed by some lines of plain text.  Alternatives include mixing uppercase/graphics font with lowercase/uppercase font on the same screen.  Others use raster interrupts to display more than 8 sprites per screen.

Notes:

* VIC-II resources in use must be contained within a single 16K bank as configured by the lower bits (inverted) in DD00
* Offset 1000 in video banks 0 & 2 map to the character ROM
* Text memory (1000 bytes) is also used as color memory for bitmap mode to specify both background (upper 4 bits) and foreground (lower 4 bits)
* Sprite pointers are at the end of text memory, and sprite data must also be contained within the video bank
* Custom character graphics require 4K memory for both upper/graphics and lower/upper characters sets.  The offset can be +2K to specify display of the lower/upper character set.
* Bitmap graphics requires 8000 bytes, and is highly recommended not to overlap low memory (0-3FF) or character ROM unless you are using a raster split screen technique which avoids display of that memory you cannot directly control
* The user is responsible for initializing custom character graphics and managing the bitmapped screen, sometimes requiring CPU banking if using RAM at addresses normally mapped to ROM or I/O
* If video text is moved in memory, it can allow BASIC to be resided

![detail screenshot](detail_screenshot.png)
![edit screenshot](edit_screenshot.png)
