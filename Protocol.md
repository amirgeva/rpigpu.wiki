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
TEXT_CURSOR     | 0     | 0x06                 | Like pixel cursor, but in 8x16 multiples
\|              | 1     | X                    | X coordinate
\|              | 2     | Y                    | Y coordinate
FG_COLOR        | 0     | 0x07                 | Set color used for lines, text
\|              | 1     | Color LSB            | color
\|              | 2     | Color LSB            | color
BG_COLOR        | 0     | 0x08                 | Set color used for text background and fill rects
\|              | 1     | Color LSB            | color
\|              | 2     | Color LSB            | color
PUSH_CURSOR     | 0     | 0x09                 | Push the current cursor to the cursor stack
POP_CURSOR      | 0     | 0x0A                 | Pop the cursor from the cursor stack
BLINK_CURSOR    | 0     | 0x0B                 | Sets visibility of blinking cursor
\|              | 1     | State                | Non-zero for visible
FILL_RECT       | 0     | 0x14                 | Fills a rectangle with the current BG color
\|              | 1     | Width LSB            | Width of the rectangle starting at current cursor
\|              | 2     | Width MSB            | \|
\|              | 3     | Height LSB           | Height of the rectangle starting at current cursor
\|              | 4     | Height MSB           | \|

