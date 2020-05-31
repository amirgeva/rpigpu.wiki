The protocol is made of binary messages without a common header or suffix.

The first byte is the command id.   Depending on the command, it may have mandatory fixed size parameters, and some commands have a variable length parameter following the main parameters.

All multi-byte parameters are passed little endian, or Least Significant Byte (LSB) first.  The table below indicates this regardless.

Since this protocol has no sync option, if the uart connection is noisy, it's best to pad some nop commands to avoid going out of sync.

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
HORZ_LINE       | 0     | 0x15                 | Draw a horizontal line with current FG color
\|              | 1     | Length LSB           | Starting at the current cursor position
\|              | 2     | Length MSB           | Starting at the current cursor position
VERT_LINE       | 0     | 0x16                 | Draw a vertical line with current FG color
\|              | 1     | Length LSB           | Starting at the current cursor position
\|              | 2     | Length MSB           | Starting at the current cursor position
HORZ_PIXELS     | 0     | 0x17                 | Blit a horizontal sequence of pixels
\|              | 1     | N                    | Number of pixels to follow
\|              | ....  | (2*N) bytes          | Pixels to blit
TEXT            | 0     | 0x1E                 | Draw text
\|              | 1     | N                    | Number of character bytes to follow
\|              | ....  | N bytes              | Text
SET_SPRITE      | 0     | 0x28                 | Upload sprite pixels to graphics memory
\|              | 1     | ID LSB               | Sprite ID (0..159)
\|              | 2     | ID MSB               | Sprite ID (0..159)
\|              | ....  | 2048 bytes           | 32x32 pixels of row scan sprite
DRAW_SPRITE     | 0     | 0x29                 | Draw a previously uploaded sprite to current cursor position
\|              | 1     | ID LSB               | Sprite ID (0..159)
\|              | 2     | ID MSB               | Sprite ID (0..159)
TRANSPARENT_COLOR | 0   | 0x2A                 | Set transparency settings
\|              | 1     | Enabled              | Non zero to enable color key transparency
\|              | 2     | Color LSB            | Transparent Color
\|              | 3     | Color MSB            | Transparent Color


