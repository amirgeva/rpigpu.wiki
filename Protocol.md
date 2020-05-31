The protocol is made of binary messages without a common header or suffix.

The first byte is the command id.   Depending on the command, it may have mandatory fixed size parameters, and some commands have a variable length parameter following the main parameters.

All multi-byte parameters are passed little endian, or Least Significant Byte (LSB) first.  The table below indicates this regardless.

List of commands:

Command         | Bytes                    | Comments
--------------- | ------------------------ | --------------------------------------------------
NOP             | 0x00                     | Does nothing. Good for sync
--------------- | ------------------------ | --------------------------------------------------
CLS             | 0x01                     | Clears the screen, sets default colors, homes cursor
--------------- | ------------------------ | --------------------------------------------------
FLIP            | 0x02                     | If the parameter is non-zero, flips the double buffer display
                | DoubleBuffer             | otherwise, sets single buffer, and further flips are not necessary
--------------- | ------------------------ | --------------------------------------------------
