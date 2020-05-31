The protocol is made of binary messages without a common header or suffix.

The first byte is the command id.   Depending on the command, it may have mandatory fixed size parameters, and some commands have a variable length parameter following the main parameters.

All multi-byte parameters are passed little endian, or Least Significant Byte (LSB) first.  The table below indicates this regardless.

List of commands:

Command         | Byte  | Content              | Comments
:---            | :---: | :------------------- | :--------------------------------------------------
NOP             | 0     | 0x00                 | Does nothing. Good for sync
CLS             | 0     | 0x01                 | Clears the screen, sets default colors, homes cursor
FLIP            | 0     | 0x02                 | If the parameter is non-zero, flips the double buffer display
\|              | 1     | DoubleBuffer         | otherwise, sets single buffer, and further flips are not necessary
TEXT_NEWLINE    | 0     | 0x04                 | When using text, perform CR/LF go to start of next line
PIXEL_CURSOR    | 0     | 0x05                 | Move the graphics cursor to a position on screen
\|              | 1     | X LSB                | X coordinate
\|              | 2     | X MSB                | X coordinate
\|              | 3     | Y LSB                | Y coordinate
\|              | 4     | Y MSB                | Y coordinate
